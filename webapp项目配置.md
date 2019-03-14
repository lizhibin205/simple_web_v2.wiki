1. 配置文件

* application.properties

配置运行环境，数据库连接等，可参考[配置文档](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)

数据库配置
```
#datasource
spring.datasource.url=${BYTREES_MYSQL_URL}
spring.datasource.username=${BYTREES_MYSQL_USERNAME}
spring.datasource.password=${BYTREES_MYSQL_PASSWORD}
spring.jpa.show-sql=true
```

日志配置

spring-boot默认使用logback记录日志，并且已info级别输出到控制台
```
logging.level.root=INFO
logging.path="E:\\apps\\logs\\bytrees"
logging.file="bytrees.log"
logging.file.max-history=10
```

usage
```
private final static Logger logger = LoggerFactory.getLogger(HealthCheckController.class); 
```