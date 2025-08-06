###  definition：A DATABASE is a collection of data stored in a format that can easily be accessed'数据库是一个以可轻易获取形式来存储的数据的集合
## <img width="981" height="461" alt="image" src="https://github.com/user-attachments/assets/732dbe50-7790-4b8c-bd0e-76044b48387d" />

### 有几种DBMS（Database Management System）被归于2大类：
relational & nonrelational(no sql)

#### relational database
- 在关系型数据库中，我们把数据存储在利用关系互相链接的表中，所以叫关系型数据库
- 每张表会存储一类特定对象的数据：比如顾客、产品、订单等
- SQL（Structured Query Language)即我们用来处理这些关系型DBMS的语言
  - 我们用SQL来查询或者修改数据
##### 目前有许多不同的关系型DBMS
- 其中比较通用的是MySQL、微软的SQL server、Oracle
- 每种DBMS的SQL语言风格略有不同，但基于标准sql语言大同小异

本堂课及其笔记会用MySQL，也就是世界上最受欢迎的开源数据库，所以大多数在本课程学到的SQL代码可以适应任何DBMS

#### nonrelational database（NoSQL）
非关系型DBMS无法读取SQL语言，她们有自己的读取语言，所以我们用SQL来处理关系型DBMS

