## IMEについて
fcitxはIMEのinterfaceで実際に日本語変換をするのはmozcやskkがおこなう．

これはなに?
```
export DefaultImModule=fcitx
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"
```