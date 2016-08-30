> 如果您有好的扫描规则，请通过创建[Rule Issue](https://github.com/wufeifei/cobra/issues/new)，我们测试审核后会更新到此处。

_本章节正在补充完善，请持续关注!_

你可以通过这篇来学习如何写一个扫描规则：[Cobra扫描规则编写](http://wufeifei.com/scan-engine/)

## 扫描规则列表 ([整理中]())
|支持语言|类型|规则|贡献者|准确率|规则|
|---|---|---|---|---|---|---|
|PHP||||||
||XSS|||||
|||Ouput|[@Feei](http://wufeifei.com)|100%|[Output Param](https://github.com/wufeifei/cobra/wiki/rule_xss_output_param)|
||SSRF|||||
|||CURL|[@Feei](http://wufeifei.com)|100%|[CURL SSRF](https://github.com/wufeifei/cobra/wiki/rule_ssrf_curl)|
||Logic Bug|||||
||Stack Trace|||||
||Deprecated Function|||||
||Information Disclosure|||||
|Java||||||
|Backup||||||
|PSD||||||
|Thumb||||||
|log||||||

## 规则来源

### SonarQube
- [SonarQube Home](https://github.com/SonarSource/sonarqube)
- [SonarQube Rule List](http://dist.sonarsource.com/reports/coverage/cwe/squid_cwe_coverage.html)
- [SonarQube Rule Source](https://github.com/SonarSource/sonar-java/tree/master/java-checks/src/main/java/org/sonar/java/checks)

### RIPS
- [RIPS Rules](https://github.com/ripsscanner/rips/blob/master/config/help.php)
- [RIPS Sinks](https://github.com/ripsscanner/rips/blob/master/config/sinks.php)
- [RIPS Sources](https://github.com/ripsscanner/rips/blob/master/config/sources.php)