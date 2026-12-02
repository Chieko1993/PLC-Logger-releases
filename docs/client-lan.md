<!-- このファイルは非公開リポジトリから自動でコピーしています。ここを直接直しても次のリリースで上書きされます。 -->
# 2 つ目の LAN を外部向けにする(PLC の LAN と分ける)

[使い方ガイド](README.md)の続きです。LAN を 2 つ持つ PC / Raspberry Pi で、**1 つは PLC とつなぐ LAN(収集だけ)**、**もう 1 つは画面と Web API を出す外部向けの LAN** に分ける設定です。タブレットや事務所の PC、ほかの機器から PLCLogger の画面を見たり、Web API で値を読んだりするときに使います。

> **ポイント**: PLC の LAN には画面も API も出さず、外部の機器は PLC の LAN に入れないようにします。PLCLogger は外部向けの LAN のアドレスとこの PC 自身(127.0.0.1)だけで待ち受け、2 つの LAN の間はつなぎません(転送・NAT・ブリッジをしない)。

## 目次

1. [構成](#1-構成)
2. [画面で LAN を選ぶ](#2-画面で-lan-を選ぶ)
3. [Raspberry Pi: 外部向けの LAN を作る](#3-raspberry-pi-外部向けの-lan-を作る)
4. [Windows: 外部向けの LAN を作る](#4-windows-外部向けの-lan-を作る)
5. [外部向けの LAN の機器に時刻を配る](#5-外部向けの-lan-の機器に時刻を配る)
6. [「NAT ルーター」にしない理由](#6-nat-ルーターにしない理由)
7. [つながるか確かめる](#7-つながるか確かめる)
8. [困ったとき](#8-困ったとき)

---

## 1. 構成

```text
 PLC ── スイッチ ── [LAN1] PLC 用 LAN          192.168.1.30   ← PLC と通信するだけ。画面は出さない
                      │
                PLCLogger の PC / Raspberry Pi       (2 つの LAN の間は中継しない)
                      │
 機器 ─ Wi-Fi / スイッチ ─ [LAN2] 外部向けの LAN  192.168.50.1:8080  ← 画面と Web API はここだけ
```

| | PLC 用 LAN(LAN1) | 外部向けの LAN(LAN2) |
|---|---|---|
| 使い道 | PLC からの収集 | 画面・Web API(ログイン・`/ws/live` など、今ある API そのまま) |
| PLCLogger の待ち受け | しない | する(+ この PC 自身の 127.0.0.1) |
| IP アドレス | 今まで通り(工場の決まりに合わせる) | **固定**。例 `192.168.50.1/24`(PLC 用 LAN と重ならない範囲) |
| 機器のアドレス | ― | DHCP(この PC が配る、例 .100〜.199)か手で固定 |
| ゲートウェイ・DNS | 今まで通り | 配らない(外部の機器がこの PC を通ってどこかへ出ることはない) |

LAN2 は、Raspberry Pi なら **内蔵 Wi-Fi をアクセスポイントにする** か、**USB の LAN アダプターを足して有線にする**(その先にスイッチや Wi-Fi のアクセスポイント)のどちらかです。Windows PC は 2 つ目の LAN ポートか USB の LAN アダプターを使います。

## 2. 画面で LAN を選ぶ

「5. システム設定」の「**ネットワーク**」カードで選びます(管理者でログインしておきます)。

| 項目 | 選ぶもの |
|---|---|
| PLC 用 LAN | PLC がつながっている LAN の、この PC のアドレス(例 `192.168.1.30 (192.168.1.0/24 ・ eth0)`) |
| 画面と外部向けの通信(Web API)を開く LAN | 外部向けの LAN の、この PC のアドレス(例 `192.168.50.1 (192.168.50.0/24 ・ wlan0)`)。ほかに「この PC だけ(公開しない)」「すべての LAN」 |

「保存」→「再起動して反映」で切り替わります。

- **外部向けの LAN を 1 つ選ぶと、その LAN とこの PC 自身からだけ開けます。** PLC 用 LAN からは開けなくなります。この PC からはいつでも `http://127.0.0.1:8080/` で開けます。
- 2 つに同じ LAN は選べません。範囲が重なっているとき、「すべての LAN」で公開しているとき、保存した接続先の PLC が外部向けの LAN の中にあるとき(または PLC 用 LAN の外にあるとき)は、カードに注意が出ます。
- PLC 用 LAN は、「ネットワークから機器を探す」の既定の LAN、ADS ルートの「この PC の IP アドレス」の最初の候補になります。PLC への通信がどの LAN を通るかは、PLC の IP アドレスから Windows / Linux が決めます(LAN を正しく分けていれば PLC 用 LAN を通ります)。
- 外部向けの LAN の **ケーブルが抜けていたり Wi-Fi の準備がまだだったりしても、PLCLogger は起動して収集します。** そのアドレスが PC にない間はこの PC からだけ開け、つながると自動で外部向けの LAN でも待ち受けます(収集中は自動では切り替えません。「再起動して反映」を押してください)。Raspberry Pi で下のスクリプトを使った場合は、最初から待ち受けます。
- 起動オプション `--host 192.168.50.1`(Windows のインストーラー版は settings.ini の `host = 192.168.50.1`)でも同じです。起動オプションは画面の設定より優先されるので、画面で選ぶときは settings.ini の `host =` は空のままにしてください。

## 3. Raspberry Pi: 外部向けの LAN を作る

Raspberry Pi 用のバンドル(とインストール後の `/opt/plclogger/`)に入っている **`client-lan.sh`** で設定します。インターネット接続は要りません。対応は Raspberry Pi OS Bookworm / Trixie(NetworkManager)です。

> ⚠️ **SSH で操作しているときは、PLC 用 LAN(外部向けにしない方)からつないでください。** 外部向けにする LAN でつないでいると、スクリプトは止まります。

スクリプトがすること:

1. 外部向けの LAN に固定アドレス(既定 `192.168.50.1/24`)を付ける。Wi-Fi のときはアクセスポイントにする(WPA2、パスワード必須)
2. その LAN だけに DHCP を出す(既定 .100〜.199。**ゲートウェイと DNS は配らない**)
3. **IP 転送をオフ**(`net.ipv4.ip_forward = 0`)。NAT・ブリッジは作らない
4. chrony が入っていれば、その LAN の機器に **時刻を配る**(NTP。この Pi の時計が基準。[5 章](#5-外部向けの-lan-の機器に時刻を配る))
5. その LAN から受けるのは **PLCLogger のポート・DHCP・ping・NTP だけ** にするファイアウォール(nftables)。PLC 用 LAN の通信には触りません。外部向けの LAN との転送も止めます
6. (聞かれたら `Y`)PLCLogger が外部向けの LAN とこの Pi だけで待ち受けるように設定して再起動

### 3-1. Pi の Wi-Fi をアクセスポイントにする(いちばん手軽)

PLC 用 LAN は有線(eth0)、外部向けの LAN は内蔵 Wi-Fi(wlan0)にします。

```bash
sudo /opt/plclogger/client-lan.sh ap --ssid plclogger-line1 --country JP
#   Wi-Fi のパスワードを聞かれます(12 文字以上をおすすめ)
#   「PLCLogger の画面と Web API を、この外部向け LAN (192.168.50.1) とこの Pi からだけ開けるようにしますか?」→ Y
```

- 機器はこの Wi-Fi(`plclogger-line1`)につなぎ、`http://192.168.50.1:8080/` を開きます。
- Pi 内蔵の Wi-Fi(2.4 GHz)は、つなぐ機器が数台(目安 5 台くらいまで)の用途向けです。台数が多い・電波が届きにくいときは 3-2 の外付けアクセスポイントにしてください。
- チャンネルは `--channel 1〜13`(既定 6)。工場の Wi-Fi とぶつからないものを選びます。

### 3-2. 2 つ目の有線 LAN に DHCP を出す(外付けのスイッチ・アクセスポイント)

USB の LAN アダプターを足し、その先にスイッチや Wi-Fi のアクセスポイントをつなぎます。どちらの LAN が eth0 / eth1 かは `ip -br addr` で確かめてください(PLC 用 LAN に今のアドレスが付いている方が PLC 側です)。

```bash
ip -br addr                                   # どれが PLC 用 LAN か確かめる
sudo /opt/plclogger/client-lan.sh router --iface eth1
```

- Wi-Fi ルーターをつなぐときは **「アクセスポイント(ブリッジ)モード」にし、ルーター側の DHCP を切ってください**(DHCP はこの Pi が出します)。インターネット回線(WAN)はつながないでください。
- DHCP を使わず、機器の IP を手で決めるときは `--no-dhcp`。

### 3-3. よく使うオプション・確認・元に戻す

| オプション | 意味 |
|---|---|
| `--address 192.168.60.1/24` | 外部向けの LAN の範囲を変える(PLC 用 LAN と重なる範囲は止まります) |
| `--dhcp 100-199` / `--no-dhcp` | 配るアドレスの範囲 / DHCP を出さない |
| `--port 8080` | 外部向けの LAN から受け付ける PLCLogger のポート(省略時は画面で設定したポート) |
| `--allow-ssh` | 外部向けの LAN からの SSH も受け付ける(既定は受け付けない) |
| `--no-ntp` | 外部向けの LAN の機器に時刻を配らない(既定は chrony があれば配る) |
| `--logger yes` / `--logger no` | PLCLogger の待ち受けを、質問なしで外部向けの LAN にする / 変えない |

```bash
sudo /opt/plclogger/client-lan.sh status     # 接続・貸し出し中のアドレス・ファイアウォール・IP 転送・時刻の配信
sudo /opt/plclogger/client-lan.sh remove     # 元に戻す(PLCLogger の待ち受けは画面で選び直す)
```

機器にいつも同じアドレスを渡したいときは、`/etc/plclogger/client-lan-dnsmasq.conf` の最後に `dhcp-host=aa:bb:cc:dd:ee:ff,192.168.50.20` のように足して `sudo systemctl restart plclogger-client-lan-dhcp` を実行します(MAC アドレスは `status` の貸し出し一覧に出ます)。Android はふだん Wi-Fi ごとにランダムな MAC を使うので、その Wi-Fi の設定で「デバイスの MAC」を使うようにしてください。

> ufw を使っている場合は、スクリプトが外部向けの LAN の規則(PLCLogger のポート・DHCP・NTP)を ufw にも足します。

## 4. Windows: 外部向けの LAN を作る

Windows には DHCP サーバーがないので、**外部向けの LAN に Wi-Fi ルーター(またはアクセスポイント + DHCP)を置き、PC はその LAN に固定アドレスでつなぐ** のが簡単です。

### 4-1. 2 つ目の LAN に固定アドレスを付ける

例: 外部向けの LAN を `192.168.50.0/24`、PC を `192.168.50.1`、Wi-Fi ルーターの DHCP を `.100〜.199` にする場合。

1. Wi-Fi ルーターの LAN 側アドレスを `192.168.50.254` などにし、DHCP の範囲を `.100〜.199` にします。**WAN(インターネット回線)にはつなぎません。**
2. PC の 2 つ目の LAN ポートとルーターの LAN ポートをケーブルでつなぎます。
3. PowerShell を **管理者として実行** し、2 つ目の LAN に固定アドレスを付けます(**ゲートウェイは入れない**)。

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, MacAddress   # 2 つ目の LAN の名前を確かめる
$if = "イーサネット 2"                                                          # ← 2 つ目の LAN の名前
New-NetIPAddress -InterfaceAlias $if -IPAddress 192.168.50.1 -PrefixLength 24  # -DefaultGateway は付けない
Set-DnsClient -InterfaceAlias $if -RegisterThisConnectionsAddress $false
```

画面で設定するときは「ネットワーク接続」→ 2 つ目の LAN → プロパティ →「インターネット プロトコル バージョン 4」で IP アドレス `192.168.50.1`、サブネット マスク `255.255.255.0`、**デフォルト ゲートウェイと DNS は空** にします。

### 4-2. PLCLogger の待ち受けとファイアウォール

1. PLCLogger の「5. システム設定」→「ネットワーク」で、PLC 用 LAN と外部向けの LAN(`192.168.50.1`)を選び、「保存」→「再起動して反映」(2 章)。
2. Windows ファイアウォールの「PLCLogger Web」規則を、**外部向けの LAN のアドレスと範囲だけ** に絞ります([ファイアウォール設定](firewall.md) 2 章と同じ規則です)。

```powershell
Set-NetFirewallRule -DisplayName "PLCLogger Web" -Protocol TCP -LocalPort 8080 `
    -LocalAddress 192.168.50.1 -RemoteAddress 192.168.50.0/24 -Profile Domain,Private
Set-NetConnectionProfile -InterfaceAlias "イーサネット 2" -NetworkCategory Private   # パブリックだと規則が効かない
```

> PLCLogger を更新すると、この規則は初期状態に戻ります。更新のあとはもう一度実行してください。

### 4-3. 2 つの LAN の間を中継しないことを確かめる

```powershell
Get-NetIPInterface -AddressFamily IPv4 | Where-Object Forwarding -eq Enabled   # 何も出なければ OK
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters -Name IPEnableRouter   # 0 なら OK
```

何か出たときは `Set-NetIPInterface -InterfaceAlias "イーサネット 2" -Forwarding Disabled` で止めます。

- **「インターネット接続の共有(ICS)」と「モバイル ホットスポット」は使わないでください。** どちらも 2 つの LAN の間を NAT でつなぐ機能です。モバイル ホットスポットは、機器がつながっていない時間が続くと自動で切れることもあり、24 時間の運用にも向きません。
- Windows では、ケーブルが抜けると固定アドレスが消えます。そのときも PLCLogger は収集を続け、つながると外部向けの LAN でも待ち受けます(2 章)。

## 5. 外部向けの LAN の機器に時刻を配る

外部向けの LAN の機器(タブレット・PC・カメラなど)の時計を、**PLCLogger の PC の時計に合わせる** ための設定です。機器の記録と PLCLogger の記録の時刻をそろえられます。PLCLogger の PC が NTP サーバーになり、外部向けの LAN の機器はそこに問い合わせます(外部向けの LAN からだけ受け付けます)。

- 基準は **この PC の OS の時計** です。この PC は今まで通り工場の NTP サーバーに合わせてください([時刻同期ガイド](timesync.md) 2・3 章)。工場の NTP サーバーに届かないときも、この PC の時計で配り続けます(機器どうし・PLCLogger との時刻はそろったまま)
- PLCLogger の `[time] source = "plc"`(PLC の時計を基準)のときは、記録の時刻は OS の時計に補正を足したものです。補正の量は画面の「3. 収集・モニタ」と Web API の `/api/time`(`correction_ms`)で分かるので、機器側で必要なら足してください

### Raspberry Pi

`client-lan.sh` が、chrony に外部向けの LAN からの問い合わせを許可します(`/etc/chrony/conf.d/plclogger-client-lan.conf` に `allow 192.168.50.0/24` と `local stratum 10`)。ファイアウォールも外部向けの LAN からの UDP 123 だけを通します。chrony が入っていない(初期状態の `systemd-timesyncd` のまま)ときは配れないので、時刻同期ガイド 2 章で chrony を入れてから、もう一度スクリプトを実行してください。

```bash
chronyc clients        # 時刻を問い合わせてきた機器の一覧
```

### Windows

PowerShell を **管理者として実行** します(`192.168.50.1` / `192.168.50.0/24` は外部向けの LAN に合わせて書き換え)。

```powershell
# NTP サーバーを有効にする(工場の NTP に届かないときも、この PC の時計で答える)
Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer -Name Enabled -Value 1
Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\Config -Name AnnounceFlags -Value 5
Set-Service w32time -StartupType Automatic
Restart-Service w32time
w32tm /config /update

# 外部向けの LAN からの NTP(UDP 123)だけを通す
New-NetFirewallRule -DisplayName "PLCLogger 時刻の配信 (NTP)" -Direction Inbound -Action Allow -Protocol UDP `
    -LocalPort 123 -LocalAddress 192.168.50.1 -RemoteAddress 192.168.50.0/24 -Profile Domain,Private
```

確かめるときは、外部向けの LAN の別の Windows PC で `w32tm /stripchart /computer:192.168.50.1 /samples:3` を実行し、差(o:)が出れば届いています。

> Windows の時刻同期(w32time)は、既定の設定では数十 ms 程度ずれることがあります。精度が要るときは時刻同期ガイド 3 章の設定で工場の NTP に細かく合わせてください。元に戻すときは `Enabled` を `0` にして `Restart-Service w32time`、ファイアウォールの規則は `Remove-NetFirewallRule -DisplayName "PLCLogger 時刻の配信 (NTP)"`。

## 6. 「NAT ルーター」にしない理由

家庭のルーターのような「NAT ルーター」は、内側の機器を外側の LAN(ここでは PLC の LAN)へつなぐ機能です。それをすると、外部向けの LAN の機器から PLC に直接届いてしまいます。この章の設定は **ルーターの役目のうち「アドレスを配る(DHCP)」「Wi-Fi の親機になる」だけ** を使い、転送・NAT はしません。

| | この章の設定 | NAT ルーター |
|---|---|---|
| 外部の機器に IP を配る | ✅ | ✅ |
| 外部の機器 → PLCLogger の画面・API | ✅(決めたポートだけ) | ✅ |
| 外部の機器 → PLC の LAN | ❌ 届かない(転送オフ + ファイアウォール) | ⚠️ 届く |
| 外部の機器 → インターネット | ❌(ゲートウェイを配らない) | 回線があれば届く |
| PLC の LAN → 外部向けの LAN の機器 | ❌ | ❌ |

PLC の値は、PLCLogger が PLC 用 LAN で読み、外部の機器は PLCLogger の Web API からもらいます。PLCLogger には PLC のタグの値を書き換える API はありません。設定の変更や収集の開始・停止には管理者パスワードが要るので、外部向けの LAN に出すときは管理者パスワードと閲覧用パスワードを設定してください([ファイアウォール設定](firewall.md) 1 章)。

## 7. つながるか確かめる

1. 外部向けの LAN の機器で `http://192.168.50.1:8080/` を開き、画面が出ることを確かめます。
2. PLC 用 LAN の PC(あれば)で `http://192.168.1.30:8080/`(PLC 用 LAN 側のアドレス)を開き、**つながらない** ことを確かめます。
3. 外部向けの LAN の機器から PLC の IP アドレスに ping して、**届かない** ことを確かめます。
4. 「5. システム設定」の「ネットワーク」カードに注意が出ていないことを確かめます。

## 8. 困ったとき

| こんなとき | 確かめること |
|---|---|
| Android が「インターネットに接続されていません」と出して切る | ゲートウェイを配らないため出ます。その Wi-Fi の通知や設定で「接続を維持」を選んでください。SIM 入りの機器は、モバイル データを切るか「Wi-Fi のみ」にしてください |
| 機器に IP が配られない | Pi: `client-lan.sh status` で DHCP が `active` か。外付けの Wi-Fi ルーターの DHCP が残っていないか(2 つの DHCP がぶつかる) |
| 画面が「この PC だけ」のまま | 「ネットワーク」カードの注意を見ます。外部向けの LAN のアドレスが PC にない(ケーブル・Wi-Fi・アダプターが無効)。つながったら、収集中でなければ自動で切り替わります |
| 外部向けの LAN を変えたい | Pi: `client-lan.sh` を別のオプションでもう一度実行(前の設定は置き換わります)。そのあと画面で外部向けの LAN を選び直します |
| PLC が見つからない・つながらない | 「ネットワーク」カードの PLC 用 LAN が正しいか。PLC の IP アドレスが PLC 用 LAN の範囲にあるか(範囲外なら注意が出ます) |
