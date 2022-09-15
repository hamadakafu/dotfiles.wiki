## 環境変数
user毎のglobalな環境変数の設定は`~/.config/environment.d/`にて行う.

https://wiki.archlinux.org/title/Systemd/User#Environment_variables

`man systemd-environment-d-generator`

version 233 以降のsystemdは`~/.config/environment.d`を参照するらしい．https://wiki.gnome.org/Initiatives/Wayland/SessionStart


## IMEについて
fcitxはIMEのinterfaceで実際に日本語変換をするのはmozcやskkがおこなう．

以下を環境変数として設定するとIMEが使えるようになるがこれはなに?
```
export DefaultImModule=fcitx
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"
```