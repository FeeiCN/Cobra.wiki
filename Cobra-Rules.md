## PHP
Rule Name | Regex | Source | Description
---|---|---|---
SQL Injection|``````| |
 |```mysql_query\\s?\\(|mysqli_query\\s?\\(|pg_execute\\s?\\(|pg_insert\\s?\\(|pg_query\\s?\\(|pg_select\\s?\\(|pg_update\\s?\\(|sqlite_query\\s?\\(|msql_query\\s?\\(|mssql_query\\s?\\(|odbc_exec\\s?\\(|fbsql_query\\s?\\(|sybase_query\\s?\\(|ibase_query\\s?\\(|dbx_query\\s?\\(|ingres_query\\s?\\(|ifx_query\\s?\\(|oci_parse\\s?\\(|sqlsrv_query\\s?\\(|maxdb_query\\s?\\(|db2_exec\\s?\\(```| | 
 |```\\\"\\ *(S|s)(E|e)(L|l)(E|e)(C|c)(T|t)[^\"]*\"\\ *\\.\\ *\\w[^.]*\\.\\ *\\\"```| | 
Dangerous Function| | |
 |```dl\\s?\\(```| |Load PHP Extension
 |```register_tick_function\\s?\\(```| |Code Execution
 |```register_shutdown_function\\s?\\(```| |Code Execution
 |```create_function\\s?\\(```| |Code Execution
 |```preg_replace\\s?\\(```| |Code Execution
 |```assert\\s?\\(```| |Code Execution
 |```eval\\s?\\(```| |Code Execution
 |```^.*\\`.*\\`.*$```| |Extension Execute
 |```expect_popen\\s?\\(```| |Command Execution
 |```pcntl_exec\\s?\\(```| |Command Execution
 |```proc_open\\s?\\(```| |Command Execution
 |```passthru\\s?\\(```| |Command Execution
 |```popen\\s?\\(```| |Command Execution
 |```(?<!curl_)exec\\s?\\(```| |Command Execution
 |```system\\s?\\(```| |Command Execution
 |```shell_exec\\s?\\(```| |Command Execution
Deprecated Function| | 
 |```\\$HTTP_(SERVER|GET|POST|SESSION|ENV|COOKIE)_VARS|\\$HTTP_POST_FILES```| | 官方弃用函数
 |```mcrypt_generic_end\\s?\\(```| |弃用不安全的加密函数，使用mcrypt_generic_deinit替换
 |```mcrypt_cbc\\s?\\(|mcrypt_cfb\\s?\\(|mcrypt_ecb\\s?\\(|mcrypt_ofb\\s?\\(|mcrypt_encrypt\\s?\\(```| |弃用不安全的加密函数, 使用mcrypt_generic替换。
Weak Function| | |
 |```uniqid\\s?\\(```| | 
 |```mt_rand\\s?\\(|srand\\s?\\(```| | 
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
 |```if\\s?\\(\\s?.*\\s?(?<!\\!)(?<!=)(?<!<)(?<!>)=(?!=)\\s?('|\").*('|\")\\s?\\)```| | 逻辑漏洞
Information Leak|```phpinfo\\s?\\(|show_source\\s?\\(|highlight_file\\s?\\(```| | 
## Java
todo

## JSP
todo

## HTML
todo

## Javascript
todo

## TODO
ASP.Net / ASP / C / C++ / Objective C / Python / Ruby / Visual Basic