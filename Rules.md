> 如果您有好的扫描规则，请通过创建[Rule Issue](https://github.com/wufeifei/cobra/issues/new)，我们测试审核后会更新到此处。

## PHP
Extensions: php, php3, php4, php5

Rule Name | Regex | Source | Description
---|---|---|---
SQL Injection| | |
 |```mysql_query\\s?\\(|mysqli_query\\s?\\(|pg_execute\\s?\\(|pg_insert\\s?\\(|pg_query\\s?\\(|pg_select\\s?\\(|pg_update\\s?\\(|sqlite_query\\s?\\(|msql_query\\s?\\(|mssql_query\\s?\\(|odbc_exec\\s?\\(|fbsql_query\\s?\\(|sybase_query\\s?\\(|ibase_query\\s?\\(|dbx_query\\s?\\(|ingres_query\\s?\\(|ifx_query\\s?\\(|oci_parse\\s?\\(|sqlsrv_query\\s?\\(|maxdb_query\\s?\\(|db2_exec\\s?\\(```| | 
 |```\\\"\\ *(S|s)(E|e)(L|l)(E|e)(C|c)(T|t)[^\"]*\"\\ *\\.\\ *\\w[^.]*\\.\\ *\\\"```| | 
Dangerous Function| | |
 |```dl\\s?\\(```| |动态载入扩展
 |```register_tick_function\\s?\\(```| |代码执行
 |```register_shutdown_function\\s?\\(```| |代码执行
 |```create_function\\s?\\(```| |代码执行
 |```preg_replace\\s?\\(```| |代码执行
 |```assert\\s?\\(```| |代码执行
 |```eval\\s?\\(```| |代码执行
 |```^.*\\`.*\\`.*$```| | 
 |```expect_popen\\s?\\(```| |命令执行
 |```pcntl_exec\\s?\\(```| |命令执行
 |```proc_open\\s?\\(```| |命令执行
 |```passthru\\s?\\(```| |命令执行
 |```popen\\s?\\(```| |命令执行
 |```(?<!curl_)exec\\s?\\(```| |命令执行
 |```system\\s?\\(```| |命令执行
 |```shell_exec\\s?\\(```| |命令执行
Deprecated Function| | 
 |```\\$HTTP_(SERVER|GET|POST|SESSION|ENV|COOKIE)_VARS|\\$HTTP_POST_FILES```| | 弃用函数
 |```mcrypt_generic_end\\s?\\(```| |弃用不安全的加密函数，使用mcrypt_generic_deinit替换
 |```mcrypt_cbc\\s?\\(|mcrypt_cfb\\s?\\(|mcrypt_ecb\\s?\\(|mcrypt_ofb\\s?\\(|mcrypt_encrypt\\s?\\(```| |弃用不安全的加密函数, 使用mcrypt_generic替换。
 |```dd\\s?\\(```| | dd()
Weak Function| | |
 |```uniqid\\s?\\(```| | uniqid() 是以微妙计算出的唯一ID，但由于时间戳是可以遍历的，所以建议不要用它作为随机数种子。
 |```mt_rand\\s?\\(|srand\\s?\\(```| | mt_rand存在整形溢出http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-0755; srand只有产生4294967295可能性
 |```md5\\s?\\(```| | 
 |```CRYPT_STD_DES|CRYPT_EXT_DES|CRYPT_MD5```| | 
LFI/RFI| | |
 |```require_once\\s?(\\(|'|\\\"|$).*\\\\$.*$```| | 
 |```include_once\\s?(\\(|'|\\\"|$).*\\\\$.*$```| | 
 |```include\\s?(\\(|'|\\\"|$).*\\\\$.*$```| | 
 |```require\\s?(\\(|'|\\\"|$).*\\\\$.*$```| | 
Header Injection| | |
 |```_SERVER\\[\\s*('|\")HTTP_HOST('|\")\\s*\\]```| | HTTP_HOST不做过滤会导致注入或重定向漏洞
 |```header\\s?(\\(|'|\\\"|$).*\\$.*```| | 
XSS/CSRF| | |
 |```(echo(\\s*\\()?|(print(_r)?|exit|die|printf|vprintf|trigger_error|user_error|odbc_result_all|ovrimos_result_all|ifx_htmltbl_result)\\s*\\()\\s*[^;]*\\$_(GET|POST|REQUEST|SERVER|COOKIE)```|RIPS| 
 |```\\.\\=.*?\\s*\\$_((POST|GET)\\[.*?\\]|SERVER\\[.?(REQUEST_URI|QUERY_STRING))```| | 
 |```(echo|print|print_r|exit|die|printf|vprintf).*?\\s*\\$_((POST|GET)\\[.*?\\]|SERVER\\[.?(REQUEST_URI|QUERY_STRING))```| | 
Object Injection|```unserialize\\s?\\(```| | https://www.owasp.org/index.php/PHP_Object_Injection
Logic Bug| | |
 |```if\\s?\\(\\s?.*\\s?(?<!\\!)(?<!=)(?<!<)(?<!>)=(?!=)\\s?('|\").*('|\")\\s?\\)```| | 低级逻辑漏洞: if($a == $b) 写成 if($a = $b)
Information Leak|```phpinfo\\s?\\(|show_source\\s?\\(|highlight_file\\s?\\(```| | 

## Java
Extensions:java

Rule Name | Regex | Source | Description
---|---|---|---
Deprecated Function| | | 
 |```System\\.loadLibrary\\(```| | System.loadLibrary()
 |```X509Certificate\\[\\s?\\]\\s*getAcceptedIssuers\\(\\s?\\)```| | insecure certificate validation http://www.nakov.com/blog/2009/07/16/disable-certificate-validation-in-java-ssl-connections
 |```response\\.sendFIle\\s?\\(|response\\s?\\(\\s?\\)\\.sendFile\\s?\\(```| |unsafe file access vert.x
Input Validation| | | 
 |```getParameterNames\\s?\\(|getParameter\\s?\\(|getParameterValues\\s?\\(|getParamaterMap\\s?\\(```| | 
 |```session\\.setAttribute\\(\\\".*\\\",\\s*req(uest)?\\.getParameter\\(```| | 
Command Execute|```getRuntime\\s?\\(```| | 
Weak Algorithm|```\\.getInstance\\s?\\(\\s?\\\"(MD5|SHA-1)\\\"```| | 
 |```Cipher....Instance\\s?\\(\\s?\\\".*ECB```| | ECB
 |```Cipher.newInstance\\s?\\(\\s?\\\"DES|Cipher.getInstance\\s?\\(\\s?\\\"DES```| | DES
 |```java\\.util\\.Random```| |random
Resource Executable| | 
 |```getIntent\\s\\(```| | 
 |```openOrCreateDatabase\\s?\\(```| | 
Buffer Overflow|```sun\\.misc\\.Unsafe```| | 
Information Leak|```log(ger)?\\..*?\\(.*(([^a-z]ssn[^a-z])|getssn|ssn\\(|socialsecurity|taxid|email|e_mail|emailaddress|pass|amount|account|acct|address|phone|phonenumber|zip|postal)```| | 
Stack Trace|```printStackTrace\\s?\\(```| | 

## JSP
Extensions: jsp

Rule Name | Regex | Source | Description
---|---|---|---
LFI| | | 
 |```<jsp:include[^>]*request\\.```| | 
 |```(\\%\\@include[^>]*file\\=.*\\<\\%\\=.*|<jsp:include[^>]*)request\\.```| | 
XSS| | | 
 |```\\<\\%=\\s*request\\.(getParameter|getQueryString)\\s*\\(```| | 
 |```\\<\\%=\\s*request\\.getQueryString\\(```| | 
 |```\\<\\%=\\s*request\\.getParameter\\(```| | 
 |```\\<\\%=\\s*request\\.get(?!(Parameter|QueryString)).*\\(```| | 
 |```input.*type=(\\\"|\\')?hidden.*=.*request\\.get(Parameter|QueryString)```| | XSS/CSRF
 |```out\\.println\\s*\\(\\s*request\\.get(Parameter|QueryString)\\s*\\(\\s*\\\"```| | XSS/CSRF
 |```\\<\\%(\\s*print|=)\\s*request\\.get(Parameter|QueryString)\\s?\\(```| | XSS/CSRF
Weak Function| | | 
 |```\\.getInstance\\s?\\(\\s?\\\"(MD5|SHA-1)\\\"```| | 
Header Injection| | | 
 |```\\.addHeader\\s?\\(\\s?(\\'|\\\").*(\\'|\\\")\\s?,```| | | 
Stack Trace| | | 
 |```\\.printStackTrace\\s?\\(```| | | 

## HTML
Extensions: htm, html

Rule Name | Regex | Source | Description
---|---|---|---
Sensitive Information|```<input.*\\'?\\\"?hidden\\'?\\\"?```| | 

## Javascript
Extensions: js

Rule Name | Regex | Source | Description
---|---|---|---
Logic Bug| | | 
 |```if\\s?\\(\\s?.*\\s?(?<!\\!)(?<!=)(?<!<)(?<!>)=(?!=)\\s?('|\").*('|\")\\s?\\)```| |if a=a
Weak Function| | | 
 |```Math\\.random\\s?\\(```| | 
 |```\\.postMessage\\s?\\(.*\\,.*\\*.*\\)```| | http://www.hpenterprisesecurity.com/vulncat/en/vulncat/index.html
 |```location\\.replace```| | location.replace
 |```\\.innerHTML```| |.innerHTML
 |```eval\\s?\\(```| | 
 |```document\\.write```| | 
 |```localStorage\\.```| |localsStorage
 |```ws:\\\/\\\/```| |web socket
 |```navigator.geolocation.getCurrentPosition```| |privacy geolocation

## TODO
ASP.Net / ASP / C / C++ / Objective C / Python / Ruby / Visual Basic

## Reference
OSSEC - https://github.com/wazuh/ossec-rules/blob/master/rootcheck/system_audit_rcl.txt