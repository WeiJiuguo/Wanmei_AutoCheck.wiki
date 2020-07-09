### 目录

- [微信通知](#抓包)  
- [抓包](#抓包)
-----
### <a id="wecaht">微信通知</a>
1. 前往[Server酱](http://sc.ftqq.com/)登陆账号并绑定微信，获取推送链接如`https://sc.ftqq.com/你的SCKEY.send`
2. 添加secret变量`URL`,内容为上一步获取的链接
3. 将下面代码添加到`main.py`
```python
sckey = input()
title = "打卡结果通知"
content = response.text
data = {
"text":title,
"desp":content
}
req = requests.post(sckey,data = data)
```
4.在`clock.yml`中最后Run部分添加`${{secrets.URL}}`  
👍感谢Server酱

### <a id="zhuabao">抓包</a>  
待添加