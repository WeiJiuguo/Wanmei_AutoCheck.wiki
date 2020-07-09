这里是本项目额外说明Wiki

------

### <a id="wecaht">微信通知</a>

```python
sckey = {{secrets.USERID}}
title = "打卡结果通知"
content = response.text
data = {
"text":title,
"desp":content
}
req = requests.post(sckey,data = data)
```