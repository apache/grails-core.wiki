**Date:** 02/04/2021

## Attendees

+ Puneet Behl
+ David Estes
+ Jason Schindler

## Agenda

+ Current Development Activities
+ JFrog Discontinuation of JCenter and Bintray
+ Open Discussion

### Current Development Activities

#### Puneet
+ We are talking about signing GitHub commits and think it would be a good idea for all core committers to sign their commits
  + **David**: That sounds like a good idea
  + **Puneet**: I'll send instructions in the committers channel for that
+ Fixing some bugs in Grails GSP and Grails Core
+ We have changed the way that MongoDB versions are expressed in Grails 5 so that they don't conflict with the GORM version
+ Our hope is to have Grails 5 GA available in February, but we need to see what is all involved given the JFrog situation.  That may take priority

### JFrog Discontinuation of JCenter and Bintray
+ https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/
+ **Jason**: We have a meeting with them in 3 and a half hours to figure out if this impacts repo.grails.org and what the full radius of this is
+ **David**: I think this will have a bigger impact on the community plugins
+ **Puneet**: I can see that for the next few days or weeks our priorities will change based on this
+ **David**: Hopefully, repo.grails.org would stay in place and we can move community plugins there
+ **David**: As it stands now, plugin contributors can no longer publish updates in 3 weeks and projects can no longer build after May 1st
+ **David**: I'm going to have to have a backup plan on our side
+ **Puneet**: After our meeting today, I'll share notes in the committers channel
