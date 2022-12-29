# AppImage
AppImageで配布しているツールがいくつかあるので使っている．

`~/Applications/`にAppImageファイルを設置するらしい．

appimagetoolupdateでAppImageファイルをアップデートできるらしいが，対応していないAppImageもある...

使用感は悪い

# docker(rootless)
## install

rootlessのdockerのinstallはscriptで行う．
updateする方法は再インストールするのが無難っぽい．

install scriptがすることは2つで~/.config/systemd/以下に新しくserviceファイルを設置することと必要なバイナリを~/bin/以下に設置すること．

設置したserviceファイルは確認したほうがいい，
Environmentに嫌なPATHの設定をしてたりする．

## config
$HOME/.config/docker/daemon.jsonでdeamonに関する設定を行う．
例えばfeaturesのbuildkitを使いたかったらdaemon.jsonに指定する．
たまに内部のDNSがおかしかったりするのでdnsを追加しても良い．
```
{
  "features": {
    "buildkit": true
  },
  "dns": [
    "8.8.8.8",
    "8.8.4.4"
  ]
}
```


# key remap
## xremap
いい感じ
いろいろ試した結果，hostでxremapを走らせてほかは何もしないのがvmとも相性いいことがわかった．

## udev

`/etc/udev/hwdb.d/50-my-mod.hwdb`に頑張って書く

https://wiki.archlinux.jp/index.php/%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E3%82%AD%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AB%E3%83%9E%E3%83%83%E3%83%97

udevは以下で更新できる

```
sudo udevadm hwdb --update # /etc/udev/hwdb.binを更新
sudo udevadm trigger # /etc/udev/hwdb.binをロード
```

## X11
微妙
`/etc/x11/xorg.conf.d/hgeof.conf`
```
Section "InputClass"
  Identifier "SynPS/2 Synaptics TouchPad"
  Option "AccelSpeed" "0.7"
EndSection


Section "InputClass"
  Identifier "keyboard"
  MatchIsKeyboard "on"
  Option "XkbLayout" "us"
  Option "XkbModel" "pc105"
  Option "XkbVariant" ""
  Option "XkbOptions" "ctrl:nocaps"
EndSection
```

## Sway(Wayland)
Waylandはcompositorに任せるのでSwayをcompositorとして使うなら~/.config/sway/configに記述する．

```
input type:keyboard {
  xkb_options "ctrl:nocaps"
  repeat_delay 200
  repeat_rate 50
}
```

# IME
fcitxはIMEのinterfaceで実際に日本語変換をするのはmozcやskkがおこなう．

## fcitx
```
sudo apt update
sudo apt install fcitx5 fcitx-mozc
```
input methodにmozcがあるので追加．

デフォルトはctrl+spaceでIMEを切り替える

以下を環境変数として設定するとIMEが使えるようになるがこれはなに?
```
# DefaultImModuleは多分いらない
# export DefaultImModule=fcitx
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"
```

ubuntu 20.04の場合はrepositoryの追加が必要．
```
sudo add-apt-repository ppa:ikuya-fruitsbasket/fcitx5
```

# font
archの場合日本語フォントが入っていないので文字化けするが，
adobe-source-hoge-hoge-jpを入れとくと何故かいける

# 環境変数
user毎のglobalな環境変数の設定は`~/.config/environment.d/`にて行う.

https://wiki.archlinux.org/title/Systemd/User#Environment_variables

`man systemd-environment-d-generator`

version 233 以降のsystemdは`~/.config/environment.d`を参照してくれる．https://wiki.gnome.org/Initiatives/Wayland/SessionStart

# Network
NetworkManagerが多分いい

## Netplan
example一覧: https://netplan.io/examples/

Netplanがrendererを呼び出すだけでなーんにも考えない．
いい感じに使えるようなinterfaceを提供するだけ．

rendererはsystemd-networkdを使う．
yamlで設定するが他のわけわからんformatよりかは多分マシ．

`etc/netplan/01-systemd-networkd-all.yaml`を適当に変えて使う．
もちろん`/etc/netplan/`以下に設置する．

```
netplan try
or
netplan generate && netplan apply
```

wpasuppliant パッケージはsystemd-networkdを使う場合は必要．


## NetworkManager
全部やってくれるが他との干渉があることに注意すれば一番便利．
vpnの設定もポチポチすればできる．