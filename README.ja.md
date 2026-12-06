# VM Selector

[English](README.md)

トップバーから KVM（libvirt）の仮想マシンを選んで、接続する GNOME Shell 拡張です。

![トップバーから開いた VM の一覧](docs/menu.png)

- トップバーに `VM 実行中の数/全部の数`（例: `VM 1/3`）を出します（5 秒ごとに更新）。
- クリックすると、VM の一覧が出ます。
  - **実行中の VM を左クリック**: その VM の画面に、`virt-viewer` で接続します（ウィンドウで開きます。F11 で全画面）。すでにその VM の窓が開いていれば、新しく開かずに、その窓を前に出します。
  - **実行中でない VM を左クリック**: 下に操作のボタンを出します。クリックしただけでは起動しません。
  - **右クリック**: どの状態でも、操作のボタンを出します。
- 一覧の最後に、Virtual Machine Manager（`virt-manager`）を開く項目があります。

### 電源の操作

VM を右クリック（実行中でなければ左クリックでも）すると、その下に電源のボタンが出ます（もう一度クリックすると隠れます）。ボタンは、VM の状態によって変わります。

![実行中・保存済み・停止中の VM の操作ボタン](docs/power-actions.png)

| 状態 | ボタン |
|---|---|
| 実行中 | Pause（一時停止）、Save（保存）、Shut down（シャットダウン）、Force off（強制停止） |
| 一時停止中 | Resume and open（再開して画面を開く）、Resume (no screen)（再開だけ）、Save、Force off |
| 停止中 | Start and open（起動して画面を開く）、Start (no screen)（画面なしで起動） |
| 保存済み | Restore and open（復元して画面を開く）、Restore (no screen)（画面なしで復元） |

- **Pause** は、VM を止めます（`virsh suspend`）。メモリに残ったままで、**Resume** のボタンで続きから動きます。
- **Save** は、メモリの内容をディスクに書き出して VM を止め、ホストのメモリを解放します（`virsh managedsave`）。次に起動すると（**Restore** のボタン）、続きから動きます。書き出している間は `[saving]` と出て、操作できません。
- **Shut down** は、ゲスト OS に電源を切るよう頼みます（`virsh shutdown`）。
- **Force off** は、すぐに電源を切ります（`virsh destroy`）。ゲストの保存していないデータは失われます。
- **Start and open** は、起動して画面も開きます。**Start (no screen)** は、窓を開かずに VM を起動します。

## なぜ作ったか

Wayland の GNOME では、`virt-manager` の画面に入っていても、Super キーや Alt+Tab がホスト側に取られることがあります。独立した SPICE クライアントの `virt-viewer` を全画面（F11）で使うと、キーを VM に渡しやすくなります。この拡張は、その `virt-viewer` を、トップバーから 1 クリックで開くためのものです。

## 動作条件

- GNOME Shell 50 または 51（`metadata.json` の `shell-version`。ほかのバージョンでは試していません）
- libvirt（`qemu:///system` に接続します）と、`virsh`
- `virt-viewer` と `virt-manager`
- 使うユーザーが `qemu:///system` を操作できること（ふつうは `libvirt` グループに入っていること）

先に、パッケージを入れます。

| ディストリ | コマンド | 確認 |
|---|---|---|
| Fedora | `sudo dnf install libvirt-client virt-viewer virt-manager` | 確認済み（`virsh` は最初から入っていました） |
| Ubuntu / Debian | `sudo apt install libvirt-clients libvirt-daemon-system virt-viewer virt-manager` | パッケージ名は未確認 |
| Arch | `sudo pacman -S libvirt virt-viewer virt-manager` | パッケージ名は未確認 |
| NixOS | `virtualisation.libvirtd.enable = true;` と `pkgs.virt-viewer`・`pkgs.virt-manager` | 確認済み |

## インストール（手動）

先に、`libvirt` グループに入って、ログインし直します（入っていないと、トップバーに `VM !` が出ます）。

```bash
sudo usermod -aG libvirt $USER
```

そのあとで、次を実行します。

```bash
git clone https://github.com/yoohey/gnome-shell-vm-selector.git
mkdir -p ~/.local/share/gnome-shell/extensions/vm-selector@yoohey
cp gnome-shell-vm-selector/{metadata.json,extension.js,stylesheet.css} \
   ~/.local/share/gnome-shell/extensions/vm-selector@yoohey/
```

ログアウトして、ログインし直してから（GNOME Shell が新しい拡張を見つけるため）、有効にします。

```bash
gnome-extensions enable vm-selector@yoohey
```

## `libvirt` グループに入っていないとき

グループに入っていないと、`virsh` を呼ぶたびに polkit がパスワードを求めます。そのため、拡張は背景での問い合わせをしません。トップバーに `VM !` が出て、メニューに対処が出ます。

![libvirt グループに入っていないときのメニュー](docs/no-access.png)

- `sudo usermod -aG libvirt $USER` を実行して、ログインし直す。または
- **Try anyway** を押して、1 回だけ問い合わせる。うまくいけば（VM が 0 台でも）、通常の更新が始まります。

## うまくいかないとき

| 症状 | 確かめること |
|---|---|
| トップバーに出ない | ファイルをコピーしたあと、ログインし直しましたか。`gnome-extensions info vm-selector@yoohey` が `State: ACTIVE`（または `ENABLED`）になっているか。 |
| `VM !` | `libvirt` グループに入っていません（上の節）。`id -Gn` で、今のセッションのグループが分かります。 |
| VM があるのに `VM 0/0` | 拡張は `qemu:///system` に接続します。`qemu:///session` で作った VM（GNOME Boxes など）は出ません。`virsh -c qemu:///system list --all` で確かめます。 |
| VM をクリックしても何も起きない | `virt-viewer` が入っているか（`virt-viewer --version`）。 |
| VM の画面を開くたびに、ショートカットの許可を聞かれる | 下の節を見てください。 |
| それ以外 | Shell のログを見ます: `journalctl --user -b \| grep -i vm-selector`、または `journalctl -f -o cat /usr/bin/gnome-shell` を流して、再現させます。 |

### 毎回「Allow inhibiting shortcuts」が出るとき

`virt-viewer` は、Super キーなどを VM に渡すために、GNOME に許可を求めます。GNOME は答えをアプリごとに覚えますが、対応する `.desktop` ファイルがないアプリの答えは覚えません。`virt-viewer.desktop` がない場合は、次のように作ります（NixOS で確認しました。ほかのディストリでは確認していません）。

```bash
mkdir -p ~/.local/share/applications
printf '%s\n' '[Desktop Entry]' 'Type=Application' 'Name=Virt Viewer' 'Exec=virt-viewer' \
  'Icon=virt-viewer' 'StartupWMClass=virt-viewer' 'NoDisplay=true' \
  > ~/.local/share/applications/virt-viewer.desktop
```

ログアウトして、ログインし直します。次に出たダイアログで **Allow** を押すと、それ以降は出ません。許可したあとも、**Super+Esc** で、ショートカットをホストに戻せます。

## しくみ

コマンドは、シェルを通さず、引数の配列として非同期に実行します。場所は PATH から探します。

| 何を | コマンド |
|---|---|
| VM の一覧 | `virsh -c qemu:///system list --all --name` |
| VM の状態 | `virsh -c qemu:///system domstate 名前` |
| 保存済みの VM | `virsh -c qemu:///system list --all --with-managed-save --name` |
| 電源の操作 | `virsh -c qemu:///system start / suspend / managedsave / resume / shutdown / destroy 名前` |
| 接続 | `virt-viewer -c qemu:///system 名前`（起動中の VM には `-w` を足します） |
| マネージャーを開く | `virt-manager` |

問い合わせを始める前に、`libvirt`（または `libvirtd`）グループに入っているかを確かめます（`id -Gn`）。

## 既知の制限

- NixOS（GNOME Shell 50.5 と 51.1）と Fedora Workstation（GNOME Shell 50.0）で確認しました。コマンドは PATH から探すので、Ubuntu などでも動くはずですが、確認していません。
- 接続先は `qemu:///system` で固定です。
- 画面の文字は英語だけです。

## ライセンス

MIT（`LICENSE`）。
