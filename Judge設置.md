TOJ目前使用的Judge是[NTOJ-Judge](https://github.com/tobiichi3227/NTOJ-Judge)  
# 安裝  
```bash
git clone https://github.com/tobiichi3227/NTOJ-Judge
sudo pip install tornado cffi
cd NTOJ-Judge/src
sudo ./runserver.sh  # sudo bash runserver.sh
```

設置完後，請在`config.py`中的加入Judge Server
```py
JUDGE_SERVER_LIST = [
    {
        'name': 'judge-1',
        'url': 'ws://your-judge-ip:2502/judge'
    }
]
```