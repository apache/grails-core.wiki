# Grails Roadmap

## Grails 3.1

New feature planned include:

* More flexible profile repository support
  * multiple repositories
  * custom repositories
  * altering current repo
* REST Improvements
  * REST profile
  * JSON builder views
  * Renderer convention
  * Removal of `org.json` and `GSon` to unify around `JsonBuilder` 
  * Namespaced marshallers
  * UrlMappings for members and collections 
* AngularJS / SPA framework support
  * AngularJS profile
* Hibernate 5 Support in GORM
* MongoDB 3.0 Driver Support in GORM
* Split Converters Plugin into separate external plugin
* Split Filters Plugin into separate external


## Grails 3.2

* Non-blocking, lightweight, lower memory Netty profile
* Support for controllers, REST, persistence and SPA from previous release
* Non-blocking GORM
   * MongoDB 3.0 Async driver support
   * Postgres Async support
   * Lightweight GORM-SQL abstraction

## Grails 3.3

* Hadoop YARN profile
* GORM for HBase
* GORM for Cassandra