<!-- このファイルは非公開リポジトリから自動でコピーしています。ここを直接直しても次のリリースで上書きされます。 -->
# 時刻同期のインストールと設定

記録の時刻をそろえるための準備と設定です。PLCLogger は **OS の時計も PLC の時計も書き換えません**。基準(NTP サーバーか PLC)との差を測って、記録する時刻だけを補正します。

- 対象: PLCLogger 0.14.0(時刻同期の部品は `core/` の `timesync`)
- **ふだんは Web 画面で設定します**: 時刻の基準・NTP サーバー・同期を待つかは「2. ログ設定」の「時刻の基準」、この PC の同期状態と NTP サーバーとの差は「5. システム設定」の「時刻同期の確認」で見られます。このページの TOML とコマンドは、同じことを設定ファイルとターミナルで行う方法です
- 動作確認: 模擬の NTP サーバーと模擬 PLC で自動テスト済み。**実際の工場 NTP・実機 PLC ではまだ確認していません**。

## 目次

1. [どれを選ぶか](#1-どれを選ぶか)
2. [Raspberry Pi の準備(chrony)](#2-raspberry-pi-の準備chrony)
3. [Windows の準備(w32time)](#3-windows-の準備w32time)
4. [ロガーの設定 `[time]`](#4-ロガーの設定-time)
5. [PLC の時計を基準にする](#5-plc-の時計を基準にする)
6. [同期できているか確認する](#6-同期できているか確認する)
7. [警告と対処](#7-警告と対処)

---

## 1. どれを選ぶか

| 現場の状況 | `[time] source` | やること |
|---|---|---|
| 工場に NTP サーバーがある | `ntp`(既定) | OS を NTP に同期(2・3 章)し、`ntp_servers` にも同じサーバーを書く |
| NTP は無いが、PLC の時計が工場の基準 | `plc` | PLC の時計を読む設定(5 章) |
| NTP も PLC 時計も使わない(机上の試験) | `local` | 何もしない。補正なし |

迷ったら `ntp` にして、NTP が無いと分かったら `plc` に切り替えてください。どちらの場合も PLC との時刻差は記録に残るので、あとで比べられます。

## 2. Raspberry Pi の準備(chrony)

Raspberry Pi OS(Bookworm)は最初 `systemd-timesyncd` で時刻を合わせています。精度とずれの確認がしやすい **chrony** に入れ替えるのをおすすめします。

```bash
sudo apt update
sudo apt install -y chrony        # timesyncd は自動で止まります
sudo nano /etc/chrony/chrony.conf
```

`chrony.conf` を次のように直します(`192.168.1.1` は工場の NTP サーバーの IP に置き換え)。

```conf
# インターネットに出られない工場では pool の行を # で無効にする
#pool 2.debian.pool.ntp.org iburst
server 192.168.1.1 iburst

# 起動直後に大きくずれていたら、最初の 3 回だけ一気に合わせる
makestep 1 3
```

保存したら再起動して確認します。

```bash
sudo systemctl restart chrony
chronyc tracking      # Leap status が Normal なら同期できている
chronyc sources -v    # 行頭が ^* のサーバーに合わせている
```

**Pi 4 の注意**: 時計用の電池がないので、電源を入れた直後は時刻が古いままです。ネットワークより先にロガーが起動すると、最初の記録の時刻がずれます。設定で `on_unsynced = "wait"` にすると、同期できるまで記録を待ちます(4 章)。
**Pi 5** は RTC 用の電池(公式の RTC バッテリー)を付けられます。付けておくと停電後の起動でも時刻が大きくずれません。

## 3. Windows の準備(w32time)

Windows の標準の時刻同期を、工場の NTP サーバーに向けます。**管理者として PowerShell を開いて** 実行します。

```powershell
Set-Service w32time -StartupType Automatic
Start-Service w32time
w32tm /config /manualpeerlist:"192.168.1.1,0x8" /syncfromflags:manual /update
Restart-Service w32time
w32tm /resync
w32tm /query /status
```

`w32tm /query /status` の表示で、次の 2 点を確認します。

- `ソース:`(Source)が工場の NTP サーバーになっている。`Local CMOS Clock` や `Free-running System Clock` のままなら同期できていません
- `うるう秒インジケーター:`(Leap Indicator)が `3` 以外

**同期の間隔を短くする(任意)**: 標準のままだと同期の間隔が長く、ずれが秒単位になることがあります **[推測: PC による]**。ずれが気になるときは、管理者 PowerShell で次を実行します(64 秒〜約 17 分ごとに同期)。

```powershell
$k = "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\Config"
Set-ItemProperty $k MinPollInterval 6
Set-ItemProperty $k MaxPollInterval 10
w32tm /config /update
Restart-Service w32time
```

**会社のドメインに参加している PC** は、ドメインコントローラーから時刻を受け取っています。この場合は上の設定を変えず、情報システム担当に確認してください。

**ファイアウォール**: NTP は UDP 123 番を使います。ロガー PC から NTP サーバーへの UDP 123 が通るようにしてください。

## 4. ロガーの設定 `[time]`

Web 画面では「2. ログ設定」の「時刻の基準」で選びます(保存すると下の `[time]` になります)。設定ファイル(TOML)で書く場合は `[time]` を書きます。よく使う項目だけ載せます。

```toml
[time]
source = "ntp"                     # ntp / plc / local
ntp_servers = ["192.168.1.1"]      # ロガー自身も NTP サーバーとの差を測る(複数可)
on_unsynced = "wait"               # 同期できるまで記録を待つ(Pi 4 におすすめ)
sync_wait_s = 120                  # 待つのは最大 120 秒。過ぎたら警告つきで記録を始める
warn_offset_ms = 1000              # 差がこれを超えたら警告
```

| 項目 | 既定 | 意味 |
|---|---|---|
| `source` | `ntp` | 時刻の基準 |
| `ntp_servers` | なし | ロガーが自分で差を測る NTP サーバー。空なら OS の同期(chrony / w32time)をそのまま信じて、状態の確認だけする |
| `ntp_interval_s` | 64 | NTP で差を測る間隔(16 秒以上) |
| `apply_ntp_offset` | `true` | `false` にすると、NTP との差は記録するだけで時刻は補正しない |
| `check_interval_s` | 60 | PLC の時計を読む間隔(`plc` のとき必須) |
| `smoothing` | 5 | 直近何回の測定の中央値を使うか。1 回だけの外れ値は無視される |
| `max_slew_ppm` | 500 | 小さな補正は急に変えず、1 秒あたり最大 0.5 ms ずつ近づける(記録の時刻が飛んだり戻ったりしない) |
| `step_threshold_ms` | 1000 | これより大きな差は一気に直す。そのときは `time_step` イベントを残す |
| `on_unsynced` | `warn` | `wait` にすると同期できるまで記録を待つ |
| `max_sync_age_s` | 自動 | 最後の同期からこれ以上経つと警告。既定は測定間隔の 10 倍 |

NTP サーバーにつながらないときも、記録は止まりません。端末の時計のまま記録して、警告を出します。

## 5. PLC の時計を基準にする

```toml
[time]
source = "plc"
check_interval_s = 10     # 10 秒ごとに PLC の時計を読む
```

PLC の時計は **読むだけ** です。読む回数は `check_interval_s` ごとに 1 回なので、スキャンタイムへの影響はありません。測った差の傾きから、PLC の時計の進み・遅れ(ドリフト、ppm)も計算して、測定の合間の補正に使います。

- **Rockwell(CompactLogix / ControlLogix)**: 追加の準備は要りません。コントローラーの時計を CIP で読みます。
- **Beckhoff(TwinCAT 3)**: PLC 側に時刻用の変数を 1 つ追加して、ドライバの `time_symbol`(画面では「PLC 時刻の変数」)に指定します **[推測: 実機で確認が必要]**。
- **OPC UA サーバー**: 受け取った値に付いている機器側のタイムスタンプを使い、サーバーの時計との差で補正します([OPC UA ガイド](opcua.md))。

```iecst
// GVL に追加(Tc2_System ライブラリ)
VAR_GLOBAL
    nSysTime : ULINT;   // FILETIME(1601 年からの 100 ns 単位、UTC)
END_VAR

// 周期タスクのどこかで毎回実行
GVL.nSysTime := F_GetSystemTime();
```

```toml
[driver]
kind = "beckhoff"
ams_net_id = "5.12.34.56.1.1"
ip = "192.168.1.20"
time_symbol = "GVL.nSysTime"
```

PLC の時計が読めないときは、自動で `ntp` に切り替えて警告を出します。

## 6. 同期できているか確認する

Web 画面では「5. システム設定」の「時刻同期の確認」で、NTP サーバーを入れて「確認」を押します。ターミナルでは、このコマンドで状態を確認できます(管理者権限は不要。インストーラー版の Windows は `PLCLogger.exe cli timesync ...`)。

```bash
plclogger timesync --server 192.168.1.1
```

```
OS: chrony synchronized=True source=192.168.1.1 offset_ms=0.012 stratum 3, leap Normal
NTP: 192.168.1.1 (stratum 3) offset=+0.214 ms delay=0.611 ms
state: ok
```

- `state` が `ok` なら問題なし、`warn` は記録できるが注意あり、`unsynced` は基準と同期できていない状態です。
- `--json` を付けると、Web 画面が受け取るのと同じ内容(補正量、最後の同期時刻、ドリフト、警告)が表示されます。
- 記録中は、ターミナルの状態表示に `time=ntp/ok corr=0.214ms` のように出ます。警告があれば `!` の行で表示します。
- 測った差は記録ファイルの `event` 表に残ります(`ntp_offset`、`clock_offset`、`time_step`、`time_warning` など)。

## 7. 警告と対処

| 警告 | 対処 |
|---|---|
| NTP サーバーに接続できません | IP、UDP 123 番のファイアウォール、ネットワークを確認 |
| 端末(OS)の時計が NTP と同期していません | 2 章(Pi)/ 3 章(Windows)の設定を確認 |
| 端末(OS)の時刻同期状態を確認できません | chrony / w32time が無い。`ntp_servers` を書けばロガー自身が差を測れる |
| 端末の時計が明らかにずれています | Pi の起動直後。ネットワークにつながるまで待つか、`on_unsynced = "wait"` |
| 端末の時計が NTP から大きくずれています | 補正して記録しているので記録は正しい。OS の同期設定は見直す |
| PLC の時計とロガーの時計の差がしきい値を超えています | PLC の時計が合っているか確認。PLC の時計はロガーからは直しません |
| PLC の時計を読めないため、時刻の基準を NTP に切り替えました | Beckhoff は `time_symbol` の設定、Rockwell は接続を確認 |
| 最後の時刻同期から時間が経っています | 基準と通信できていない。ドリフトの推定で補正を続けています |
