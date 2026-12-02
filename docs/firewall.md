<!-- このファイルは非公開リポジトリから自動でコピーしています。ここを直接直しても次のリリースで上書きされます。 -->
# 他の PC から画面を開くときのファイアウォール設定

[使い方ガイド](README.md)の続きです。PLCLogger の画面を、同じ LAN の他の PC やタブレットから開くとき(「5. システム設定」の「LAN に公開」)に、おすすめの守り方をまとめました。

> **ポイント**: 「パスワードを 2 つ設定する」「ファイアウォールで、画面を見る PC の IP アドレスだけを通す」「インターネットには公開しない」の 3 つです。PLCLogger の画面は HTTP(暗号化なし)なので、通す相手を絞ることがいちばん効きます。

## 目次

1. [まず PLCLogger の画面で設定する](#1-まず-plclogger-の画面で設定する)
2. [Windows のファイアウォール](#2-windows-のファイアウォール)
3. [Raspberry Pi のファイアウォール(ufw)](#3-raspberry-pi-のファイアウォールufw)
4. [つながるか確かめる](#4-つながるか確かめる)
5. [離れた場所から見たいとき](#5-離れた場所から見たいとき)

---

## 1. まず PLCLogger の画面で設定する

「5. システム設定」を開きます(右上で管理者としてログインしておきます。初期パスワードは `1`)。

**① パスワードを 2 つ設定する**

- **管理者パスワード**: 初期パスワード `1` から、12 文字以上の推測されにくいものに変えます。
- **閲覧用パスワード**: LAN に公開するときは設定してください。設定しないと、LAN のだれでも記録したログ・CSV・設定・PLC の IP アドレスを見られます。

![パスワードの設定](images/web_24_fw_passwords.png)

**② LAN に公開する**

「同じ LAN の他の PC やタブレットから開けるようにする」をオンにし、「保存」→「再起動して反映」を押します。他の PC から開くアドレス(例: `http://192.168.10.20:8080/`)がこの欄に出ます。ポート番号を変えた場合は、下のファイアウォール設定の `8080` もその番号に読み替えてください。

![LAN に公開する](images/web_25_fw_lan.png)

## 2. Windows のファイアウォール

インストーラーは、Windows Defender ファイアウォールに **「PLCLogger Web」** という受信の規則を作ります。この規則は「ドメイン / プライベート ネットワークで、PLCLogger.exe へのすべての受信を許可」になっています。これを **TCP 8080 と、画面を見る PC の IP アドレスだけ** に絞ります。

> ⚠️ **PLCLogger を更新(新しい版のセットアップを実行)すると、この規則は初期状態に作り直されます。** 更新のあとは、もう一度この章の設定をしてください。

### 2-1. 画面で設定する

1. スタートメニューで「**セキュリティが強化された Windows Defender ファイアウォール**」を検索して開きます(または `Win + R` で `wf.msc`)。管理者の許可を求められたら「はい」。
2. 左の「**受信の規則**」を選び、一覧の「**PLCLogger Web**」をダブルクリックします。
3. 「**プロトコルおよびポート**」タブ
    - プロトコルの種類: **TCP**
    - ローカル ポート: **特定のポート** → `8080`
4. 「**スコープ**」タブ
    - リモート IP アドレス: **これらの IP アドレス** → 「追加」で画面を見る PC の IP アドレスを入れます(例: `192.168.10.21`)。複数あれば 1 つずつ追加します。範囲(`192.168.10.21-192.168.10.30`)も指定できます。
    - ローカル IP アドレスは「任意の IP アドレス」のままで構いません。
5. 「**詳細設定**」タブ
    - プロファイル: **ドメイン** と **プライベート** だけにチェック(**パブリックは外す**)。
6. 「OK」を押して閉じます。

> 画面を見る PC の IP アドレスは、その PC で `ipconfig` を実行すると「IPv4 アドレス」に出ます。DHCP で変わる PC は、IT 担当に固定してもらうか、範囲で指定してください。

### 2-2. PowerShell で設定する(まとめて設定したいとき)

PowerShell を **管理者として実行** し、IP アドレスを書き換えて実行します。

```powershell
# 画面を見る PC の IP アドレス(カンマ区切りで複数可)
$viewers = "192.168.10.21", "192.168.10.22"

Set-NetFirewallRule -DisplayName "PLCLogger Web" -Protocol TCP -LocalPort 8080 `
    -RemoteAddress $viewers -Profile Domain,Private

# 確かめる
Get-NetFirewallRule -DisplayName "PLCLogger Web" | Format-Table DisplayName, Enabled, Profile, Action
Get-NetFirewallRule -DisplayName "PLCLogger Web" | Get-NetFirewallPortFilter    | Format-Table Protocol, LocalPort
Get-NetFirewallRule -DisplayName "PLCLogger Web" | Get-NetFirewallAddressFilter | Format-Table RemoteAddress
```

元に戻すとき(PLCLogger.exe へのすべての受信を許可、インストール直後と同じ):

```powershell
Set-NetFirewallRule -DisplayName "PLCLogger Web" -Protocol Any -RemoteAddress Any -Profile Domain,Private
```

LAN に公開しない(この PC だけで使う)なら、規則を無効にしても PLCLogger は動きます。

```powershell
Disable-NetFirewallRule -DisplayName "PLCLogger Web"
```

### 2-3. InTouch 中継を使うとき

InTouch の PC で中継(TCP 8765)を動かす場合は、その PC でも同じように、**ロガー PC の IP アドレスだけ** を通してください。中継も同じ「PLCLogger Web」規則で許可されているので、2-1 / 2-2 の `8080` を `8080,8765`(PowerShell では `-LocalPort 8080,8765`)にし、リモート IP にロガー PC を加えます。中継だけを使う PC なら `8765` とロガー PC の IP だけにします。

## 3. Raspberry Pi のファイアウォール(ufw)

Raspberry Pi OS は、初期状態ではファイアウォールが動いていません。`install.sh` で自動起動を選ぶと LAN に公開した状態で起動するので、ufw で絞ることをおすすめします。

> ufw は Raspberry Pi OS に最初から入っていないことがあります。インターネットにつながる間に `sudo apt install ufw` で入れるか、IT 担当に入れてもらってください。

> ⚠️ **SSH で操作している場合は、先に SSH(22 番)を許可してください。** 許可しないまま有効にすると、SSH でつながらなくなります。

```sh
# 1) SSH を許可(操作に使う PC の IP アドレス)
sudo ufw allow from 192.168.10.5 to any port 22 proto tcp

# 2) PLCLogger の画面を許可(画面を見る PC ごとに 1 行)
sudo ufw allow from 192.168.10.21 to any port 8080 proto tcp
sudo ufw allow from 192.168.10.22 to any port 8080 proto tcp
#    範囲で許可するとき: sudo ufw allow from 192.168.10.0/24 to any port 8080 proto tcp

# 3) それ以外の受信は拒否して有効にする
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable

# 4) 確かめる
sudo ufw status numbered
```

`sudo ufw status numbered` の表示例(実際に実行した結果):

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 8080/tcp                   ALLOW IN    192.168.10.21
[ 2] 22/tcp                     ALLOW IN    192.168.10.5
[ 3] 8080/tcp                   ALLOW IN    192.168.10.22
```

- 規則を消すときは `sudo ufw delete 番号`(番号は `status numbered` の左の数字)。
- PLC との通信(ロガーから PLC へ出ていく通信)は `default allow outgoing` なので止まりません。
- Beckhoff を使う場合、ADS の返事は Pi から始めた通信への応答なので、追加の許可は不要です **[推測]**。ADS 通知(`mode = "notify"`)が届かないときは、PLC の IP アドレスから TCP 48898 を許可してください: `sudo ufw allow from <PLC の IP> to any port 48898 proto tcp`

## 4. つながるか確かめる

1. 許可した PC のブラウザで `http://(PLCLogger の PC の IP アドレス):8080/` を開き、画面が出ることを確かめます。
2. 許可していない PC(あれば)で同じアドレスを開き、**つながらない(時間切れになる)** ことを確かめます。
3. 閲覧用パスワードを設定した場合は、ログインしないと何も表示されないことを確かめます。

つながらないときは、[使い方ガイド 10 章](README.md#10-困ったとき)の「他の PC から開けない」も見てください。

## 5. 離れた場所から見たいとき

> LAN が 2 つある PC で、PLC の LAN には画面を出さず、もう 1 つの LAN だけに出したいときは [2 つ目の LAN を外部向けにする](client-lan.md) を見てください。


ルーターのポート開放などで **インターネットに直接公開しないでください。** PLCLogger の画面は暗号化されておらず、インターネットからの攻撃に耐える作りではありません。事務所や自宅から見たいときは、会社の VPN でつないだうえで LAN と同じように開くか、リモートデスクトップで PLCLogger の PC(または LAN 内の PC)に入って開いてください。
