# 別の PC に SSH で接続する (Tailscale + OpenSSH)

手元の PC から、離れた場所にある別の PC を操作するための手順 — 2026年12月版

> このドキュメントはオプションです。解析用の PC を別に用意して計算を任せたい、研究室の PC を外出先から使いたい、という場合に行います。環境構築マニュアルを終えた PC が手元にあることを前提とします。

## 目次

0. [全体像: 接続に必要な 3 つの要素](#0-全体像-接続に必要な-3-つの要素)
1. [事前準備と前提](#1-事前準備と前提)
2. [手元の PC: 鍵を作り Tailscale に参加する](#2-手元の-pc-鍵を作り-tailscale-に参加する)
3. [接続先の PC (A): Windows に入れるようにする](#3-接続先の-pc-a-windows-に入れるようにする)
4. [接続先の PC (B): WSL に入れるようにする](#4-接続先の-pc-b-wsl-に入れるようにする)
5. [手元の PC: 接続先を登録してつなぐ](#5-手元の-pc-接続先を登録してつなぐ)
6. [運用上の注意](#6-運用上の注意)
7. [付録: トラブルシューティング](#7-付録-トラブルシューティング)

---

## 0. 全体像: 接続に必要な 3 つの要素

別の PC に入るには、次の 3 つがそろえば足ります。

| 要素 | 役割 | 使うもの |
|------|------|----------|
| **経路** | 2 台の PC が、どのネットワークにいても互いに届くようにする | Tailscale |
| **受け口** | 接続先の PC で、外からの操作を受け付ける | OpenSSH サーバー (sshd) |
| **認証** | 接続してきた相手が本人であることを確かめる | SSH の鍵 (公開鍵と秘密鍵) |

```mermaid
flowchart LR
    subgraph LOCAL["手元の PC"]
        CLIENT["ssh<br/>+ 秘密鍵"]
        TS1["Tailscale"]
    end
    subgraph REMOTE["接続先の PC"]
        TS2["Tailscale"]
        SSHD["sshd<br/>+ 登録済みの公開鍵"]
    end
    CLIENT --> TS1
    TS1 <-->|"暗号化された経路"| TS2
    TS2 --> SSHD
```

要点:

- **Tailscale は 2 台の両方に入れる。** 同じ Tailscale のネットワーク (tailnet) に参加した機器どうしは、自宅・大学・出先のどこにいても `100.x.x.x` のアドレスで直接届く。
- **鍵は手元の PC で 1 組作る。** 秘密鍵は手元の PC に置いたままにし、公開鍵だけを接続先に登録する。接続先を増やすときも同じ公開鍵を登録する。
- **受け口は、接続先のどこに入りたいかで決まる。** 下の表で (A) か (B) を選ぶ。

### 接続先のどこに入るか

| 接続先で動かしたいもの | 入る先 | 行うセクション |
|------------------------|--------|----------------|
| Windows のソフト、Windows 側のファイル操作 | (A) Windows | セクション 3 |
| Linux のソフト (WSL 内の計算やツール) | (B) WSL | セクション 4 |

両方に入りたい場合は、セクション 3 と 4 の両方を行います。Tailscale 上では Windows と WSL が別々の機器として並びます。

---

## 1. 事前準備と前提

### 必要な環境

- **手元の PC**: WSL2 と Ubuntu が入っている
- **接続先の PC**: Windows 10 または 11。管理者権限のあるユーザーアカウントで操作できる。(B) を行う場合は WSL2 と Ubuntu が入っている
- **Tailscale のアカウント**: 2 台を同じ tailnet に参加させる。研究室の tailnet を使う場合は、管理者に参加を依頼する
- 接続先の PC を直接操作できる状態 (最初の設定は接続先の画面で行う)

### 表記について

- **手元の PC** … 自分が普段操作する側。接続を始める側
- **接続先の PC** … 入られる側。解析用の PC など
- `<...>` で囲んだ箇所は、各自の環境の値に置き換える

コマンドを実行する場所は、コードブロックの直前のラベルで示します。

---

## 2. 手元の PC: 鍵を作り Tailscale に参加する

### 2-1. SSH の鍵を作る

**Ubuntu (WSL / Linux 側)**

```bash
ssh-keygen -t ed25519
```

保存先とパスフレーズを聞かれます。保存先はそのまま Enter で既定の場所 (`~/.ssh/id_ed25519`) にします。

すでに `~/.ssh/id_ed25519` がある場合は、この手順を飛ばしてその鍵を使います。

### 2-2. 公開鍵を表示する

**Ubuntu (WSL / Linux 側)**

```bash
cat ~/.ssh/id_ed25519.pub
```

**画面表示例**

```
ssh-ed25519 AAAAC3Nza...(長い文字列)... <コメント>
```

この 1 行が公開鍵です。セクション 3 と 4 で接続先に登録するので、控えておきます。末尾に `.pub` が付かない `id_ed25519` は秘密鍵で、手元の PC の外には出しません。

### 2-3. Tailscale に参加する

**Ubuntu (WSL / Linux 側)**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

表示される URL をブラウザで開き、Tailscale のアカウントでログインすると参加できます。

---

## 3. 接続先の PC (A): Windows に入れるようにする

接続先の PC の画面で行います。

### 3-1. OpenSSH サーバーを入れて公開鍵を登録する

PowerShell を管理者として起動し、次を実行します。`<公開鍵の 1 行>` は 2-2 で控えた内容に置き換えます。

**PowerShell (Windows 側、管理者)**

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd

$k = 'C:\ProgramData\ssh\administrators_authorized_keys'
Add-Content -Path $k -Encoding ascii -Value '<公開鍵の 1 行>'
icacls $k /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F'
```

管理者権限のあるアカウントの公開鍵は、この `administrators_authorized_keys` に登録します。`icacls` の行は、このファイルを管理者とシステムだけが扱えるようにする設定で、sshd がこのファイルを受け付ける条件です。

### 3-2. 受け口を Tailscale からの通信に限る

**PowerShell (Windows 側、管理者)**

```powershell
$r = 'OpenSSH-Server-In-TCP'
if (Get-NetFirewallRule -Name $r -ErrorAction SilentlyContinue) {
    Set-NetFirewallRule -Name $r -Profile Any -RemoteAddress 100.64.0.0/10
} else {
    New-NetFirewallRule -Name $r -DisplayName 'OpenSSH Server (sshd)' -Direction Inbound `
        -Protocol TCP -LocalPort 22 -Profile Any -RemoteAddress 100.64.0.0/10 -Action Allow
}
```

`100.64.0.0/10` は Tailscale が機器に割り当てるアドレスの範囲です。同じ tailnet の機器からの接続だけが sshd に届くようになります。

### 3-3. Tailscale を入れて参加する

**PowerShell (Windows 側、管理者)**

```powershell
winget install --id Tailscale.Tailscale -e
```

https://tailscale.com/download/windows のインストーラーを実行しても同じものが入ります。

インストール後、タスクトレイの Tailscale のアイコンからログインします。手元の PC と同じ tailnet に参加してください。

### 3-4. サインインしていない間も接続を保つ

PowerShell を開き直してから実行します (インストール直後の窓では `tailscale` コマンドが見つかりません)。

**PowerShell (Windows 側、管理者)**

```powershell
tailscale set --unattended=true
```

Windows の Tailscale は、既定ではサインインしている間だけ tailnet につながります。この設定で、再起動の直後やサインアウト中も接続先に届くようになります。

### 3-5. ユーザー名とアドレスを控える

**PowerShell (Windows 側)**

```powershell
whoami
tailscale ip -4
```

**画面表示例**

```
<PC 名>\<ユーザー名>
100.x.x.x
```

`\` の後ろがユーザー名です。ユーザー名とアドレスをセクション 5 で使います。

---

## 4. 接続先の PC (B): WSL に入れるようにする

接続先の PC の Ubuntu のターミナルで行います。Tailscale は WSL の中に入れます。

### 4-1. systemd が有効か確かめる

**Ubuntu (WSL / Linux 側)**

```bash
cat /etc/wsl.conf
```

**画面表示例**

```
[boot]
systemd=true
```

`systemd=true` があれば 4-2 へ進みます。ない場合は、次で追記してから WSL を起動し直します。

**Ubuntu (WSL / Linux 側)**

```bash
printf '[boot]\nsystemd=true\n' | sudo tee -a /etc/wsl.conf
```

**PowerShell (Windows 側)**

```powershell
wsl --shutdown
```

そのあと Ubuntu のターミナルを開き直します。

### 4-2. OpenSSH サーバーを入れて公開鍵を登録する

`<公開鍵の 1 行>` は 2-2 で控えた内容に置き換えます。

**Ubuntu (WSL / Linux 側)**

```bash
sudo apt update && sudo apt install -y openssh-server curl
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo '<公開鍵の 1 行>' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 4-3. 鍵による認証だけを受け付ける

**Ubuntu (WSL / Linux 側)**

```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no\n' \
  | sudo tee /etc/ssh/sshd_config.d/10-keyonly.conf
sudo systemctl restart ssh
```

### 4-4. Tailscale を入れて参加する

`<機器の名前>` は、tailnet の中でこの WSL を見分けるための名前です。

**Ubuntu (WSL / Linux 側)**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --hostname=<機器の名前>
```

表示される URL をブラウザで開き、手元の PC と同じ tailnet にログインします。URL はどの端末のブラウザで開いても構いません。

### 4-5. ユーザー名とアドレスを控える

**Ubuntu (WSL / Linux 側)**

```bash
whoami
tailscale ip -4
```

ユーザー名とアドレスをセクション 5 で使います。

---

## 5. 手元の PC: 接続先を登録してつなぐ

### 5-1. 接続先を登録する

`~/.ssh/config` に接続先を書いておくと、短い名前でつなげます。`<呼び名>` は自分で決める名前、`<アドレス>` と `<ユーザー名>` は 3-5 または 4-5 で控えた値です。

**Ubuntu (WSL / Linux 側)**

```bash
cat >> ~/.ssh/config <<'EOF'

Host <呼び名>
    HostName <アドレス>
    User <ユーザー名>
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h-%p
    ControlPersist 30m
    ServerAliveInterval 30
EOF
chmod 600 ~/.ssh/config
```

`Control` で始まる 3 行は、一度つないだ接続を 30 分間使い回す設定です。2 回目以降の `ssh` がすぐにつながります。`ServerAliveInterval` は、30 秒ごとに応答を確かめて接続が黙って切れるのを防ぎます。

接続先が複数ある場合は、`Host` のまとまりを接続先の数だけ書きます。

### 5-2. つなぐ

**Ubuntu (WSL / Linux 側)**

```bash
ssh <呼び名>
```

初回は接続先の指紋を確かめる質問が出るので、`yes` と入力します。接続先のプロンプトが出れば成功です。`exit` で抜けます。

(A) の Windows に入った場合、最初に動くのはコマンドプロンプトです。`powershell` と入力すると PowerShell に切り替わります。

### 5-3. 接続先でコマンドを 1 つだけ実行する

`ssh` の後ろにコマンドを書くと、接続先で実行して結果だけを受け取れます。

**Ubuntu (WSL / Linux 側)**

```bash
ssh <呼び名> 'hostname'
```

ファイルのやり取りには `scp` と `rsync` が同じ呼び名で使えます。

```bash
scp <手元のファイル> <呼び名>:<接続先のフォルダ>/
rsync -av <呼び名>:<接続先のフォルダ>/ <手元のフォルダ>/
```

---

## 6. 運用上の注意

- **接続先の PC はスリープさせない。** スリープすると接続が切れ、起こすまで入れません。Windows の「設定 → システム → 電源」で、電源接続時のスリープを「なし」にします。
- **(B) の WSL は、Ubuntu のターミナルを 1 つ開いたままにする。** ターミナルをすべて閉じると WSL が止まり、sshd と Tailscale も止まります。
- **常時つなぐ機器は、鍵の有効期限を切る。** Tailscale は既定で 180 日ごとに再ログインを求めます。tailnet の管理画面で、その機器の `Disable key expiry` を有効にすると期限がなくなります。
- **アドレスは、機器を tailnet に登録し直すと変わる。** つながらなくなったら `tailscale ip -4` で確かめ、`~/.ssh/config` の `HostName` を直します。
- **秘密鍵は手元の PC の外に出さない。** 手元の PC を増やすときは、その PC で新しく鍵を作り、公開鍵を接続先に追加で登録します。

---

## 7. 付録: トラブルシューティング

### Connection timed out と表示される

経路が通っていません。手元の PC で次を実行し、接続先が一覧にあるか、`offline` と表示されていないかを確かめます。

**Ubuntu (WSL / Linux 側)**

```bash
tailscale status
```

接続先が `offline` の場合は、接続先の PC が起動しているか、スリープしていないか、(B) では WSL が動いているかを確かめます。一覧に出ない場合は、2 台が同じ tailnet に参加しているかを確かめます。

### Connection refused と表示される

経路は通っていて、受け口が動いていません。接続先で sshd の状態を確かめます。

**PowerShell (Windows 側)** … (A) の場合

```powershell
Get-Service sshd
```

**Ubuntu (WSL / Linux 側)** … (B) の場合

```bash
systemctl status ssh
```

### Permission denied (publickey) と表示される

受け口までは届いていて、鍵が合っていません。次を順に確かめます。

1. `~/.ssh/config` の `User` が、接続先のユーザー名と一致している
2. 接続先に登録した公開鍵が、手元の `~/.ssh/id_ed25519.pub` の内容と一致している (途中で改行が入っていない)
3. (A) の場合、登録先が `C:\ProgramData\ssh\administrators_authorized_keys` で、3-1 の `icacls` を実行してある
4. (B) の場合、`~/.ssh` が `700`、`~/.ssh/authorized_keys` が `600` になっている

### どこで止まっているか分からない

`-v` を付けると、接続の各段階が表示されます。

**Ubuntu (WSL / Linux 側)**

```bash
ssh -v <呼び名>
```
