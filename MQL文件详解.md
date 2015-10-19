### 1. 开始使用MQL

* 文件头描述

```xml
<!DOCTYPE mql PUBLIC "-//eason.xp.yu@gmail.com//DTD MONGODB QL Config 1.0//zh-CN" "http://7d9ju8.com1.z0.glb.clouddn.com/mongodb-mql.dtd">
```
声明引用DTD, 具体规则参见 [mongodb-mql.dtd](http://7d9ju8.com1.z0.glb.clouddn.com/mongodb-mql.dtd) <br/>
如有需求，可将DTD下载到本地

### 2. 文件结构

```xml
<mql>
```

根文件节点，MQL语句包含在该标签中

```xml 
<mapping> 
```

对象映射
* 将查询条件映射到mongodb collection column中
* 将查询结果映射到对象中 

例:
```xml
<mapping id="model" class="test.mongodborm.Model">
	<property column="_id" name="id" type="objectid"/>
	<property column="name" name="name" />
	<property column="time" name="time" value="0" />
</mapping>
```

* id: mapping 唯一标识，不可重复
* class: 对象类型
* [node]: property(类属性) <br/>
* [attr]: column(mongodb中对应的列), name(对象field名称), type=(mongodb中类型), value(默认值)

```xml
<select>
```

查询
* findOne (查询单条记录)
* find（查询多条列表）
* distinct（去重查询）

例:
```xml
<select id="query" collection="test_sample">
		<query class="java.util.Map">
			<property column="name" name="name" />
			<property column="status" operate="in">
				<list type="number">0,1</list>
			</property>
			<property column="time">
				<text>{"$gte":200,"$lte":300}</text>
			</property>
			<property column="childrens" operate="elemMatch" name="search_key">
				<value class="java.lang.String">
					<property column="name" value="${value}" />
				</value>
			</property>
		</query>
		<field mapping="model" />
		<order class="java.util.Map">
			<property column="time" value="desc" />
		</order>
	</select>
```

* id: 唯一标识，与(update,insert,delete...)不可重复。可与mapping重复
* collection: mongodb collection  
* [node]:query(查询)
* [node]:field(需要返回的mongodb column)
* [node]:order(排序)
* [node]:list(动态使用list中的内容)
* [node]:text(动态使用text中的内容, 必须为json类型)
* [node]:script(动态使用script中的内容, 根据占位符${xx}替换查询参数, 必须为json类型)

```xml
<update>
```

修改 
* update
* findAndModify

例:
```xml
<update id="update" collection="test_sample">
	<query class="test.mongodborm.Model$Child">
		<property column="name" name="name" ignoreNull="true" />
		<property column="time" operate="gte" value="0" type="number" />
		<property column="status" operate="in">
			<list type="number">0,1</list>
		</property>
	</query>
	<action class="java.util.Map">
		<property column="name" name="name" operate="set" />
		<property column="status" operate="set" />
	</action>
</update>
```

* id: 唯一标识(仅可与mapping重复)
* collection: mongodb collection
* [node]:query(更新条件)
* [node]:action(更新内容)
* [node]:field(findAndModify时返回该节点内容)

```xml
<insert>
```
插入
* insert
* insertBatch

例:
```xml
<insert id="insert" collection="test_sample">
	<document mapping="model" />
	<selectKey name="id" />
</insert>
```

* id:唯一标识
* collection:mongodb collection
* [node]:document(插入的文档)
* [node]:selectKey(插入文档后生成的_id回设到指定的属性中)

```xml
<delete>
```

删除
例:
```xml
<delete id="delete" collection="test_sample">
	<query class="java.util.Map">
		<property column="name" name="name" />
		<property column="time" operate="gte" value="0" type="number" />
		<property column="status" operate="in">
			<list type="number">0,1</list>
		</property>
	</query>
</delete>
```

* id:唯一标识
* collection: mongodb collection
* [node]:query(数据删除条件)



