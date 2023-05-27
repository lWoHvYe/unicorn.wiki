Welcome to the Unicorn wiki!


## 简介
项目使用Spring Boot + JPA + Spring Security，使用JpaSpecification来做动态查询，并定义查询注解（@Query.java）对常用的查询进行封装（QueryHelp.java）.

另在search模块中，有试着使用QueryDSL来做查询连表等，较传统JPA似乎灵活不少，但并未被大规模使用。故未再fundational module中使用.

项目当前基于Java 20构建，并整合Spring Boot 3+，待21 release后，会停留在此LTS几个版本