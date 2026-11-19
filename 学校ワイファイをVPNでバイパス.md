# 学校VPNの使い方

仙台高専の学生向けです。学校の VPN を初めて使う人を想定しています。
接続ファイルの受け取りから、Windows と Linux（Ubuntu）での接続、切れているかの確認までを順に書いています。

> **接続する前に、次の3つだけ先に読んでください。**
>
> 1. Surfshark などの他社 VPN がオンだと、学内プロキシへ届きません。
>    学校 VPN を使うあいだは、他社 VPN をオフにします。
> 2. ダウンロードする `.ovpn` には、あなた専用の秘密鍵が入っています。他人に渡さないでください。SNS、チャット、Git にも上げないでください。
> 3. ポータルで決める PIN は、同じ接続ファイルを再ダウンロードするために必要です。忘れると、そのユーザーIDではファイルを取り直せません。

詳しくは [注意事項](#2-注意事項) です。

## 目次

1. [はじめに](#1-はじめに)
2. [注意事項](#2-注意事項)
3. [プロファイルの発行](#3-プロファイルの発行)
4. [Windows](#4-windows)
5. [Linux](#5-linux)
6. [接続確認](#6-接続確認)
7. [よくあるトラブル](#7-よくあるトラブル)

## 1. はじめに

この VPN に接続すると、インターネットへの IPv4 通信は学校の VPN サーバーを通って外に出ます。
出口のアドレスは `133.18.140.34` です。使い終わったら切断します。

接続の経路は、学内の HTTP プロキシ `wproxy.net.sendai-nct.ac.jp` のポート `8080` を経由して、VPN サーバーの
TCP 443 へ届く形です。
そのため、接続時には学内アカウントの ID とパスワードを求められます。

次の4つは、名前が似ていても別のものです。

| 名前 | いつ使うか | 入手 |
| --- | --- | --- |
| ユーザーID | ポータルで、自分の接続ファイルを区別する名前 | 自分で決める。半角英数字 3〜32 文字 |
| 配布用パスコード | ポータルで接続ファイルを受け取るとき | mJ9@hf353WjL |
| PIN | 初めてのユーザーIDの登録と、再ダウンロード | 自分で決める。8 文字以上 128 文字以下 |
| 学内アカウント | VPN を接続するときのプロキシ認証 | 学校の ID とパスワード |

用意するものは次です。

- Windows または Linux の PC。手順の Linux は Ubuntu を中心に書いています。
- ブラウザ。
- 管理者から受け取った配布用パスコード。
- 学内アカウントの ID とパスワード。
- 自分で決めるユーザーIDと PIN。

ユーザーIDは学内アカウントの ID とは別です。学籍番号そのものを使う必要はありません。
大文字と小文字は区別されます。決めたつづりをメモしておきます。

## 2. 注意事項

> **他社 VPN はオフにします。**
> Surfshark などに接続したままだと、学内プロキシ `wproxy.net.sendai-nct.ac.jp` へ届きません。
> 学校 VPN の接続ボタンを押す前に、他社 VPN を切断してください。
>
> **`.ovpn` は秘密鍵です。**
> ファイルの中に、あなた専用の秘密鍵が入っています。
> 友達に送る、SNS やチャットに貼る、GitHub などの Git にコミットする、はしません。
> 課題のリポジトリにも置かないでください。
> ログや画面の `<key>` から `</key>` までも、人に見せないでください。
>
> **PIN は再ダウンロードに使います。**
> パスワードマネージャか、自分だけが分かる場所に残してください。
> PIN を忘れると、同じユーザーIDでは接続ファイルを取り直せません。
> 手元にファイルが残っていれば、今の PC からの接続は続きます。
> ファイルも無くしたときは、管理者にそのユーザーIDの失効を依頼し、別のユーザーIDで発行し直します。

端末をなくした、またはファイルが他人の手に渡ったかもしれないときも、管理者に連絡して失効してもらいます。
失効するまでは、なくした側のファイルでも接続できます。
失効したユーザーIDは再利用できません。新しいユーザーIDを決めて、最初から発行します。

## 3. プロファイルの発行

ブラウザで次の URL を開きます。

<https://133-18-140-34.sslip.io:8443/>

見出しが「学校VPNの接続ファイル」のページです。入力欄は3つです。

1. **ユーザーID**（半角英数字 3〜32 文字）
2. **配布パスコード**（管理者から受け取った文字列を、前後に空白を足さずそのまま）
3. **PIN**（初めてのユーザーIDなら、ここで 8 文字以上 128 文字以下を決める）

PIN には半角と全角の文字を使えます。空白も文字数に入ります。
改行や、画面に表示されない制御文字は使えません。長さが足りていても、制御文字が入っていると同じエラーになります。

予約されていて使えないユーザーIDは次です。大文字と小文字は区別せず拒否されます。

`admin` `administrator` `ca` `client` `crl` `easyrsa` `nobody` `nogroup`
`openvpn` `pki` `root` `server`

`client1` のように、予約語そのものでなければ使えます。

入力したら **ダウンロード** を押します。
`ユーザーID_schoolvpn.ovpn` が降ってきます。
ユーザーIDが `alice01` なら、ファイル名は `alice01_schoolvpn.ovpn` です。

同じユーザーIDのファイルをもう一度受け取るときは、同じユーザーID、同じ PIN、同じ配布用パスコードを入れます。
新しい証明書は作られず、同じ内容のファイルがもう一度降ります。

Windows で拡張子が `.ovpn.txt` になることがあります。
エクスプローラーで拡張子を表示し（表示の設定にある「ファイル名拡張子」。Windows 10 と 11 でメニューの位置は違います）、末尾の `.txt`
を外して `.ovpn` に戻します。

受け取ったファイルは、共有フォルダや共有中のクラウドには置かず、自分の PC だけに残します。

### 発行ページに出るエラー

ページに出るのは、次の文です。
表の番号は、そのときの HTTP ステータスです。画面には出ないので、文の方を照合してください。

| ページに出る文 | 番号 | 意味と対処 |
| --- | --- | --- |
| 配布パスコードが違います。 | 401 | 管理者から受け取ったパスコードと一致していません。この失敗は回数に入ります。 |
| PIN が違います。 | 401 | そのユーザーIDに登録済みの PIN と違います。学内パスワードではありません。この失敗も回数に入ります。 |
| ユーザーIDは半角英数字 3〜32 文字にしてください。 | 400 | 記号、空白、日本語、2 文字以下、33 文字以上は使えません。回数には入りません。 |
| このユーザーIDは予約されているため使えません。 | 400 | 上の予約語です。別の ID にします。回数には入りません。 |
| PIN は 8 文字以上 128 文字以下にしてください。 | 400 | 初めての ID のときだけです。短い、129 文字以上、制御文字を含む、のいずれかです。証明書はまだ作られていません。 |
| 入力内容を確認してください。 | 400 | 欄が空など、フォームとして受け付けられなかったときです。 |
| このユーザーIDは失効済みです。別のIDで発行するか、管理者に連絡してください。 | 403 | 管理者に失効された ID です。別のユーザーIDで最初から発行します。 |
| このユーザーIDはすでに発行されていますが、ポータルの PIN が無いため渡せません。管理者に連絡してください。 | 403 | ポータル以外で作られた証明書です。管理者に連絡します。 |
| 試行が多すぎます。15分ほど待ってから再度お試しください。 | 429 | 同じ接続元から 15 分以内に、パスコード違いまたは PIN 違いが 5 回ありました。待っているあいだは、正しい入力でもこの文になります。 |
| 配布パスコードがサーバーに設定されていません。 | 503 | サーバー側の設定です。管理者に連絡します。 |

「証明書の発行に失敗しました。時間をおいて再度試すか、管理者に連絡してください。」のように、管理者への連絡を求める文が出たときも、PIN
の打ち直しでは直りません。管理者に連絡します。

すでに発行済みの ID に、短い PIN を入れた場合は、長さのエラーではなく「PIN が違います。」になります。

## 4. Windows

学校 VPN のソフトは Windows に入れます。WSL の中では OpenVPN を起動しません。
WSL については [WSL から使う](#44-wsl-から使う) です。

使うクライアントは、次のどちらか一方です。

- [OpenVPN Connect](https://openvpn.net/client/)（OpenVPN 社の公式クライアント）
- [OpenVPN GUI](https://openvpn.net/community-downloads/)（OpenVPN Community。
  Windows 版インストーラーに GUI が含まれます）

メニューはアプリごとに違います。両方入れると、どちらで接続しているか分かりにくくなります。

> 接続ボタンを押す前に、Surfshark などの他社 VPN をオフにしてください。

### 4.1 クライアントをインストールする

公式サイトから入れる方法と、`winget` で入れる方法があります。
`winget` は Windows に入っているパッケージ管理です。パッケージ ID を固定するため、検索語ではなく `--id` と `--exact`
を使います。

OpenVPN のサポート記事にある Connect のコマンドは、
`winget install OpenVPNTechnologies.OpenVPNConnect` です。
同じ記事に、winget の一覧は OpenVPN 社が管理しておらず、最新版より遅れることがある、と書かれています。
最新版にしたいときは、下の公式ページからインストーラーを取ってください。

#### OpenVPN Connect のインストール

1. ブラウザで <https://openvpn.net/client/> を開く。
2. Windows 用インストーラーをダウンロードして実行し、画面の指示に従って入れる。
   公式の配布 MSI は <https://openvpn.net/downloads/openvpn-connect-v3-windows.msi>
   です。
3. スタートメニューから OpenVPN Connect を開く。

`winget` で入れる場合は、スタートメニューで PowerShell を「管理者として実行」し、次を貼り付けます。

```powershell
winget install --id OpenVPNTechnologies.OpenVPNConnect --exact
```

確認が出たら、内容を読んで Y で進めます。文言は winget の版によって違います。
終わったらスタートメニューから OpenVPN Connect を開きます。

#### OpenVPN GUI（Community）

1. ブラウザで <https://openvpn.net/community-downloads/> を開く。
2. Windows 用インストーラー（OpenVPN GUI が入っているもの）をダウンロードして実行し、画面の指示に従って入れる。
   概要は <https://openvpn.net/community/> にあります。
3. スタートメニューから OpenVPN GUI を起動する。
4. 通知領域（時計のそば。隠れているときは `^`）にアイコンが出ることを確認する。

`winget` で入れる場合は、管理者の PowerShell で次を実行します。
この ID は OpenVPN Community の Windows インストーラーです。Connect とは別パッケージです。

```powershell
winget install --id OpenVPNTechnologies.OpenVPN --exact
```

管理者ではない Windows アカウントだと、OpenVPN Administrators グループへの追加を求める画面が出ることがあります。
自分で管理者のパスワードが分からないときは、その PC の管理者に頼んでください。

### 4.2 インポートして接続する

あらかじめ、他社 VPN をオフにしておきます。
接続時にユーザー名とパスワードを求められたら、学内アカウントを入れます。PIN と配布用パスコードは、この画面には使いません。

パスワードを保存する項目があるときは、自分の PC ならオンにします。
共用の PC では保存しません。項目の見出しはアプリの版で違うため、ここでは固定しません。
OpenVPN Connect のプロキシ認証画面の見出しは、この手順を書いた時点では実機で確認していません。

#### OpenVPN Connect で接続する

公式の手順（Import a Profile）では、ファイルからの取り込みは次のいずれかです。

1. OpenVPN Connect を開く。
2. Menu → My Profiles → 追加のアイコン → Upload File で `.ovpn` を選び、確認で OK を押す。
3. または、`.ovpn` をアプリのウィンドウへドラッグして、確認で OK を押す。
4. または、`.ovpn` をダブルクリックして、確認で OK を押す。

接続は、取り込んだプロファイルを選んで Connect を押すか、プロファイルの横のスイッチを入れます。
公式のインストール手順は「select it and select Connect」、クライアント紹介ページはスイッチ、と書いてあります。
画面にある方で接続します。
状態が接続中（active や Connected の表示）になれば接続できています。

#### OpenVPN GUI

コミュニティの説明では、通知領域アイコンのメニューから取り込みます。メニュー表記は英語です。

1. 通知領域の OpenVPN GUI アイコンを右クリックする。
2. Import → Import file... を選び、`.ovpn` を指定する。
3. プロファイルが1つなら、同じメニューの Connect を選びます。
   2つ以上あるときは、プロファイル名の中の Connect を選びます。
4. ユーザー名とパスワードの画面が出たら、学内アカウントを入れる。
5. ログに `Initialization Sequence Completed` が出て、その直後に切断と再接続を繰り返していなければ接続できています。
ログは、同じ右クリックメニューから開きます。

ダイアログが出ず `407 Proxy Authentication Required` になるときは、[407 のとき](#407-のとき)
の置き換えをします。

### 4.3 切断する

- OpenVPN Connect: 接続中のプロファイルを切断する（Disconnect、またはオンになっているスイッチをオフにする）。
- OpenVPN GUI: アイコンを右クリックし、プロファイルの Disconnect を選ぶ。プロファイルが1つなら、メニュー直下の
  Disconnect です。

### 4.4 WSL から使う

WSL を使っている場合も、OpenVPN は Windows 側で接続します。WSL の Ubuntu の中で `openvpn` は起動しません。

Windows 側で学校 VPN に接続したあと、WSL の端末で出口のアドレスを確認します。

```bash
curl --noproxy '*' ifconfig.me
echo
```

`curl` が無いときは、次で入れてからもう一度実行します。

```bash
sudo apt update
sudo apt install curl
```

表示が `133.18.140.34` なら、WSL の通信も学校 VPN を通っています。
`curl` が無いと言われたのではなく、名前が解決できない、または別のアドレスになるときは、次の設定を試します。

Microsoft の説明では、WSL 2 の既定は NAT で、WSL は Windows とは別の仮想ネットワークです。
Windows 11 22H2 以降では、`%UserProfile%\.wslconfig` の `[wsl2]` に
`networkingMode=mirrored` を書くと、VPN との互換性が上がると案内されています。
同じ Windows では `dnsTunneling` の既定値は `true` です。
DNS を Windows 経由にし、VPN 環境での名前解決を改善する機能です。
名前が解決できないときは、明示して `true` にします。

この2つのキーは Windows 11 22H2 以降のものです。Windows 10 の WSL では同じ設定は使えません。
Windows 10 で WSL の通信が VPN を通らないときの対処は、この手順では確認できていません。

この学校 VPN で、Windows 側の接続だけ（ミラーモードにする前）で WSL 2 の出口が `133.18.140.34` になるかは、
この手順書を書いた時点では実機確認していません。上の `curl` で確認してください。

設定ファイルは、初期状態では存在しません。PowerShell で次を実行してメモ帳で開きます。

```powershell
notepad $env:USERPROFILE\.wslconfig
```

中身を次だけにします。すでに別の設定があるときは、`[wsl2]` の節へこの2行を足し、同じキーが重複しないようにします。

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
```

保存したあと、作業中の WSL をすべて終了してから、PowerShell で次を実行します。
`wsl --shutdown` は、動いているすべてのディストリビューションと WSL 2 の仮想マシンを止めます。

```powershell
wsl --shutdown
```

その後、いつもどおり Ubuntu を開き、Windows 側で学校 VPN に接続します。
もう一度 `curl --noproxy '*' ifconfig.me` を実行します。

WSL の中に学内プロキシの設定が残っていると、`apt` や一部のコマンドだけが別の経路を使います。
次で確認します。

```bash
env | grep -i -e http_proxy -e https_proxy -e all_proxy || true
apt-config dump | grep -i proxy || true
```

行が出て、中身が `wproxy.net.sendai-nct.ac.jp` なら、以前入れた学内プロキシ設定です。
自分で入れた覚えがあるときだけ外してください。覚えがない設定は、消す前に授業の環境かどうか確認します。

## 5. Linux

Ubuntu では NetworkManager を使います。
`sudo openvpn --config` は、このプロファイルでは使いません。
理由は [コマンドラインの OpenVPN は使わない](#53-コマンドラインの-openvpn-は使わない) です。

> 接続する前に、Surfshark などの他社 VPN をオフにしてください。

以下のコマンドは bash 向けです。`alice01` は例なので、自分のユーザーIDに置き換えます。

### 5.1 Ubuntu にパッケージを入れる

```bash
sudo apt update
sudo apt install openvpn network-manager-openvpn network-manager-openvpn-gnome
```

インストールの直後、設定の VPN に「ファイルからインポート…」が出ないときは、一度ログアウトして入り直し、設定を開き直します。

### 5.2 NetworkManager で接続する

ダウンロードしたファイルは、自分以外が読めない権限にします。

```bash
ID="alice01"
FILE="$HOME/Downloads/${ID}_schoolvpn.ovpn"
chmod 600 "$FILE"
```

`ID=` の値だけ、ポータルで決めたユーザーIDに変えてから実行します。
ファイルの場所がダウンロード以外なら、`FILE=` もそのパスに変えます。

接続名は、拡張子を除いたファイル名です。`alice01_schoolvpn.ovpn` なら `alice01_schoolvpn` です。

#### 設定画面から入れる

GNOME の設定（Ubuntu の「設定」）を使います。文言は GNOME の日本語訳です。英語のままの画面では、かっこ内の英語を探します。

1. 「設定」を開き、「ネットワーク」を開く。
2. VPN の「+」を押す。この操作の名前は「VPN を追加」（Add VPN）です。
3. 「ファイルからインポート…」（Import from file…）を選び、`ユーザーID_schoolvpn.ovpn` を開く。
4. 開いた編集画面で「詳細…」（Advanced…）を押す。
5. 「プロキシ」タブ（Proxies）を開く。サーバーとポートはファイルから入っているので、変えません。
6. 「プロキシユーザー名」に学内アカウントの ID、「プロキシパスワード」に学内アカウントのパスワードを入れる。PIN と配布用パスコードは入れません。
7. 「適用」で詳細画面を閉じる。
8. 接続の編集画面も、追加または保存のボタンで閉じる。英語のままなら Add または Save です。

「プロキシパスワード」に入れて適用すると、その接続にパスワードが保存されます。
共用の PC ではパスワード欄を空のまま閉じ、接続のたびに入力します。

VPN の一覧に戻ったら、その接続のスイッチをオンにします。オフにすると切断です。

まだパスワードを保存していないと、「HTTP プロキシのユーザー名とパスワードが必要です。」のような画面が出ます。
そこに学内アカウントを入れます。

#### コマンドで入れる

インポートします。

```bash
ID="alice01"
FILE="$HOME/Downloads/${ID}_schoolvpn.ovpn"
chmod 600 "$FILE"
nmcli connection import type openvpn file "$FILE"
nmcli -t -f NAME,TYPE connection show
```

`TYPE` が `vpn` の行にある名前を使います。ファイル名から付く名前は `${ID}_schoolvpn` です。
違う名前が出ているときは、次の `NAME=` をその名前に変えます。

```bash
NAME="${ID}_schoolvpn"
SCHOOL_ID="学内アカウントのID"
nmcli connection modify "$NAME" +vpn.data "http-proxy-username=${SCHOOL_ID}"
```

`SCHOOL_ID=` は学内アカウントの ID です。ポータルのユーザーIDとは限らないので、学校のログイン ID を入れます。

自分の PC でパスワードも保存する場合は、続けて次を実行します。
`read` は入力を画面に出さず、シェルの履歴にも残りません。
パスワードに空白、カンマ、`"`、`\` が含まれるときは、このコマンドは使わず、上の設定画面の「プロキシパスワード」欄に入れてください。
この保存は、その VPN 接続に記録してある秘密情報を、プロキシのパスワードだけに置き換えます。

```bash
nmcli connection modify "$NAME" +vpn.data "http-proxy-password-flags=0"
read -r -s -p "学内パスワード: " SCHOOL_PASS
echo
nmcli connection modify "$NAME" vpn.secrets "http-proxy-password=${SCHOOL_PASS}"
unset SCHOOL_PASS
```

`http-proxy-password-flags=0` は、パスワードを NetworkManager の接続情報として保存する指定です。
共用 PC ではこの2段階を実行せず、次の接続コマンドのときに入力します。

接続と切断は次です。

```bash
nmcli connection up "$NAME"
nmcli connection down "$NAME"
```

パスワードを保存していないときは、接続を次にします。聞かれたら学内アカウントを入れます。

```bash
nmcli --ask connection up "$NAME"
```

`nmcli` が権限のエラーで失敗したときは、同じコマンドの先頭に `sudo` を付けて実行します。
そのときに聞かれるパスワードは、学内パスワードではなく、その Linux にログインするときのパスワードです。

同じ名前の接続が既にあり、インポートできないときは、名前を確認します。

```bash
nmcli -t -f NAME,TYPE connection show
```

古い接続が不要なら、次で NetworkManager 上の接続だけを削除します。ダウンロードした `.ovpn` は消えません。

```bash
nmcli connection delete "$NAME"
```

削除したあと、インポートからやり直します。

### 5.3 コマンドラインの OpenVPN は使わない

Ubuntu 24.04 の OpenVPN 2.7 で、このプロファイルを `sudo openvpn --config` や systemd の
`openvpn-client@` から HTTP プロキシ経由でつなぐと、トンネルデバイスが `dev [NULL]` のまま経路の追加に失敗します。
これは、この学校 VPN の接続手順で確認されている事象です。CLI と systemd での常駐は使わず、NetworkManager から接続します。

以前配布されていた共通の `client.ovpn` も使いません。あの秘密鍵は共有されており、サーバー側で失効します。
ポータルから自分のファイルを受け取ってください。

### 5.4 他のディストリビューション

デスクトップが NetworkManager なら、Ubuntu と同じようにファイルからインポートできます。
`nmcli connection import type openvpn` も使えます。
パッケージ名だけが違います。次の名前は、各ディストリビューションのパッケージ一覧で確認したものです。

Fedora:

```bash
sudo dnf install NetworkManager-openvpn NetworkManager-openvpn-gnome
```

Arch Linux（GUI 込みのパッケージです）:

```bash
sudo pacman -S networkmanager-openvpn
```

Debian は Ubuntu と同じパッケージ名です。上の `apt` のコマンドを使います。

ここ以外のディストリビューションは、NetworkManager の OpenVPN プラグインを入れてから、Ubuntu の `nmcli`
の手順に進んでください。
プラグインのパッケージ名が分からないまま、`sudo openvpn --config` には進まないでください。

## 6. 接続確認

接続した状態で、出口のアドレスが `133.18.140.34` になることを確認します。

ブラウザで <https://ifconfig.me> を開き、表示が `133.18.140.34` なら VPN 経由です。
ブラウザのプロキシ拡張や、Windows のシステムプロキシが有効だと、別のアドレスが出ることがあります。
そのときは、下のコマンドの結果を優先します。

Linux または WSL:

```bash
curl --noproxy '*' ifconfig.me
echo
```

環境変数 `http_proxy` や `https_proxy` が残っていると、`--noproxy` の無い `curl`
はプロキシ経由の結果を出します。
両方実行して違うとき、VPN の経路を見ているのは `--noproxy` の方です。

```bash
curl ifconfig.me
echo
```

Linux では、トンネルができているかも見ます。`tun0` が無いときは `ip -br addr` を実行し、名前が `tun` で始まる行を探します。

```bash
ip -br addr show tun0
```

Windows の PowerShell では、`curl` が別コマンドの別名になることがあるので `curl.exe` と書きます。

```powershell
curl.exe --noproxy "*" ifconfig.me
```

全 IPv4 を VPN へ出す設定（プロファイルの `redirect-gateway def1`）なので、次の経路も入ります。
行が出ないときは、VPN の経路がまだ入っていません。

```powershell
Get-NetRoute -AddressFamily IPv4 | Where-Object {
  $_.DestinationPrefix -in @('0.0.0.0/1', '128.0.0.0/1')
}
```

## 7. よくあるトラブル

| 症状 | 確認すること |
| --- | --- |
| 発行ページのエラー文 | [発行ページに出るエラー](#発行ページに出るエラー) の表と照らす |
| すぐ失敗する、プロキシに届かない | 他社 VPN をオフにしたか。学内ネットワークにいるか |
| 接続時に `407` や Proxy Authentication Required | [407 のとき](#407-のとき)。学内アカウントを入れ直して保存する。PIN ではない |
| 接続の途中で HTTP `403` | 学内プロキシが拒否しています。ポータルの「失効済み」とは別です。ネットワーク管理者に確認します |
| タイムアウトする | 他社 VPN がオフか。学校のネットワークにいるか。ポータルのファイルを取り直したか |
| Windows の一覧にプロファイルが無い | 拡張子が `.ovpn` か。インポートをやり直す |
| Linux で `dev [NULL]` | `sudo openvpn --config` をやめ、NetworkManager で接続する |
| 以前の共通 `client.ovpn` が繋がらない | 想定どおりです。ポータルから自分のファイルを取り直す |
| 学外から繋がらない | [学外から使う](#学外から使う) |

認証のパスワードや、`<key>` の中身を、チャットや Issue に貼らないでください。

### 407 のとき

407 は、学内プロキシがユーザー名とパスワードを受け付けなかった、という意味です。

1. 入れているのが学内アカウントであることを確認する。PIN と配布用パスコードは使いません。
2. 保存済みのパスワードを消し、入れ直して、もう一度保存する。
   - Linux の設定画面なら、「プロキシ」タブの「プロキシパスワード」を入れ直して「適用」します。
   - コマンドなら、[コマンドで入れる](#コマンドで入れる) の `read` からの3行をもう一度実行します。
3. OpenVPN GUI で、入力画面が出ないまま 407 になるときは、手元のコピーだけで次の1行を置き換えます。

置き換え前（配布されたままの行）:

```ovpn
http-proxy wproxy.net.sendai-nct.ac.jp 8080 stdin basic
```

置き換え後:

```ovpn
http-proxy wproxy.net.sendai-nct.ac.jp 8080 auto
```

OpenVPN のマニュアルでは、`stdin` はコンソールに認証を聞く指定です。
`auto` は、必要な認証方式を判別し、標準入力または管理インターフェースにユーザー名とパスワードを聞きます。
OpenVPN GUI は管理インターフェース経由で入力を受け取るため、`stdin basic` のままだと画面が出ず 407 になることがあります。
`auto` はパスワードをファイルに書きません。

この置き換えは、自分の PC 上のコピーだけにします。Git や SNS には上げません。
OpenVPN Connect で同じ 407 になるときも、手元のコピーで同じ置き換えを試せます。Connect でこの置き換えが必要かは、
この手順を書いた時点では未確認です。
`auto` のあと、パスワードを保存する項目がプロキシ認証でも出るかも、未確認です。項目があれば、自分の PC ではオンにしてかまいません。

配布ファイルにある次の行は消さないでください。

```ovpn
pull-filter ignore "block-outside-dns"
```

### 学外から使う

配布されるファイルには、学内プロキシへつなぐ次の行があります。

```ovpn
http-proxy wproxy.net.sendai-nct.ac.jp 8080 stdin basic
```

学外では、このプロキシに届かず接続できない可能性があります。
学外から、この行を残したまま接続できるか、また下の手順で行をコメントアウトしたとき直接接続できるかは、この手順書を書いた時点では確認していません。

学外用に試すときは、学内用のファイルは残し、コピーの方だけを編集します。
コピーにも秘密鍵が入っているので、Git や SNS には上げません。

Linux では、次を実行すると `ユーザーID_schoolvpn.offcampus.ovpn` ができます。`ID=` は自分のユーザーIDに変えます。

```bash
ID="alice01"
SRC="$HOME/Downloads/${ID}_schoolvpn.ovpn"
DST="$HOME/Downloads/${ID}_schoolvpn.offcampus.ovpn"
cp -- "$SRC" "$DST"
chmod 600 "$DST"
sed -i 's/^http-proxy wproxy\.net\.sendai-nct\.ac\.jp 8080 stdin basic$/# http-proxy wproxy.net.sendai-nct.ac.jp 8080 stdin basic/' "$DST"
```

このコマンドは、その1行が完全一致したときだけ、先頭に `#` を付けます。`#` はその行を無効にする OpenVPN のコメントです。
できたファイルを、学内用とは別の接続としてインポートします。接続名は `${ID}_schoolvpn.offcampus` になります。

```bash
nmcli connection import type openvpn file "$DST"
```

Windows では、ダウンロードフォルダの `.ovpn` をコピーし、コピーをメモ帳で開きます。
Word では開かないでください。上と同じ1行の先頭に `#` と空白を付けて保存し、そのコピーをインポートします。
メモ帳の「UTF-8」で保存します。学内用の元ファイルは、プロキシの行を残したまま保管します。

すでにインポート済みの接続は、ファイルを後から編集しても自動では変わりません。
編集したファイルを、別の名前のまま新しくインポートします。

### PIN を忘れた、端末をなくした

PIN を忘れただけで、手元の `.ovpn` がまだあるときは、今の PC からの接続は続きます。再ダウンロードだけができません。
ファイルを失うと取り直せないので、管理者に連絡し、そのユーザーIDを失効してもらったうえで、別のユーザーIDで発行し直します。

端末をなくした、またはファイルが他人の手に渡ったかもしれないときは、PIN を覚えていても管理者に失効を依頼します。
失効した ID では「このユーザーIDは失効済みです。別のIDで発行するか、管理者に連絡してください。」となり、同じ ID では再発行できません。