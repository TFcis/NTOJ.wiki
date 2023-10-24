TOJ目前使用的Judge是[HypeX](https://github.com/tobiichi3227/judge)`  
安裝操作請參考該Repository  

如果Judge跑在Docker，Special Judge會無法使用，建議直接安裝  

設置完後，請在`config.py`中的加入Judge Server
```py
JUDGE_SERVER_LIST = [
    {
        'name': 'judge-1',
        'url': 'ws://your-judge-ip/judge'
    }
]
```