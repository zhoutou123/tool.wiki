# 1. 导入本地jar
   ```
mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>
```
    <path-to-file>: 要安装的JAR的本地路径 
    <group-id>：要安装的JAR的Group Id 
    <artifact-id>: 要安装的JAR的 Artificial Id 
    <version>: JAR 版本 
    <packaging>: 打包类型，例如JAR
# 2. 自定义maven项目原型
[eclipse通过maven-archetype-plugin插件创建项目原型](https://blog.csdn.net/qq_28382071/article/details/58703549) 
# 3. 删除远程分支
    `git push origin :br`