{url} = http://cobra.wufeifei.com/api/
{key} = *************************

## add
add scan task to cobra

#### Description
```
{url}/add
```

#### Parameters
Name | Method | Optional | Type | Comment
---|---|---|---|---
key | POST | False | 'string' | Key
target | POST | False | 'string' | Git/SVN URL
branch | POST | False | 'string' | Code Branch
old_version | POST | False | 'string' | Old Branch Version(online version)
new_version | POST | True | 'string' | New Branch Version(current version)

#### Response Values
JSON
```
{
    status: 1001,
    result: {
        msg: 'success',
        scan_id: '34b9a295d037d47eec3952e9dcdb6b2b',
        project_id: 1
    }
}
```

#### Examples
Use curl for test
```
curl -H "Content-Type: application/json" -X POST -d '{"key":"you key", "target":"https://github.com/wufeifei/grw.git","branch":"master"}' http://cobra.wufeifei.com/api/add
```
Response
```
{
    status: 1001,
    result: {
        scan_id: '34b9a295d037d47eec3952e9dcdb6b2b'
    }
}
```

## status
get scan status

#### Url
```
{url}/status
```

#### Parameters
Name | Method | Optional | Type | Comment
---|---|---|---|---
key | POST | False | 'string' | Key
scan_id | POST | False | 'string' | Scan ID

#### Response Values
JSON
```
{
    status: 1001,
    result: {
        status: 'info', // scan status
        report: 'http://cobra.wufeifei.com/report=34b9a295d037d47eec3952e9dcdb6b2b' // report url
    }
}
```

Status|Description
---|---
success|Success(未发现任何风险)
info|Risk (存在风险，建议优化，但可以发布！)
critical|Possible Vulnerabilities （可能造成漏洞，并禁止发布！）
vul|Vulnerabilities（确认是漏洞，自动通知安全团队，并禁止发布！）

#### Errors/Exceptions
Code | Mean
---|---
1001| Success
4444|unknown error

#### Examples
Use curl for test
```
curl -H "Content-Type: application/json" -X POST -d '{"key":"your key", "scan_id":"24"}' http://cobra.wufeifei.com/api/status
```
Response
```
{
    status: 1001,
    result: {
        status: 'info', // 状态
        text: '通过(部分存在风险，建议优化!)', // 描述
        report: 'http://cobra.wufeifei.com/report/123', // 报告地址
        allow_deploy: true // 是否允许发布
    }
}
```