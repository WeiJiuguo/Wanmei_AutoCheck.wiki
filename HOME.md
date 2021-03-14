### 目录
- [鸣谢](#thanks)
- [部署到Github(现行版本未测试)](#start)
- [校内校外转换](#mark)
- [微信通知](#微信通知)
- [获取deviceId](#deviceId)
- [关闭打卡](#off)
- [其他部署方案](#scf)
-----
### <a id="thanks">鸣谢</a>
**鸣谢所有参与完美校园打卡项目的大佬们**

-----
### <a id="start">开始</a>
1. Star并[Fork](https://github.com/YooKing/HAUT_autoCheck/fork)此项目。  
2. 进入你的仓库，`Settings → Secrets`,  
![](https://s1.ax1x.com/2020/10/27/BMbtgJ.png)  
添加1个 Secret（利用secret解决隐私问题）：   

<div align=center>

| Secrets| 内容 |备注|
| :----:| :----: |:----:|
|USERS|`完美校园手机号,密码,deviceId,SCKEY`|①英文逗号<br>②多用户只需换行，按照格式再输入一行<br>③SCKEY只需一个且要填在第一个用户后面。<br>④如果不填`SCKEY`，每行末尾保留逗号。|

</div>

&emsp;&emsp;格式说明：  

<div align=center>

| 标题| 内容 |
| :----:| :----: |
|完美校园手机号|`手机号`|
|密码|`完美校园密码`|
|deviceId|[如何获取deviceId](#deviceId)|
|SCKEY|[如何获取SCKEY](#wecaht)|

</div>

&emsp;&emsp;示例:  

&emsp;&emsp;![](https://s3.ax1x.com/2021/01/26/sXtkLT.png)  

3. 修改校内打卡地址   
修改`main.py`中 jsons 中 "areaStr" 元素。

4. 开启Actions  
点`Actions`，再点I understand...  
随意在`README.md`加减字符，提交修改首次运行。  
如果你的 workflow 60天没有更新，需要在`clock`Workflows找到`Enable`按妞，点击启用。 

5. 修改时间  
打开本项目 `workflows/clock.yml` 文件，找到：   
```
    schedule:
    - cron: 30 23 * * *
    - cron: 30 5,13 * * *
```
&emsp;&emsp;此时间为国际时间，+8 可推算出:07:00,13:30,21:30,  
&emsp;&emsp;可以前往[https://crontab.guru/](https://crontab.guru/),帮助你生成任务语法。  
&emsp;&emsp;目前`Action`延迟少至十几分钟，多至一个小时，请各位自行测试设定合适时间。  

6. 检查结果  
下图中`run`为服务器反馈结果：
![](https://s1.ax1x.com/2020/10/30/BNM6hD.png)  

-----

### <a id="mark">校内校外转换</a>
打开本项目 `main.py` 文件，找到：   
```python
    #校内校外开关
    mark = 1
```
&emsp;&emsp;设置 `mark = 1`,表示校外打卡，第一次需要自己打卡以后不需要。  
&emsp;&emsp;设置 `mark = 0`,表示校内打卡。

-----

### <a id="deviceId">获取deviceId</a>  

待完善，先去看看issue。请大佬们多提issue多多献策  

-----

### <a id="wecaht">微信通知</a>
1. 前往新版[Server酱](https://sct.ftqq.com/)登陆账号并绑定微信，获取推送`SendKey`如`SCTxxxxxxxxxxx`。
2. 将此`SendKey`按照上面的说明填入`USERS`。  
3. 推送预览：   
![](https://s1.ax1x.com/2020/10/30/BNMg9e.png)  
4. 如不需要微信推送，不填推送`SendKey`即可。  
5. 👍感谢Server酱。

-----
### <a id="off">关闭打卡</a>  

1. 进入你的 fork 的仓库，`Settings → Actions`,  
![](https://s1.ax1x.com/2020/10/21/BCSNxU.png)   
2. 选择`Disable Actions`,然后点击`save`即可。   

-----

### <a id="scf">其他部署方案</a>  
- 腾讯云函数详见[HAUT_autoCheck_SCF](https://github.com/Revincx/HAUT_autoCheck_SCF)  
- [其他部署方案](https://github.com/YooKing/HAUT_autoCheck/issues/47)  






