# 背景介绍
Seata作为一款优秀的分布式事务解决方案，Seata也支持很多注册中心和配置中心，但目前Seata还不支持cse，对应的[PR]（https://github.com/seata/seata/pull/4513）已经提交到Seata社区，也可以通过源码构建[Seata源码](https://github.com/zhaozw/seata/tree/servicecomb6)体验一下[demo](https://github.com/zhaozw/spring-cloud-huawei-samples/tree/seata/seata).
# demo设计
demo还是继续按照gateway consumer provider的架构，provider有3个，1调用2,3，正常调用和触发回滚，3中触发异常，让1,2回滚。
场景介绍，consumer通过producer-order下订单，producer-order通过producer-stock减库存，producer-order通过producer-user更新用户余额，
# 开发过程
增加Seata依赖
```
      </dependency>
            <dependency>
                <groupId>io.seata</groupId>
                <artifactId>seata-spring-boot-starter</artifactId>
                <version>${seata.version}</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba</groupId>
                <artifactId>druid-spring-boot-starter</artifactId>
                <version>${druid-spring-boot-starter.version}</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba.cloud</groupId>
                <artifactId>spring-cloud-starter-alibaba-seata</artifactId>
                <version>${seata-alibaba-starter.version}</version>
            </dependency>
```
增加mysql和mybatis依赖
```
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <version>${mysql.version}</version>
            </dependency>
            <dependency>
                <groupId>org.mybatis.spring.boot</groupId>
                <artifactId>mybatis-spring-boot-starter</artifactId>
                <version>${mybatis.spring.boot.version}</version>
                <exclusions>
                    <exclusion>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-starter</artifactId>
                    </exclusion>
                </exclusions>
            </dependency>
```
# 运行效果
也可以返回一个大对象，包含相关数据，一个是before的一个是after的，正常的情况下是有变化的，异常的情况下是没有变化的，从而