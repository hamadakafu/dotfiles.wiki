# dockerのinstall

rootlessのdockerのinstallはscriptで行う．
updateする方法は再インストールするのが無難．

install scriptがすることは2つで~/.config/systemd/以下に新しくserviceファイルを設置することと必要なバイナリを~/bin/以下に設置すること．

設置したserviceファイルは確認したほうがいい，
Environmentに嫌なPATHの設定をしてたりする．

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
