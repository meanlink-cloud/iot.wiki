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

> #### 1.1.3 Request Parameters:

| Name | Type | Required | Description |

|---|---|---|---|---|

| spid |String| Yes | Sending Account |

| pwd |String| Yes | Password, see Special Note 1| |starttime| String |Yes| Start time, example 20260622|

|endtime| String |Yes| End time, example 20260625, time span not exceeding 7 days|

|timestamp |String |Yes| Timestamp|

Special Note 1: Encryption rules for encrypted transmission:

pwd = MD5(spid + fixed string (00000000) + pwd(plaintext) + timestamp), please pass the current sending time as the timestamp, otherwise it may expire and fail verification.

> #### 1.1.4 Returned Fields:

|Name| Type| Required|Description|

|---|---|---|---|

|spid |String|Yes| Sending Account|

|status |String |Yes| Submission Status (Refer to Submission Status Error Code Table)|

|desc |String |Yes| Status Description|

|results| JSON|Yes | Returned Card List Collection|

results

|Name| Type| Required|Description|

|---|---|---|---|---|

|iccid| String|Yes|iccid Number|

|ratePlan| String|Yes | Tariff Package|

|status| String|Yes | Card Status|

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

| Name | Type | Required | Description |

|---|---|---|---|---|

|spid| String | Yes | Sending Account |

|pwd| String | Yes | Password |

|timestamp| String | Yes | Timestamp |

|iccids | String | Yes | Collection of ICCID numbers, maximum 50 |

> #### 1.2.4 Return Fields:

| Name | Type | Required | Description |

|---|---|---|---|

|spid |String|Yes| Sending Account |

|status |String |Yes| Submission Status (Refer to Submission Status Error Code Table)|

|desc |String |Yes| Status Description|

|results|JSON|Yes | Return Card Information Details|

results

|Name| Type| Required | Description |

|---|---|---|---|---|

|iccid |String|Yes| ICCID Number|

|imsi |String |Yes| International Mobile Subscriber Identity (for network authentication)|

|msisdn |String |Yes| Mobile Number|

|status| String|Yes | Card Status|

|simProfileId| String|Yes | SIM Profile ID|

|globalSimType| String|Yes | Global SIM Type: None (Non-global roaming, limited to local use)|

|modemID| String|Yes |Modem ID|

|deviceID| String|Yes |Device ID|

|euiccid| String|Yes |eUICC Identifier: None (Non-eSIM)|

|simNotes| String|Yes |Notes|

|mec| String|Yes |MEC Edge Node|

|fixedIPAddress| String|Yes |Fixed IP|

|accountId| String|Yes |Account ID|

|dateAdded| String|Yes |Entry Time|

|dateActivated| String|Yes |Activation Time|

|communicationPlan| String|Yes |Communication Plan|

|ratePlan| String|Yes |Tariff Package|

|extprams|JSON|No |Extended Parameters|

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

### 1.3 Error Code Table

> #### 1.3.1 Submission Status Error Code Reference Table

|Error Status |Error Description|

|---|---|

|0/ACCEPTD |Request successful|

|-1 |Incorrect username or password|

|-12 |Illegal request IP|

|-15 |Incorrect encryption time range|

|-16 | Incorrect encryption password|

|-98 | Query quantity exceeds threshold|

|-99 | Query time range|

|-100 | Unknown error|

```