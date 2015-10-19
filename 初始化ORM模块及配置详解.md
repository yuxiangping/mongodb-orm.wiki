### 1. XML初始化

```xml
<bean id="mongoTemplet" class="com.mongodb.client.MongoClientTemplet">
    <property name="factory">
        <bean class="com.mongodb.client.MongoORMFactoryBean">
            <property name="dataSource">
                <bean class="com.mongodb.client.MongoDataSource">
                    <property name="nodeList" value="127.0.0.1:27017" />
                    <property name="dbName" value="your db name" />
                    <property name="userName" value="user name" />
                    <property name="passWord" value="password" />
                    <!-- 可使用默认值 -->
                    <property name="connectionsPerHost" value="" />
                    <property name="threadsAllowedToBlock" value="" />
                    <property name="connectionTimeOut" value="" />
                    <property name="maxRetryTime" value="" />
                    <property name="socketTimeOut" value="" />
                </bean>
            </property>
            <property name="configLocations">
                <list>
			<value>classpath:mql/mongo-mql.xml</value>
		</list>
            </property>
        </bean>
    </property>
</bean>
```

### 2. JavaBean初始化

```java
    try {
      MongoORMFactoryBean factory = new MongoORMFactoryBean();

      MongoDataSource dataSource = new MongoDataSource();
      dataSource.setNodeList("127.0.0.1:27017");
      dataSource.setDbName("dbName");
      dataSource.setUserName("user");
      dataSource.setPassWord("password");
      dataSource.init();
      factory.setDataSource(dataSource);

      Resource resource =  new ClassPathResource("mongo-mql.xml");    
      factory.setConfigLocations(new Resource[]{resource});
      factory.init();   
      MongoClientTemplet templet = new MongoClientTemplet();
      templet.setFactory(factory);
      templet.init();
    } catch(Exception e) {
      e.printStackTrace();
    }
```

### 3. MongoDataSource配置详解

* nodeList

	节点列表：多个mongodb实例,使用','英文逗号分隔 <br/>
	例：192.168.0.100:27017,192.168.0.101:27017,192.168.0.102:27020

* dbName

	数据库实例名

* userName

	用户名

* passWord

	密码

* connectionsPerHost

	每个主机的连接数 默认10

* threadsAllowedToBlock

	线程队列数 默认5

* connectTimeout

	连接超时的毫秒数,0表示不超时 默认10000 

* maxRetryTime

	最大重连超时毫秒数,0表示不超时 默认10000

* socketTimeOut

	socket I/O读写超时,0表示不超时 默认60000