#### 主要升级内容
* 变更了许可证，从LGPL v3,变更为GPL v3
* 重新组织了maven plugin的管理方式
* 升级了maven plugin的版本
* 升级了依赖包的版本

#### 变更了许可证

在Beangle 4之后，大量采用scala代码开发，采用GPL v3，会鼓励客户端代码也采用类似的协议，保持采用beangle构建的应用都是开放的。

#### 重新组织了maven plugin的管理方式

新的pom中，增加了pluginManagement元素，针对常用的plugin，在此进行管理和配置。这样子模块可以选择性依赖，依赖时代码书写量变小了。

#### 升级了maven plugin的版本

* maven-compiler-plugin(3.0 -> 3.1)
* maven-deploy-plugin(2.7 -> 2.8.1)
* maven-install-plugin（2.4 -> 2.5.1）
* maven-release-plugin(2.3.2 -> 2.4.2)
* cobertura-maven-plugin(2.5 -> 2.6)
* maven-site-plugin(3.2 -> 3.3)
* maven-project-info-reports-plugin(2.6 -> 2.7)
* maven-surefire-report-plugin(2.15 -> 2.16)
* maven-jxr-plugin(2.3 -> 2.4)
* maven-pmd-plugin(2.7.1 -> 3.0.1)
* maven-checkstyle-plugin(2.10 -> 2.11)
* maven-surefire-plugin(2.15 -> 2.16)

#### 升级了依赖包的版本

* slf4j(1.6.6 -> 1.7.5)
* logback(1.0.7 -> 1.0.13)
* testng(6.5.2 -> 6.8.7)
* junit(4.10 -> 4.11)
* h2(1.3.172 -> 1.3.174)
* osgi(4 -> 5.0.0)
