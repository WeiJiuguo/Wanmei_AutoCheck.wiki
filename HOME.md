这里是本项目额外说明Wiki

------

### <a id="wecaht">微信通知</a>

```
sckey = "https://sc.ftqq.com/SCU104905Tbdb77148eec7db880ac49177e214495c5f0607f3eb734.send"
title = "打卡结果通知"
content = response.text
data = {
"text":title,
"desp":content
}
req = requests.post(sckey,data = data)
```