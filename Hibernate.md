Hibernate framework simplifies the development of java application to interact with the database. Hibernate is an open source, lightweight, ORM (Object Relational Mapping) tool.

An ORM tool simplifies the data creation, data manipulation and data access. It is a programming technique that maps the object to the data stored in the database. (The ORM tool internally uses the JDBC API to interact with the database.)

Advantages of Hibernate Framework:
« Fast performance: The performance of hibernate framework is fast because cache is internally used in hibernate framework. There are two types of cache in hibernate framework first level cache and second level cache. First level cache is enabled bydefault.

« Database Independent query: HQL (Hibernate Query Language) is the object-oriented version of SQL. It generates the database independent queries. So you don't need to write database specific queries. Before Hibernate, If database is changed for the project, we need to change the SQL query as well that leads to the maintenance problem.

The Dialect describes the SQL behaviour of the JDBC driver and database to which the application is connecting.

> `hibernate.dialect` property makes Hibernate to generate the appropriate SQL statements for the chosen database.
>
> List employees = session.createQuery("FROM Employee").list();
>
> The HQL ("FROM Employee") gets converted to "SELECT * FROM EMPLOYEE" before hitting the MySQL database.

[`List of Hibernate SQL Dialects`](https://docs.jboss.org/hibernate/orm/3.5/api/org/hibernate/dialect/package-summary.html):

|SQL dialect compatible with RDBMS| org.hibernate.dialect.Dialect Subcalsses |
|:-- |:-- |
|HSQLDB (HyperSQL) | org.hibernate.dialect.HSQLDialect|
|DB2|org.hibernate.dialect.DB2Dialect|
|DB2/400|org.hibernate.dialect.DB2400Dialect|
|DB2/390|org.hibernate.dialect.DB2390Dialect|
| MySQL (prior to 5.x)|org.hibernate.dialect.MySQLDialect|
|MySQL with InnoDB|org.hibernate.dialect.MySQLInnoDBDialect|
|MySQL with MyISAM|org.hibernate.dialect.MySQLMyISAMDialect|
|Oracle (any version)|org.hibernate.dialect.OracleDialect|
|Oracle 9i/10g|org.hibernate.dialect.Oracle9Dialect|
|DerbyDialect 10|org.hibernate.dialect.DerbyDialect|
|Derby 10.5	| org.hibernate.dialect.DerbyTenFiveDialect|
| Derby 10.6 | org.hibernate.dialect.DerbyTenSixDialect|
| Derby 10.7 | org.hibernate.dialect.DerbyTenSevenDialect|

« Automatic table creation: Hibernate framework provides the facility to create the tables of the database automatically. So there is no need to create tables in the database manually.