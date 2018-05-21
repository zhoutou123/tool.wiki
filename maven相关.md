# 1. 导入本地jar
   ```
mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>
```
    <path-to-file>: 要安装的JAR的本地路径 
    <group-id>：要安装的JAR的Group Id 
    <artifact-id>: 要安装的JAR的 Artificial Id 
    <version>: JAR 版本 
    <packaging>: 打包类型，例如JAR