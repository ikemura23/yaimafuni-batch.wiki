### cronの設定をひらく
```
crontab -e
```

### cronに追加した内容
cronからnpmコマンドが動かせなかったため、nodeにきりかえている。
調べればできそうだが、npmでもnodeでもどっちでもいいかな...
```
*/10 * * * * /home/pi/.nodebrew/current/bin/node ~/dev/Yaimafuni-Backend/src/index.js
```

### cronコマンド
cron起動
```
sudo systemctl start cron
```

cronの停止
```
sudo systemctl stop cron
```

cronの再起動
```
sudo systemctl restart cron
```

cronの実行ログ
```
sudo journalctl -r -u cron
```

cronの動作チェック
```
chkconfig cron
```