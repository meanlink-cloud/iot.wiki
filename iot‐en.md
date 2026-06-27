
## IoT Interface Description

### 1.1 Card Query

> #### 1.1.1 Interface Address:

http://ip:port/iot/sim/getsimlists/v1 

> #### 1.1.2 Request Example:

POST Request JSON Format

```

{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"1658199144",
"starttime":"20260622",
"endtime":"20260625"
}
```

> #### 1.1.3 Request parameters:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|pwd|String|Yes|Password, see Special Note 1|
|starttime|String|Yes|Start time, example 20260622|
|endtime|String|Yes|End time, example 20260625, time span not exceeding 7 days|
|timestamp|String|Yes|Timestamp|

Special Note 1: Encryption rules for encrypted transmission:
pwd = MD5(spid + fixed string (00000000) + pwd(plaintext) + timestamp), please pass the current sending time as the timestamp, otherwise it may expire and fail verification.

> #### 1.1.4 Returned Fields:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|status|String|Yes|Submission Status (Refer to Submission Status Error Code Table)|
|desc|String|Yes|Status Description|
|results|JSON|Yes|Returned Card List Collection|

results

|Name|Type|Required|Description|
|---|---|---|---|
|iccid|String|Yes|iccid Number|
|ratePlan|String|Yes|Tariff Package|
|status|String|Yes|Card Status|

> #### 1.1.5 Returned Example:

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
"desc": "Query successful",
"status": "0"
}
```

### 1.2 Card Details Query

> #### 1.2.1 Interface Address:

http://ip:port/iot/sim/getdetails/v1 

> #### 1.2.2 Request Example:

POST Request JSON Format

```

{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"1658199144" ,
"iccids":"iccid1,iccid2,iccid3"
}
```

> #### 1.2.3 Request Parameters:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|pwd|String|Yes|Password|
|timestamp|String|Yes|Timestamp|
|iccids|String|Yes|Collection of ICCID numbers, maximum 50|

> #### 1.2.4 Return Fields:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|status|String|Yes|Submission Status (Refer to Submission Status Error Code Table)|
|desc|String|Yes|Status Description|
|results|JSON|Yes|Return Card Information Details|

results

|Name|Type|Required|Description|
|---|---|---|---|
|iccid|String|Yes|ICCID Number|
|imsi|String|Yes|International Mobile Subscriber Identity (for network authentication)|
|msisdn|String|Yes|Mobile Number|
|status|String|Yes|Card Status|
|simProfileId|String|Yes|SIM Profile ID|
|globalSimType|String|Yes|Global SIM Type: None (Non-global roaming, limited to local use)|
|modemID|String|Yes|Modem ID|
|deviceID|String|Yes|Device ID|
|euiccid|String|Yes|eUICC Identifier: None (Non-eSIM)|
|simNotes|String|Yes|Notes|
|mec|String|Yes|MEC Edge Node|
|fixedIPAddress|String|Yes|Fixed IP|
|accountId|String|Yes|Account ID|
|dateAdded|String|Yes|Entry Time|
|dateActivated|String|Yes|Activation Time|
|communicationPlan|String|Yes|Communication Plan|
|ratePlan|String|Yes|Tariff Package|
|extprams|JSON|No|Extended Parameters|

> #### 1.2.5 Example Return:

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
"desc": "Query successful",
"status": "0"
}
```


### 1.3 Card Data Usage Inquiry

> #### 1.3.1 Interface Address:

http://ip:port/iot/sim/ctdusages/v1 

> #### 1.3.2 Request Example:

POST Request JSON Format

```
{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"1658199144",
"iccid":"iccid1,iccid2,iccid3"
}

```

> #### 1.3.3 Request Parameters:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|pwd|String|Yes|Password|
|timestamp|String|Yes|Timestamp|
|iccids|String|Yes|ICCID number set, maximum 50|
> #### 1.3.4 Return Fields:
|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|status|String|Yes|Submission Status (Refer to Submission Status Error Code Table)|
|desc|String|Yes|Status Description|
|results|JSON|Yes|Returns Card Traffic Information Details|

results

|Name|Type|Required|Description|
|---|---|---|---|
|iccid|String|Yes|Unique Identifier for SIM Card|
|imsi|String|Yes|International Mobile Subscriber Identity (IMSI) (used for network authentication)|
|msisdn|String|Yes|Mobile Number|
|imei|String|Yes|IMEI (Empty, indicates the terminal has not yet reported or bound)|
|status|String|Yes|Status|
|ratePlan|String|Yes|Tariff Plan|
|communicationPlan|String|Yes|Communication Scheme|
|ctdDataUsage|long|Yes|Remaining Data|
|ctdSMSUsage|long|Yes|Remaining SMS|
|ctdVoiceUsage|long|Yes|Remaining Voice|
|ctdSessionCount|long|Yes|Number of Connections|
|overageLimitReached|boolean|Yes|Data usage limit reached|
|overageLimitOverride|String|Yes|Override overage limit|
|extprams|JSON|No|Extended Parameters|

> #### 1.3.5 Return example:

```
{ 
"results": [{ 
"iccid": "89620100001971548827", 
"imsi": "510013190926980", 
"msisdn": "6281431674572", 
"imei": "8659750803643627", 
"status": "ACTIVATED", 
"ratePlan": "Prepaid 3GB 30d POC/TRIAL Rp0 260225", 
"communicationPlan": "Cisco QA Indosat CP", 
"ctdDataUsage": 59472896, 
"ctdSMSUsage": 0, 
"ctdVoiceUsage": 0, 
"ctdSessionCount": 2, "overageLimitReached": false, 
"overageLimitOverride": "DEFAULT", 
"extprams":{} 
}, 
{ 
"iccid": "89620100001971548827", 
"imsi": "510013190926980", 
"msisdn": "6281431674572", 
"imei": "8659750803643627", 
"status": "ACTIVATED", 
"ratePlan": "Prepaid 3GB 30d POC/TRIAL Rp0 260225", 
"communicationPlan": "Cisco QA Indosat CP", 
"ctdDataUsage": 59472896, 
"ctdSMSUsage": 0, 
"ctdVoiceUsage": 0, "ctdSessionCount": 2,
"overageLimitReached": false,
"overageLimitOverride": "DEFAULT",
"extprams":{}
}
],
"spid": "XXX",
"desc": "Query successful",
"status": "0"
}
```

### 1.4 Card Activation/Suspension
> #### 1.4.1 Interface Address:
http://ip:port/iot/sim/updstatus/v1 
> #### 1.4.2 Request Example:

POST Request JSON Format

```
{
"spid":"XXX",
"pwd":"XXX",
"timestamp":"1658199144" ,
"status":"ACTIVATED",
"iccids":"iccid1,iccid2,iccid3"
}
```

> #### 1.4.3 Request Parameters:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|pwd|String|Yes|Password|
|timestamp|String|Yes|Timestamp|
|status|String|Yes|"ACTIVATED" or "DEACTIVATED"|
|iccids|String|Yes|Collection of ICCID numbers, maximum 50|

> #### 1.4.4 Return Fields:

|Name|Type|Required|Description|
|---|---|---|---|
|spid|String|Yes|Sending Account|
|status|String|Yes|Submission Status (Refer to Submission Status Error Code Table)|
|desc|String|Yes|Status Description|
|results|JSON|Yes|Return Card Information Details|

results

|Name|Type|Required|Description|
|---|---|---|---|
|iccid|String|Yes|ICCID Number|
|status|String|Yes|Card Status|

> #### 1.4.5 Example Return:

```

{
"results": [
{
"iccid": "89620100001971548850",
"status": "ACTIVATED"
},
{
"iccid": "89620100001971548850",
"status": "ACTIVATED"
}
],
"spid": "XXX",
"desc": "Request Successful",
"status": "0"
}

```
### 1.5 Error Code Table

> #### 1.5.1 Submission Status Code Reference Table

|Status Code|Status Description|
|---|---|
|0/ACCEPTD|Request Successful|
|-1|Incorrect Account or Password|
|-12|Invalid Request IP|
|-15|Incorrect Encryption Time Range|
|-16|Incorrect Encryption Password|
|-98|Query Count Exceeds Threshold|
|-99|Incorrect Query Time Range|
|-100|Unknown Error|
```