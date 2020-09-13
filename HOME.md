### 目录
- [开始](#开始)
- [抓包](#抓包)
- [微信通知](#微信通知)
-----
### <a id="start">开始</a>
1. [Star](https://github.com/YooKing/HAUT_autoCheck/stargazers)并[Fork](https://github.com/YooKing/HAUT_autoCheck/fork)此项目  
2. 进入你的 fork 的仓库，`Settings → Secrets`,  
![](https://s1.ax1x.com/2020/09/07/wKdZvT.png)  
按下面表格添加6个 Secret（利用secret解决隐私问题）：  

<div align=center>

| Secrets| 内容 |
| :----:| :----: |
|DEPTID|手机抓包所得|
|TEXT|学院-专业-班级`探月工程学院-种土豆专业-种豆2020`
|USERNAME|个人姓名|
|STUNUM|学号|
|USERID|手机抓包所得|
|URL|`https://sc.ftqq.com/你的SCKEY.send`(server酱)|

</div>  

3. 开启ACtions  
点`Actions`，再点I understand...  
随意在README.md加减字符，提交修改首次运行。  

4. 修改时间  
打开本项目 `workflows/clock.yml` 文件，找到   
```
    schedule:
    - cron: 30 5,13,23 * * *
```  
此时间为国际时间，+8 可推算出:07:30,13:30,21:30  
可以前往[https://crontab.guru/](https://crontab.guru/),帮助你生成任务语法。  

5. 检查结果  
下图中`run`为服务器反馈结果
![](https://s1.ax1x.com/2020/08/31/dOFGa4.png)  

-----

### <a id="wecaht">微信通知</a>
1. 前往[Server酱](http://sc.ftqq.com/)登陆账号并绑定微信，获取推送链接如`https://sc.ftqq.com/你的SCKEY.send`
2. 添加secret变量`URL`,内容为上一步获取的链接  
3. 推送预览：   
![](https://s1.ax1x.com/2020/08/31/dOujyj.jpg)  
4. 如不需要微信推送，将`main.py`中最后微信通知代码全删，`clock.yml`中最后Run部分删除`${{secrets.URL}}`。  
5. 👍感谢Server酱

-----

### <a id="zhuabao">抓包</a>  
待添加

------



