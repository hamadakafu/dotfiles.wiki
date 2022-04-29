# udev でやるかwindow managerの方でやるか

X11ならxkbで管理できる

`/etc/default/keyboard`
```
# KEYBOARD CONFIGURATION FILE

# Consult the keyboard(5) manual page.

XKBMODEL="pc105"
XKBLAYOUT="us"
XKBVARIANT=""
XKBOPTIONS="ctrl:nocaps"

BACKSPACE="guess"

```
# udev
https://wiki.archlinux.jp/index.php/%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E3%82%AD%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AB%E3%83%9E%E3%83%83%E3%83%97
udevは以下で更新できる

```
sudo udevadm hwdb --update # /etc/udev/hwdb.binを更新
sudo udevadm trigger # /etc/udev/hwdb.binをロード
```
