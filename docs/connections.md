<!-- このファイルは非公開リポジトリから自動でコピーしています。ここを直接直しても次のリリースで上書きされます。 -->
# InTouch 接続・TwinCAT タグ取り込み・10 ms 記録(インストールと設定)

[使い方ガイド](README.md)の続きです。次の機能について、インストールから設定までをまとめます。どれも Web 画面(「2. ログ設定」の接続先、「5. システム設定」の InTouch 中継)から設定できます。ここでは設定ファイル(TOML)とコマンドでの書き方も載せます。汎用の OPC UA サーバーは [OPC UA ガイド](opcua.md)、機器の探索とタグ一覧のオンライン取得は [使い方ガイド 3-8](README.md#3-8-接続先を探すplc-からタグを取得保存した接続先) を見てください。

- Wonderware InTouch から読む(OPC UA / OPC DA / DDE、Raspberry Pi からは InTouch 中継経由)
- TwinCAT 3 の `.tmc` ファイルからタグを取り出す
- 10 ms 記録: Beckhoff は ADS 通知、Rockwell は「できるだけ 10 ms のポーリング」と「PLC 側バッファ」の 2 通り

> ⚠️ **どれも実機ではまだ確認していません。** 模擬(テスト用の偽物)と、手元で立てた OPC UA サーバーで動作を確かめた段階です。**[推測]** と書いた所は、現場の構成で変わるか、実機で確かめる必要がある所です。

## 目次

1. [どの方法を使うか](#1-どの方法を使うか)
2. [インストール](#2-インストール)
3. [InTouch から読む](#3-intouch-から読む)
4. [InTouch 中継(Windows 側)](#4-intouch-中継windows-側)
5. [TwinCAT 3 の .tmc からタグを取り出す](#5-twincat-3-の-tmc-からタグを取り出す)
6. [10 ms で記録する](#6-10-ms-で記録する)
7. [困ったとき](#7-困ったとき)

---

## 1. どの方法を使うか

### InTouch

InTouch のタグは InTouch が PLC から読んでいる値なので、InTouch から読む分には **PLC の負荷は増えません**。その代わり、InTouch 自体の更新周期(多くは 0.5〜1 秒)より速くは取れません。速いログは PLC に直接つないで取ってください。

| InTouch の環境 | 方法(`method`) | ロガーを置ける所 |
|---|---|---|
| OPC UA が使える(InTouch の OPC UA サーバー、または OI Gateway 導入済み) | `opcua` | Raspberry Pi / Windows |
| 古い版で OPC UA が無い。FS Gateway や OI Gateway(OPC DA)がある | `opcda` | InTouch と同じネットワークの Windows |
| ゲートウェイが入れられない | `dde` | InTouch と **同じ** Windows PC |
| 上の `opcda` / `dde` を Raspberry Pi から使いたい | `relay`(Windows 側で InTouch 中継を動かす) | Raspberry Pi |

迷ったら、まず InTouch の PC に OPC UA サーバー(OI Gateway など)があるかを確認し、あれば `opcua` を使います。PLC の種類「OPC UA サーバー」を選ぶと、ノード一覧から選んだり、暗号化やサブスクリプションを使ったりできます([OPC UA ガイド](opcua.md))。

### 10 ms 記録

| 接続先 | 方法 | PLC の変更 | 間隔の保証 |
|---|---|---|---|
| Beckhoff | ADS 通知(`mode = "notify"`) | 不要 | あり(PLC のタスク内で値を取り、PLC の時刻が付く) |
| Rockwell | できるだけ 10 ms のポーリング(`fast_mode` + `single_packet`) | 不要 | なし(ネットワークと PC のばらつきで揺れる) |
| Rockwell | PLC 側バッファ(`mode = "buffer"`) | ルーチンを 1 つ追加 | あり(PLC の周期タスクで記録) |

---

## 2. インストール

**インストーラー版(Windows の setup.exe / Raspberry Pi のバンドル)を使う場合、下の `pip install` は不要です。** Rockwell・Beckhoff・InTouch(OPC UA / OPC DA / DDE / 中継)のライブラリはすべて同梱しています。InTouch の PC に中継を置く場合も、その PC に同じ setup.exe を入れれば使えます(4 章)。OPC DA のゲートウェイと Automation ラッパーだけは別途必要です(このページの下のほう)。

以下はソースから動かす場合です。[使い方ガイド 2-4](README.md#2-4-ソースから動かす開発する人向けインターネット接続が必要)の手順で `.venv` を作って有効化したあと、`core` フォルダで、使う機能に合わせて追加します。

**ロガーを動かす PC(Raspberry Pi / Windows)**

```bash
cd core
pip install -e .[intouch]     # InTouch を OPC UA か InTouch 中継で読む場合
pip install -e .[beckhoff]    # Beckhoff(ADS 通知も含む)
pip install -e .[rockwell]    # Rockwell(PLC 側バッファも含む)
```

**InTouch が動いている Windows PC(`opcda` / `dde` を使う場合、または InTouch 中継を置く場合)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
cd core
pip install -e .[intouch-windows]   # pywin32・websockets・asyncua が入る
```

`opcda` を使う場合は、さらに次の 2 つが必要です。

1. **OPC DA サーバー**: InTouch のタグを OPC DA で出すゲートウェイ(FS Gateway、OI Gateway など)。InTouch の版によって名前が違います **[推測: 各版でどれが使えるかは要確認]**。
2. **OPC DA Automation ラッパー**(`OPCDAAuto.dll` など): Python から OPC DA を呼ぶための部品です。OPC Foundation の配布物や、Graybox OPC DA Auto Wrapper などがあります。32 bit 版の DLL しか無い場合は、**32 bit 版の Python** を使ってください **[推測]**。入れた後、コマンドプロンプト(管理者)で `regsvr32 OPCDAAuto.dll` を実行して登録します。

`.tmc` の取り込みは追加のインストール不要です(標準ライブラリだけで動きます)。

インストールできたかの確認:

```bash
python -c "import plclogger.drivers.intouch as m; print(m.METHODS)"
# ('opcua', 'opcda', 'dde', 'relay') と出れば OK
```

---

## 3. InTouch から読む

設定ファイルの `[driver]` を書き換えます。タグ名(`[[tags]]` の `name`)は InTouch のタグ名をそのまま書きます。同梱の例: `core/examples/intouch_opcua.toml`、`intouch_opcda.toml`、`intouch_relay.toml`

### 3-1. OPC UA(`opcua`)

```toml
[driver]
kind = "intouch"
method = "opcua"
endpoint = "opc.tcp://192.168.1.50:4840"   # OPC UA サーバーのアドレス
node_id_format = "ns=2;s={tag}"             # {tag} がタグ名に置き換わる
# username = "logger"
# password = "..."

[acquisition]
period_ms = 1000
```

`node_id_format` は、サーバーの設定でタグがどんな NodeId になっているかに合わせます **[推測: OI Gateway の既定値は未確認]**。UaExpert などの OPC UA クライアントでサーバーを開き、タグを 1 つ選んで NodeId を見て、タグ名の部分を `{tag}` に置き換えてください(例: `ns=2;s=InTouch.Tank1Level` なら `ns=2;s=InTouch.{tag}`)。

全タグを 1 回の要求(Read)でまとめて読みます。存在しないタグは、そのタグだけ品質「不良」で記録され、ほかのタグの記録は続きます。

### 3-2. OPC DA(`opcda`、Windows のみ)

```toml
[driver]
kind = "intouch"
method = "opcda"
server = "ArchestrA.FSGateway.3"   # OPC DA サーバーの ProgID
host = ""                          # 空 = この PC。別 PC なら名前か IP(DCOM の設定が必要)
item_format = "InTouch.{tag}"      # ゲートウェイでの InTouch タグの名前
automation = "OPC.Automation"      # 入れた Automation ラッパーの ProgID
update_rate_ms = 500               # ゲートウェイがキャッシュを更新する周期
```

- 値はゲートウェイの **キャッシュ** から読みます(`source = "cache"`、既定)。読み取りがゲートウェイより先へ届かないので、InTouch にも負担をかけません。
- `server` と `item_format` はゲートウェイの設定画面で確かめてください **[推測]**。
- 別の PC の OPC DA サーバーを読むには DCOM の設定が必要で、手間がかかります。InTouch の PC に InTouch 中継(4 章)を置く方が簡単です。

### 3-3. DDE(`dde`、InTouch と同じ PC のみ)

```toml
[driver]
kind = "intouch"
method = "dde"
application = "VIEW"     # InTouch WindowViewer の DDE アプリケーション名
topic = "TAGNAME"
```

- **InTouch WindowViewer が起動している必要があります。**
- DDE にはまとめ読みが無いので、タグ 1 つずつ問い合わせます(問い合わせ先は InTouch で、PLC ではありません)。タグが多いときは周期を長めにしてください。
- 最後の手段です。ゲートウェイが入れられるなら `opcda` か `opcua` を使ってください。

### 3-4. Raspberry Pi から(`relay`)

InTouch の PC で InTouch 中継(4 章)を動かしておき、ロガー側はこう書きます。

```toml
[driver]
kind = "intouch"
method = "relay"
url = "ws://192.168.1.50:8765"   # InTouch の PC の IP と中継のポート
token = "mysecret"               # 中継の --token と同じ文字列
```

---

## 4. InTouch 中継(Windows 側)

InTouch の PC で動かす、読み取り専用の小さなサーバーです。InTouch から OPC DA / DDE / OPC UA で読み、ロガーに WebSocket で渡します。**書き込みの機能はありません。**

### 4-1. 起動

2 章の「InTouch が動いている Windows PC」の手順でインストールしたあと、PowerShell で:

```powershell
# OPC DA(FS Gateway / OI Gateway)から読む
python -m plclogger.drivers.intouch_relay --method opcda --server ArchestrA.FSGateway.3 `
    --item-format "InTouch.{tag}" --listen 0.0.0.0:8765 --token mysecret

# DDE(WindowViewer)から読む
python -m plclogger.drivers.intouch_relay --method dde --listen 0.0.0.0:8765 --token mysecret
```

インストーラー版では `python -m plclogger.drivers.intouch_relay` の代わりに `& "C:\Program Files\PLCLogger\PLCLogger.exe" relay` と書きます(オプションは同じ)。

`InTouch relay (opcda) listening on 0.0.0.0:8765` と出れば待ち受け中です。InTouch へは、ロガーから最初の読み取りが来たときに接続します。InTouch が止まっていても中継は止まらず、待ち時間を延ばしながら(1〜30 秒)つなぎ直します。

### 4-2. Windows ファイアウォール

初回起動時に「アクセスを許可しますか」と出たら、**プライベート ネットワーク** だけ許可します。出なかった場合は、管理者の PowerShell で:

```powershell
New-NetFirewallRule -DisplayName "PLCLogger InTouch relay" -Direction Inbound -Protocol TCP -LocalPort 8765 -Action Allow -Profile Private,Domain
```

### 4-3. 安全のために

- `--token` を必ず付けてください。付けないと、同じネットワークのどの PC からでも InTouch のタグが読めてしまいます(起動時に警告が出ます)。
- 工場 LAN の中だけで使い、インターネットには出さないでください。通信は暗号化していません。

### 4-4. 自動起動(任意)

Windows の「タスク スケジューラ」で、「ログオン時」または「起動時」に次を実行するタスクを作ります。

- プログラム: `C:\Program Files\PLCLogger\PLCLogger.exe`(ソースから動かす場合は作った `.venv` の `Scripts\python.exe`)
- 引数: `relay --method opcda --server ArchestrA.FSGateway.3 --token mysecret`(ソースの場合は `-m plclogger.drivers.intouch_relay --method opcda ...`)

> DDE は WindowViewer と同じユーザーのデスクトップで動かす必要があるため、DDE のときは「ログオン時」にしてください **[推測]**。

---

## 5. TwinCAT 3 の .tmc からタグを取り出す

### 5-1. .tmc ファイルを用意する

TwinCAT XAE(Visual Studio)で PLC プロジェクトを **ビルド** すると、PLC プロジェクトのフォルダに `<PLC名>.tmc` ができます(例: `MyProject\MyPlc\MyPlc.tmc`)**[推測: 場所は一般的な構成から]**。ビルドのたびに更新されるので、最新のビルド後のものを使ってください。

### 5-2. タグ一覧を見る・CSV に出す

L5K と同じコマンドで読めます。`tagimport` フォルダで:

```bash
python -m plclogger.tagimport MyPlc.tmc              # シンボル一覧
python -m plclogger.tagimport MyPlc.tmc --leaves     # 末端(BOOL/INT/REAL…)まで展開
python -m plclogger.tagimport MyPlc.tmc --csv tags.csv
```

同梱のサンプル `tests/data/sample.tmc`(手書き)で試せます。Web 画面では「1. タグ取込」の枠に .tmc をドロップするだけで取り込めます。

- アドレスは `MAIN.fTemperature`、`GVL.stMotor.aCurrent[1]` の形で、ロガーの Beckhoff 設定の `[[tags]]` にそのまま書けます。
- 配列は TwinCAT の添え字のまま展開します(`ARRAY[1..3]` なら `[1]`〜`[3]`)。
- 列挙型は元の整数型(INT など)として、`STRING(80)` は 1 つの値として扱います。
- ポインタ・参照(`POINTER TO`、`REFERENCE TO`)、FB の `VAR_IN_OUT`、`{attribute 'hide'}` の変数は出しません。
- `TwinCAT_SystemInfoVarList` などのシステム用の変数は除外します(件数は警告に出ます)。

### 5-3. PLC から直接取る(オンライン)

ファイルが無いときは、Web 画面の「1. タグ取込」→「PLC からタグ一覧を取得」で読めます(ADS ルートの登録が必要。[使い方ガイド 3-8](README.md#3-8-接続先を探すplc-からタグを取得保存した接続先))。Python から読むときは次のとおりです。

```python
import pyads
from plclogger.tagimport import parse_ads_symbols
plc = pyads.Connection("5.12.34.56.1.1", 851, "192.168.1.20")
plc.open()
db = parse_ads_symbols(plc.get_all_symbols())
for leaf in db.leaves():
    print(leaf.address, leaf.data_type)
```

構造体のメンバーまでは展開されないので、構造体を選びたいときは `.tmc` を使ってください。

---

## 6. 10 ms で記録する

### 6-1. Beckhoff: ADS 通知

```toml
[driver]
kind = "beckhoff"
ams_net_id = "5.12.34.56.1.1"
ip = "192.168.1.20"
mode = "notify"
notify_cycle_ms = 10        # PLC のタスク周期以上にする
notify_on = "cycle"         # "cycle" = 毎回 / "change" = 値が変わった時だけ
max_notifications = 20      # 登録するタグ数の上限

[acquisition]
period_ms = 200             # 受け取った値を保存する間隔(サンプル間隔ではない)
```

- PLC がタスクの中で 10 ms ごとに値を取り、PLC の時刻を付けて送ってきます。ロガーは 200 ms ごとにまとめて保存するだけなので、ロガー側のタイマーのばらつきに左右されません。
- 通知の数が多いと PLC の負担になるため、既定で 20 タグまでにしています **[推測: 上限は実機で調整]**。
- 時刻の基準が `ntp` のときは、PLC の時刻をロガーの時計に合わせて直します(PLC との時計の差が測れている場合。測るには `time_symbol` の設定が必要です)。`plc` のときは PLC の時刻をそのまま使います。
- 同梱の例: `core/examples/beckhoff_notify.toml`

### 6-2. Rockwell: できるだけ 10 ms のポーリング

```toml
[driver]
kind = "rockwell"
path = "192.168.1.10/0"
single_packet = true    # 1 パケットに収まらないタグ数なら開始時に止める

[acquisition]
period_ms = 10
fast_mode = true
```

毎回 1 往復で読めるタグ数に制限することで、できるだけ 10 ms に近づけます。間隔は保証できないので、実際の取得時刻と取りこぼし(`overruns`)を記録します。同梱の例: `core/examples/rockwell_fast_poll.toml`

### 6-3. Rockwell: PLC 側バッファ

PLC の 10 ms 周期タスクでタグをリングバッファに書き、ロガーは新しい分だけまとめて読みます。間隔が PLC の周期で保証され、通信回数も減ります。

1. ロガーの設定ファイルを書く(`mode = "buffer"`。例: `core/examples/rockwell_buffer.toml`)。BOOL のタグには `datatype = "BOOL"` を書いてください。
2. PLC に入れるルーチンを作る:
   ```bash
   python -m plclogger.drivers.rockwell_buffer examples/rockwell_buffer.toml --depth 500 --out plc_routine
   ```
   `plc_routine/PLCLOG_Routine.st`(ST のルーチン)と `PLCLOG_README.txt`(作るタグと手順)ができます。
3. `PLCLOG_README.txt` のとおりに、Studio 5000 でタグを作り、10 ms の周期タスクに ST ルーチンを作って中身を貼り付け、JSR で呼んでダウンロードする。
4. ロガーを起動する: `plclogger run examples/rockwell_buffer.toml`

- バッファは 500 段 × 10 ms = 5 秒分です。ロガーが 200 ms ごとに読めば十分な余裕があります。読み遅れてバッファがあふれると、失った件数を記録(`buffer_overrun`)します。
- タグを足したり並べ替えたら、ルーチンを作り直してダウンロードしてください。列の数が合わないと、ロガーは開始時に止まります。
- 値は REAL で保存するため、16,777,216 を超える整数は丸められます。
- **[推測]** ルーチンを入れる前後で、タスクの実行時間を比べてください。

---

## 7. 困ったとき

| 症状 | 確かめること |
|---|---|
| `ImportError: ... needs Windows ... use method = "relay"` | `opcda` / `dde` は Windows 専用です。Raspberry Pi では InTouch 中継(4 章)を使います |
| `relay refused: bad token` | ロガーの `token` と中継の `--token` が同じか |
| `relay ws://...: ...`(つながらない) | 中継が起動しているか、IP・ポート、Windows ファイアウォール(4-2) |
| `relay: InTouch side down` | 中継の画面のログを見る。WindowViewer やゲートウェイが動いているか |
| OPC UA のタグが全部「BadNodeIdUnknown」 | `node_id_format` がサーバーの NodeId と合っていない(3-1) |
| OPC DA で `AddItem error` | `item_format` がゲートウェイでのタグ名と合っていない |
| `ADS notify mode allows at most 20 symbols` | タグを減らすか、PLC の負荷を確かめてから `max_notifications` を上げる |
| `single_packet: ... more than one ... packet` | タグを減らすか、PLC 側バッファ(6-3)を使う |
| `PLC buffer PLCLOG has N columns but the config has M tags` | ルーチンを今の設定から作り直してダウンロードする |
| `buffer read failed ... (is the PLCLogger routine downloaded?)` | 6-3 のタグとルーチンが PLC に入っているか |
