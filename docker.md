# dockerのinstall

rootlessのdockerのinstallはscriptで行う．

やっていることは~/.config/systemd/以下に新しくserviceファイルを設置することと

設置したserviceファイルは確認したほうがいい．
Environmentに嫌なPATHの設定をしてたりする．

必要なbinaryを$HOME/bin以下にinstallすること

$HOME/.config/docker/daemon.jsonでdeamonに関する設定を行う
build kit使いたかったらそこにかく
