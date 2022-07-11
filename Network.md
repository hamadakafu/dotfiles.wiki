# Netplan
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


# NetworkManager
全部やってくれるが他との干渉があることに注意すれば一番便利．
vpnの設定もポチポチすればできる．