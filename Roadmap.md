# Grails Roadmap

## Grails 3.2 (Q3 2016)

* Profile Refinements
* REST Refinements
* AngularJS Improvements
  * Angular Static Scaffolding
* GORM 6
  * RxGORM (GORM for RxJava)
  * RxGORM for REST
  * RxGORM for MongoDB Rx driver support
  * GORM Multiple Data Sources (all implementations)
  * GORM Multi Tenancy

## Grails 3.3 (Q2 2017)

The general roadmap for 3.3, note that some of these features will be released earlier as plugins for all version of Grails 3.x:

* AngularJS 2.0 Support
* Non-blocking, lightweight, lower memory Netty profile
* Support for controllers, REST, persistence and Angular from previous release in the Netty profile
* RxGORM for SQL (initial Postgres Async, RxJDBC support)
* New Testing API based on Traits
* GORM 6.1 - Useful GORM Services (TransactionService, TenantService, SessionService, ConnectionService), AST Transformations (`@WithTenant`, `@WithSession`, `@Transactional`), Improvements to Mapping DSL 

## Grails 3.4

* Hadoop YARN profile
* GORM for HBase