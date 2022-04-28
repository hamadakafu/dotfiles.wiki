## IMEについて
fcitxはIMEのinterfaceで実際に日本語変換をするのはmozcやskkがおこなう．

以下を環境変数として設定するとIMEが使えるようになるがこれはなに?
```
export DefaultImModule=fcitx
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"
```