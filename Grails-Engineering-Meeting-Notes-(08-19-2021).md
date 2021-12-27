**Date:** 08/19/2021

## Attendees

+ Puneet Behl
+ James Kleeh
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Open Discussion

## Current Development Activities

### Puneet
+ Focused on fixing the grails profile tests
+ Found an issue after updating to Micronaut 3
  + There is a class in Micronaut called AnnotationMetadata that is requiring the jakarta annotations
  + I was testing this with the RC, so I'll update to the GA and see if that fixes it
  + *James*: We didn't get any issues in RC related to this
+ A user reported an issue on Grails Core that the Grails Plugin Profile still includes the publish plugin that will need a release of 4.0.12 to fix
+ Once the profile tests are done I'll be focused on testing the Spring Security plugin
+ There are some issues I have moved onto the Grails project board on GitHub
  + https://github.com/orgs/grails/projects/1
+ There was a recent issue in grails-views about testing a GSON view using a unit test
  + https://github.com/grails/grails-views/issues/253
  + *Team discussed methods for testing views / controllers in this scenario*
