**Date:** 02/10/2022

## Attendees

+ Puneet Behl
+ David Estes
+ Søren Berg Glasius
+ James Kleeh
+ Jason Schindler

## Agenda

+ Current Grails Development Activities
+ Open Discussion

### Current Development Activities

#### Puneet
+ Still working on the Grails CLI
  + The base is done.  There are some more features that I need to add
  + I'm currently writing tests
+ I have been merging a bunch of pull requests
+ I'm planning on doing a Grails 5.1.3 release soon
+ I released Grails Gradle Plugin 5.1.2
+ I moved the Grails Cache plugin from the Grails Plugins organization
  + I was reviewing the pull requests but had some issues with the functional tests

#### Søren
+ The team I'm working on is having some issues regarding this
  + https://github.com/grails/grails-core/issues/11318
  + Puneet: I believe I merged some PRs for that.  I think it will be resolved in the next release

### Open Discussion

#### Navigable Map Deprecation Warning
+ David: When you cast something to a Map, you get a NavigableMap and then when you use the getters you get the deprecation warning
+ Puneet: Can you submit an issue in grails-core and I can take a look at it right away

#### Hibernate Deprecated Criteria API
+ Jason: I started a discussion on the Hibernate GitHub org
  + https://github.com/hibernate/hibernate-orm/discussions/4795
+ *Team discussed gaps between the JPA Criteria and the Deprecated Criteria API and ideas on overcoming the gaps*
