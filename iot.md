## IOT接口说明

### 1.1 卡查询
> #### 1.1.1 接口地址：
          http://ip:port/iot/sim/getsimlists/v1
> #### 1.1.2 请求示例：

POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"1658199144"，   
    "starttime":"1658199144"，
    "endtime":"1658199144"
}

```


> #### 1.1.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
| spid |String| 是  | 发送账号  |
| pwd  |String| 是  | 密码，见特别说明1|		
|starttime|	String	|是|	开始时间，示例20260622|
|endtime|	String	|是|	结束时间，示例20260625，时间跨度不超过7天|
|timestamp	|String	|是|	时间戳|

特别说明1：
密文传输加密规则：
pwd = MD5(spid + 固定字符串(00000000) + pwd(明文) + timestamp), timestamp请传当前发送时间，否则可能超过有效期，校验不通过。
> #### 1.1.4 返回字段：

|名称|	类型|	必填|说明|
|---|---|---|---|
|spid	|String|是|	发送账号|
|status	|String	|是|提交状态（参考提交状态错误码对照表）|
|desc	|String	|是|状态描述|
|results|	JSON|是	|返回卡列表合集|

results

|名称|	类型| 必填|	说明|
|---|---|---|---|
|iccid|	String|	是|iccid号|
|ratePlan|	String|是	|资费套餐|
|status|	String|是	|卡状态|

> #### 1.1.5 返回示例：

```
{
    "results": [
        {
            "iccid": "89620100001971548892",
            "status": "TEST_READY",
            "ratePlan": "Prepaid 3GB 30d POC/TRIAL Rp0 260225"
            },
        {
            "iccid": "89620100001971548891",
            "status": "TEST_READY",
            "ratePlan": "Prepaid 3GB 30d POC/TRIAL Rp0 260225"
            }
    ],
    "spid": "XXX",
    "desc": "查询成功",
    "status": "0"
}   
```

### 1.2 卡详情查询

> #### 1.2.1 接口地址：
http://ip:port/iot/sim/getdetails/v1
> #### 1.2.2 请求示例：
POST 请求   JSON格式

```
{
    "spid":"XXX",
    "pwd":"XXX",
    "timestamp":"1658199144" ,
    "iccids":"iccid1,iccid2,iccid3"  
}
```



> #### 1.2.3 请求参数：

| 名称  | 类型  | 必填  | 说明  |
|---|---|---|---|
|spid|	String	|是|	发送账号|
|pwd|	String|	是	|密码|
|timestamp|	String|	是	|时间戳|
|iccids	|String|是|	iccid号集合，最多50个|

> #### 1.2.4 返回字段：

|名称|	类型|	必填|说明|
|---|---|---|---|
|spid	|String|是|	发送账号|
|status	|String	|是|提交状态（参考提交状态错误码对照表）|
|desc	|String	|是|状态描述|
|results|JSON|是	|返回卡信息详情|


results

|名称|	类型|	必填|说明|
|---|---|---|---|
|iccid	|String|是|	iccid号|
|imsi	|String	|是|国际移动用户识别码（用于网络鉴权）|
|msisdn	|String	|是|手机号码|
|status|	String|是	|状态|
|simProfileId|	String|是	|SIM配置文件ID|
|globalSimType|	String|是	|全球SIM类型：无（非全球漫游，限本地使用）|
|modemID|	String|是	|返回卡列表合集|
|deviceID|	String|是	|返回卡列表合集|
|euiccid|	String|是	|返回卡列表合集|
|simNotes|	String|是	|返回卡列表合集|
|mec|	String|是	|返回卡列表合集|
|fixedIPAddress|	String|是	|返回卡列表合集|
|accountId|	String|是	|返回卡列表合集|
|dateAdded|	String|是	|返回卡列表合集|
|dateActivated|	String|是	|返回卡列表合集|
|communicationPlan|	String|是	|返回卡列表合集|
|ratePlan|	String|是	|返回卡列表合集|
|extprams|JSON|否|扩展参数|

> #### 1.2.5 返回示例：

```
{
    "results": [
        {
            "iccid": "89620100001971548850",
            "imsi": "510013190926983",
            "msisdn": "6281431674575",
            "imei": "",
            "status": "TEST_READY",
            "ratePlan": "Prepaid 3GB 30d POC/TRIAL Rp0 260225",
            "communicationPlan": "Cisco QA Indosat CP",
            "dateActivated": null,
            "dateAdded": "2026-04-21 05:37:32.024+0000",
            "accountId": "101040113",
            "fixedIPAddress": null,
            "mec": null,
            "simNotes": null,
            "euiccid": null,
            "deviceID": "POC ANS_210426",
            "modemID": null,
            "globalSimType": "NONE",
            "simProfileId": "NSFISAT-1",
            "extprams": {}
        }
    ],
    "spid": "XXX",
    "desc": "查询成功",
    "status": "0"
}

```

### 1.3 错误码表

> #### 1.3.1 提交状态错误码对照表

|错误状态	|错误描述|
|---|---|
|0/ACCEPTD	|请求成功|
|-1	|账号或者密码错误|
|-12	|非法请求IP|
|-15	|加密时间范围错误|
|-16|	加密密码错误|
|-98|	查询数量超过阈值|
|-99|	查询时间范围|
|-100|	未知错误|

```
