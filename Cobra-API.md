{url} = http://cobra.wufeifei.com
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
name | POST | False | 'string' | Project Name
type | POST | False | 'string' | Project Type (tesla/java/php)
repository | POST | False | 'string' | Git/SVN URL
branch | POST | False | 'string' | Code Branch
version | POST | False | 'string' | Branch Version
online_version | POST | True | 'string' | Branch Online Version
files | POST | True | file_path:online_version | Files
author | POST | True | 'string' | Author

#### Response Values
JSON
```
{
    status: 1001,
    result: {
        scan_id: '34b9a295d037d47eec3952e9dcdb6b2b'
    }
}
```
#### Errors/Exceptions
Code | Mean
---|---
1001| Success
1002| name empty
1003|type empty
1004|repository empty
1005|branch empty
1006|version empty
4444|unknown error

#### Examples
Use curl for test
```
curl -X POST "name=test" http://cobra.wufeifei.com/add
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
curl -X POST "scan_id=34b9a295d037d47eec3952e9dcdb6b2b" http://cobra.wufeifei.com/status
```
Response
```
{
    status: 1001,
    result: {
        status: 'info',
        report: 'http://cobra.wufeifei.com/report=34b9a295d037d47eec3952e9dcdb6b2b'
    }
}
```