## Download
`git clone https://github.com/Tfcis/NTOJ`

## 安裝參數設定
請新增`scripts/.env`  
範例在`scripts/.env.example`  
```bash
INSTALL_DIR=/srv # 安裝位置
DB_NAME=ntoj
DB_USERNAME=ntoj
DB_PASSWORD=DB_PASSWORD
UNLOCK_PASSWORD=UNLOCK_PASSWORD
# 管理員帳號
ADMIN_NAME=admin 
ADMIN_MAIL=admin@admin
ADMIN_PASSWORD=admin1234
```

## 安裝
```bash
cd scripts
# 設定參數
sudo ./install.sh
```

## 啟動NTOJ
```
cd your_install_dir/ntoj
sudo ./runserver.sh # 可以用tmux之類的
```

PORT預設為8080，可以自行修改ntoj.conf(`/etc/nginx/conf.d/ntoj.conf`)或設定Web Proxy