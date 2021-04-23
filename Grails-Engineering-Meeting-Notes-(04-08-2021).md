**Date:** 04/08/2021

## Attendees

+ Puneet Behl
+ James Kleeh
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Open Discussion

## Current Development Activities

### Puneet
+ The plugin publishing blog post is out
+ We have released Grails-GSP 4.0.3
+ Updated Grails Core to 4.0.10 today
+ When we moved from Travis to GitHub Actions we missed updating the version in the static website.  That should be fixed today
+ Would like to discuss an issue with Grails-GSP with the date format tag
  + Now that we include LocalDate, the default formatter will not work because there isn't time information
  + **Jason**: I believe that the ISO date format allows for only dates and only times
  + **James**: If the format is provided as part of new application configuration, the user should be able to update the format themselves for date or time information
+ A user reached out saying that grails-spring-security-cas doesn't work with Grails 4
  + I tried to add it to a Grails 4 application and it seems to work
+ We missed a few dependencies moving from Bintray. I'm looking into those today
