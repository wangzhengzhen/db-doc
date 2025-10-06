## DB-DOC

数据库文档生成工具。基于数据库comment注释，生成文档。支持html，word，markdown格式。

## 支持数据库

MySQL

## 使用指南

1. 选择对应系统平台的版本，解压于当前目录
2. 编辑config.yml配置文件，填入数据库连接信息

- config.yml

```yml
# 数据库配置
db:
  type: mysql
  driverClassName: com.mysql.cj.jdbc.Driver
  jdbcUrl: jdbc:mysql://localhost:3306/db_name
  username: root
  password: root

# 文档配置
doc:
  fileOutputDir: ./
  # 支持参数：html/md/word
  fileType: html
  fileName: ""
  # 排除表名前缀
  ignorePrefix: 
    - test_
  # 排除表名后缀
  ignoreSuffix: []
  version: 1.0
  description: 数据库文档
```

3. 双击执行应用程序，会在当前目录输出相关的数据库文档。
