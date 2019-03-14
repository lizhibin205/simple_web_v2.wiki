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

* logback.xml

usage
```
private final static Logger logger = LoggerFactory.getLogger(HealthCheckController.class); 
```