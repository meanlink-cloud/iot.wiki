## IOT接口说明

### 1.1 IOT卡查询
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
|starttime|	String	|是|	开始时间|
|endtime|	String	|是|	结束时间|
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
|results|	String|是	|返回卡列表合集|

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

### 1.4 错误码表

> #### 1.4.1 提交状态错误码对照表

|错误状态	|错误描述|
|---|---|
|0/ACCEPTD	|提交成功|
|-1	|账号或者密码错误|
|-2	|存在非法号码|
|-3	|扣费失败|
|-4	|号码为空|
|-5	|内容为空|
|-6	|未报备签名|
|-7	|通道分配错误|
|-8	|余额不足|
|-9	|号码重复|
|-10	|号码为空|
|-11	|发送次数受限|
|-12	|非法请求IP|
|-13	|命令错误|
|-14	|自定义流水错误（1-24位数字+字母）|
|-15	|时间范围错误|
|-16|	加密密码错误|
|-100|	未知错误|

> #### 1.4.2 回执报告错误码对照表

|错误状态|错误描述|
|---|---|
|DELIVRD	|送到手机|
|UNDELIV	|无法投递|
|UNKNOWN	|发送失败|
|ACTION         |点击|
|READ           |已读|

```
