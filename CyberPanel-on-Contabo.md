[参考ページ](https://webshanks.com/how-to-install-cyberpanel-wordpress-on-contabo-vps/)

putyでサーバーに接続

[puttyダウントード](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

vpsをアップデート

```
sudo apt update && sudo apt upgrade -y
```

スクリプトを実行

```
sh <(curl https://cyberpanel.net/install.sh || wget -O - https://cyberpanel.net/install.sh)
```
```

1. Install CyberPanel.

2. Exit.


  Please enter the number[1-2]:
```
１を選択



