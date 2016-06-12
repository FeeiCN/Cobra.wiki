眼镜蛇(Cobra)是一款定位于静态代码安全分析工具，目的是为了找出源代码中存在的安全隐患或者漏洞。

#### 0x01 扫描流程

##### A.漏洞出现前（检测）
我们将互联网上常见的漏洞梳理为Cobra的检测规则，能够在漏洞被白帽子发现前就扫描出风险点并解决，防范与未然。

##### B.漏洞出现中（扫描）
当企业收到白帽子提交的漏洞后，会在第一时间修复漏洞，并可以通过Cobra来添加扫描规则检测企业的所有项目是否存在类似漏洞。

##### C.漏洞出现后（限制）
当企业修复漏洞后，可以通过设置修复/验证规则来限制以后所有提交的代码都需要过修复/验证规则，否则不予上线。

#### 0x02 扫描方式

提供自助操作界面供扫描，同时也提供标准全功能[API](https://github.com/wufeifei/cobra/wiki/API)接口供第三方系统调用（比如发布系统）
![Cobra Framework](https://raw.githubusercontent.com/wufeifei/cobra/master/doc/FRAMEWORK.png)
![Cobra Manual](https://raw.githubusercontent.com/wufeifei/cobra/master/doc/SCREENSHOT.gif)

#### 0x03 漏洞类型

