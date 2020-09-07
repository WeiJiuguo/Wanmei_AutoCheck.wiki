### 目录
- [开始](#开始)
- [微信通知](#微信通知)  
- [抓包](#抓包)
-----
### <a id="start">开始</a>
1. [Fork](https://github.com/YooKing/HAUT_autoCheck/fork)此项目  
2. 进入你的 fork 的仓库，`Settings → Secrets`,  
![](https://s1.ax1x.com/2020/09/07/wKdZvT.png)  
按下面表格添加12个 Secret（利用secret解决隐私问题）：  

<div align=center>

| Secrets| 内容 |
| :----:| :----: |
|DEPTID|手机抓包所得|
|TEXT|学院-专业-班级`探月工程学院-种土豆专业-种豆2020`
|EMERGENCY|紧急联系人手机号|x
|PHONENUM|个人手机号|
|USERNAME|个人姓名|
|STUNUM|学号|
|USERID|手机抓包所得|
|DORMNUM|宿舍门牌号|
|HOMETOWN|籍贯|
|PERSONNUM|身份证号|
|HOME|详细住址 `xx路xx号xx小区`|
|LOCAL|如`河南省-郑州市-中牟县`尽量有连字符
</div>  

3. 进一步打开`main.py`找到`sex = "男"`更改性别

4. 创建ACtions  
自行百度

5. 修改时间  
打开本项目 `workflows/clock.yml` 文件，找到   
```
    schedule:
    - cron: 0 23 * * * 
```  
此时间为国际时间，+8 可推算出北京时间07点，表示每天早上7点运行一次，建议只修改`23`其余不动，要留有空格。  
可以前往[https://crontab.guru/](https://crontab.guru/),帮助你生成任务语法。  

6. 检查结果  
下图中`run`为服务器反馈结果
![](https://s1.ax1x.com/2020/08/31/dOFGa4.png)  

-----

### <a id="wecaht">微信通知</a>
1. 前往[Server酱](http://sc.ftqq.com/)登陆账号并绑定微信，获取推送链接如`https://sc.ftqq.com/你的SCKEY.send`
2. 添加secret变量`URL`,内容为上一步获取的链接
3. 将下面代码添加到`main.py`
```python
sckey = input()
title = msg
result = json.dumps(response.json(), sort_keys=True, indent=4, separators=(',', ': '),ensure_ascii=False)
content = f"""
    ```  
{result}
    ```  
## 😀[收藏](https://github.com/YooKing/HAUT_autoCheck)此项目
"""
data = {
"text":title,
"desp":content
}
req = requests.post(sckey,data = data)
```

4. 在`clock.yml`中最后Run部分添加`${{secrets.URL}}`  
5. 推送预览：   
![](https://s1.ax1x.com/2020/08/31/dOujyj.jpg)  
6. 如不需要微信推送，将`main.py`中最后微信通知代码全删，`clock.yml`中最后Run部分删除`${{secrets.URL}}`。  
👍感谢Server酱

-----

### <a id="zhuabao">抓包</a>  
待添加

------



