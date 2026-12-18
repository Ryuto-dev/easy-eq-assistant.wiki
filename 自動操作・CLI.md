# 自動操作・CLI

Easy EQ Assistant は、起動中にローカル（127.0.0.1）の自動操作サーバーを立ち上げ、TCP 上の JSON で状態取得や操作を行えます。付属の Python 製 CLI `tools/eea_ctl.py` からも利用できます。

> 通常の GUI 操作だけで使う場合は設定不要です。開発・自動測定・外部ツール連携向けの機能です。

---

## 自動操作サーバー

### 起動と接続先
- 待受: **127.0.0.1** のみ
- ポート: 既定 **47823**（設定キー `automationPort`）
- 有効化: アプリ設定 `automationServer` が `true` のとき（既定で有効）
- プロトコル: 1 行 1 リクエストの JSON（改行区切り）

```
{"cmd":"state"}
{"ok":true,"result":{...}}
{"ok":false,"error":"..."}
```

- 1 リクエストの最大サイズは 1 MiB、処理タイムアウトは 10 秒、レート制限は既定 60 リクエスト/秒です。
- メッセージスレッドが応答しない場合は「処理がタイムアウトしました（メッセージスレッドが応答しません）」と返ります。

### 認証トークン
リクエストに `"token"` を含める必要があります。トークンは次の優先順で決まります。

1. 環境変数 `EEA_AUTOMATION_TOKEN`
2. 設定フォルダの `automation.token` ファイル
   - macOS: `~/Library/Application Support/EasyEQAssistant/automation.token`
3. 旧設定値 `automationToken`
4. どれもなければ UUID を自動生成

決定したトークンは `automation.token` にオーナー限定権限（0600）で書き出されます。ログには平文は出ません。不一致の場合は「token が違います」と返ります。

- **読み取り専用トークン**: 環境変数 `EEA_AUTOMATION_RO_TOKEN` が設定されている場合、そのトークンでは読み取り系コマンドのみ実行できます。書き込み系を実行すると「読み取り専用トークンではこのコマンドを実行できません」と返ります。
  - 読み取り専用で許可されるコマンド: `ping`, `help`, `state`, `devices`, `frame`, `spl`, `log`, `snapshots`, `rta`, `align`、`sweep`（status のみ）、`venue`（取得のみ）

### 本番モード中の制限
本番モード中は、次のコマンドが拒否されます。

- `channel` / `setDevices`: 「本番モード中は出力・デバイスの変更はできません」
- `noise` / `sweep` の `action:"start"`: 「本番モード中は励起信号を開始できません」
- 読み取り系（`state` / `spl` / `frame` など）は利用できます。

---

## コマンド一覧

`help` コマンドでも一覧を取得できます。

```
ping, help, state, devices, setDevices{input,output,sampleRate,bufferSize},
measurement{action:start|stop}, frame{curve?,points?},
spl, noise{action:start|stop,levelDb?}, delay{samples|ms},
channel{output?,ref?,meas?,routingMask?}, temperature{c}, log{lines?},
report{format?,preset?}, ui{page}, snapshots,
snapshotSave{name?,micPoint?,systemName?}, snapshotDelete{index},
delayDetect{phat?,apply?}, rta, venue{...get/set,micPointName?},
systemAdd{name,outputChannel?}, sweep{action:start|stop|status,seconds?},
mtw{enabled?}, align{a,b,crossoverHz?}
```

### 状態・情報取得

| cmd | 主な引数 | 戻り値・内容 |
|---|---|---|
| `ping` | — | `{app, version, commit}` |
| `help` | — | コマンド一覧 |
| `state` | — | デバイス・サンプルレート・バッファ・測定状態・平均回数・FFT サイズ・遅延・ドリフト・ノイズ状態・出力/Ref/Meas チャンネル・ルーティングマスク・会場・系統・スナップショット・現在ページ・出力上限・SPL など |
| `devices` | — | 入力/出力デバイス一覧、現在のデバイス、サンプルレート、バッファ、対応値、開いているチャンネル |
| `frame` | `kind`（`mtw` / `both` / 既定 single）、`curve`（bool）、`points`（既定 512、32〜4096 にクランプ） | FFT サイズ・サンプルレート・平均回数・Ref 遅延・コヒーレンス平均・オクターブレベル/コヒーレンス、`curve:true` で周波数/振幅/位相/コヒーレンス配列。結果がない場合は「まだ測定結果がありません（measurement start のあと、音を出して待ってください）」 |
| `spl` | — | 現在値・Leq 1 分/15 分/開始から・ピーク・経過秒・信号有無・重み付け・校正オフセット |
| `rta` | — | 中心周波数・公称周波数・レベル・ピークホールド・重み付け |
| `snapshots` | — | スナップショットの名前・系統・マイクポイント・平均回数・FFT サイズ・Ref 遅延・測定時刻 |
| `venue` | 取得のみ／下表の設定項目 | 会場名・気温・湿度・クロスオーバー・部屋寸法・マイクポイント・系統・残響記録・スナップショット |
| `log` | `lines`（既定 80、1〜5000） | ログファイルの末尾行とパス |

### 測定・信号

| cmd | 引数 | 内容 |
|---|---|---|
| `measurement` | `action: start` / `stop` | 測定の開始・停止 |
| `noise` | `action: start` / `stop`、`levelDb`（任意） | ピンクノイズの開始・停止。`levelDb` は −60〜−20 dBFS にクランプされ、**−20 dBFS 超は安全のため拒否**されます（「−20 dBFS 超は安全のためアプリ UI からの確認が必要です」）。開始時の励起信号はピンクノイズに設定されます |
| `sweep` | `action: start` / `stop` / `status`（空は status）、`seconds`（既定 10） | スイープ測定の開始・停止・状態取得。結果があれば残響帯域・STI・T30 なども返します。開始時は安全上限を超えると拒否されます |
| `delay` | `samples` または `ms` | 遅延を適用（0〜最大 Ref 遅延サンプルにクランプ） |
| `delayDetect` | `phat`（既定 true）、`apply`（既定 false） | 遅延を検出。`apply:true` で適用まで行います。失敗時は「遅延を検出できませんでした（励起が鳴っているか、Ref/Meas の割り当てを確認してください）」 |
| `mtw` | `enabled`（任意） | MTW の有効・無効の取得・設定 |
| `temperature` | `c`（既定 20.0） | 気温を設定（共有気温と会場の気温を更新） |
| `channel` | `output` / `ref` / `meas` / `routingMask`（各任意） | チャンネル割り当て・ルーティングマスクの取得・設定。`output` は −1〜63。Ref と Meas に同じ物理チャンネルは指定できません |

### デバイス・画面・レポート

| cmd | 引数 | 内容 |
|---|---|---|
| `setDevices` | `input` / `output` / `sampleRate` / `bufferSize`（任意） | 入力・出力デバイス、サンプルレート、バッファを変更 |
| `ui` | `page` | 画面遷移。`setup` / `measure` / `delay` / `eq` / `apply` / `rta` / `limit` / `tools` / `venue` / `reverb` / `log` |
| `report` | `format`（`pdf` / `png` / `html`、既定 pdf）、`preset`（既定 `pa_sheet`） | レポートを生成。保存先は `~/Documents/EasyEQAssistant/reports/<会場名_YYYYMMDD_HHMM>/`。`files`、`directory`、`format`、`preset`、`path` を返します |
| `snapshotSave` | `name` / `micPoint` / `systemName`（任意） | 最新の表示フレームをスナップショット保存。結果がない場合は「保存できる測定結果がありません（測定を開始して平均をためてください）」 |
| `snapshotDelete` | `index`（必須） | 指定インデックスのスナップショットを削除 |
| `systemAdd` | `name` / `outputChannel` / `x` / `y` / `z`（任意） | 系統を追加。同名がある場合は「同じ名前の系統があります: <name>」 |
| `align` | `a`, `b`（スナップショット名）、`crossoverHz`、`rangeMs`、`trimADb`、`trimBDb`、`baseDelayMs` | 系統比較（位相合わせ）を実行。到達時間差・相対遅延・極性・効率・候補・品質・推奨トリム・遅延割り当てを返します |
| `venue` | `name`, `temperatureC`, `humidityPercent`, `subCrossoverHz`, `roomWidthM`, `roomDepthM`, `roomHeightM`, `systemName` + `systemX/Y/Z`, `micPointName` + `micPointDescription` + `x/y/z` | 会場・系統・マイクポイントの設定と取得 |

---

## CLI: `tools/eea_ctl.py`

Python 3 で動作する CLI クライアントです。リポジトリの `tools/eea_ctl.py` から使います。

### 使い方
```sh
python3 tools/eea_ctl.py <command> [action] [options]
python3 tools/eea_ctl.py raw '{"cmd":"channel","output":2}'
```

### 主なオプション
| オプション | 内容 |
|---|---|
| `--level dBFS` | `levelDb` を指定 |
| `--ms ms` | `ms` を指定 |
| `--samples n` | `samples` を指定 |
| `--curve` | `frame` に `curve:true` を指定 |
| `--lines n` | `log` の行数（既定 80） |
| `--page page` | `ui` のページ |
| `--raw` | JSON をそのまま送信 |

### 例
```sh
# 状態を確認
python3 tools/eea_ctl.py state

# 測定を開始・停止
python3 tools/eea_ctl.py measurement start
python3 tools/eea_ctl.py measurement stop

# ピンクノイズを -30 dBFS で開始・停止
python3 tools/eea_ctl.py noise start --level -30
python3 tools/eea_ctl.py noise stop

# 曲線付きフレームを取得
python3 tools/eea_ctl.py frame --curve

# 遅延を 12.5 ms に設定
python3 tools/eea_ctl.py delay --ms 12.5

# 画面を EQ に切り替え
python3 tools/eea_ctl.py ui --page eq

# レポートを PDF で生成
python3 tools/eea_ctl.py raw '{"cmd":"report","format":"pdf","preset":"pa_sheet"}'
```

### 接続・トークン
- 接続先は `127.0.0.1:47823`（環境変数 `EEA_PORT` で変更可）、タイムアウト 10 秒です。
- トークンは次の順で自動取得します。
  1. 環境変数 `EEA_TOKEN`
  2. `~/Library/Application Support/EasyEQAssistant/automation.token`
  3. ログの最終 `automation server: ... token ...` 行（後方互換）
- 応答 JSON をインデント付きで表示します。終了コードは成功 0、`ok:false` で 1、接続不可で 2 です。
- 接続できないときは「接続できません: ...」と表示されます。アプリが起動しているか確認してください。

---

## 注意事項

- 自動操作サーバーは **127.0.0.1 のみ**で待ち受けます。外部ネットワークには公開されません。
- `report` 以外の書き込み系操作（`measurement` / `noise` / `delay` / `snapshotSave` / `snapshotDelete` など）は、実行中の測定や保存データに影響します。必要な確認のうえで使用してください。
- マルチ測定・タイマーマクロ・AoIP・各ダイアログを開くコマンドはありません。
- 起動時の CLI 引数（開発・資料用）: `--screenshot <png>`（スクリーンショットを保存して終了）、`--no-splash`、`--page N`、`--size WxH`、`--light`、`--live`、`--measure`、`--sweep` などがあります。通常の操作には不要です。
- その他の開発用スクリプト: `tools/install_app.sh`（macOS 用のビルド・テスト・インストール）、`tools/make_icon.swift`（アイコン生成）、`tools/run_worker.py`（開発用ワーカー実行ラッパー）。
