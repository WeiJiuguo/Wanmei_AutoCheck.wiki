### Content
- [Thanks](#thanks)
- [Begin](#start)
- [Other deployment scenarios](#scf)
- [WeChat notification](#wechat)
- [Get deviceId](#deviceId)
-----
### <a id="thanks">Thanks</a>
**Thanks to all the big guys who participated in the wanmeixiaoyuan check-in project**

-----
### <a id="start">Begin</a>
This method deploys to Github (may fail)
1. Star and [Fork](https://github.com/YooKing/HAUT_autoCheck/fork).  
2. Into your Repositories，`Settings → Secrets`,   
add one Secret（Solving privacy concerns with secrets）：   

<div align=center>

| Secrets| content |note|
| :----:| :----: |:----:|
|USERS|`wanmeixiaoyuan phone number,password,deviceId,SendKey`|①English comma<br>②Multiple users only need a new line, and enter another line according to the format<br>③SendKey only needs one and should be filled in after the first user.  <br>④If you do not fill in `SendKey`, keep a comma at the end of each line. |

</div>

&emsp;&emsp;Format specification：  

<div align=center>

| Title| content |
| :----:| :----: |
|deviceId|[How to get deviceId](#deviceId)|
|SendKey|[How to get SendKey](#wecaht)|

</div>

&emsp;&emsp;The sample:  

&emsp;&emsp;![](https://s3.ax1x.com/2021/01/26/sXtkLT.png)  

3. Modify on-campus check-in address
 Modify the "areaStr" element in jsons in `index.py`.

4. Enable Actions  
Click`Actions`，Click I understand...  
Feel free to add or subtract characters in `README.md` and submit the changes for the first run.
 If your workflow has not been updated for 60 days, you need to find the `Enable` button in the `clock` Workflows and click to enable it.

5. Change the time  
Open the `workflows/clock.yml` file of this project and find:
 
```
    schedule:
    - cron: 30 23 * * *
    - cron: 30 5,13 * * *
```
&emsp;&emsp;This time is international time, +8 can be calculated: 07:00, 13:30, 21:30,  
&emsp;&emsp;You can go to [https://crontab.guru/](https://crontab.guru/) to help you generate task grammar.

6. Inside-campus and outside-campus transfers  
Open the `index.py` file of this project and find it in the last function: 
```python
    mark = 1 #or mark = 0
```
&emsp;&emsp;Set `mark = 1`, which means inside-campus,  
&emsp;&emsp;Set `mark = 0`, which means outside-campus.

7. Check the results  
In the following figure, `run` is the server feedback result:  
![](https://s1.ax1x.com/2020/10/30/BNM6hD.png)  

-----
### <a id="scf">Other deployment scenarios</a>  
- See Tencent Cloud functions for details[releases](https://github.com/YooKing/HAUT_autoCheck/releases)  
- [Other deployment scenarios](https://github.com/YooKing/HAUT_autoCheck/issues/47)  
-----
### <a id="deviceId">Get deviceId</a>

To be improved, go to the issue first.  Please give more suggestions.  

-----

### <a id="wechat">Wechat notification </a>

1. Go to the new version of [Server酱](https://sct.ftqq.com/), log in to your account and bind to WeChat, and get push `SendKey` such as `SCTxxxxxxxxxxx`.
2. Fill this `SendKey` into `USERS` as described above.
3. If you do not need WeChat push, just leave the `SendKey` blank.
4. 👍Thanks Server sauce.
-----