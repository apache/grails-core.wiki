| Plugin            | Upgraded?     |  Notes                    |
|-------------------|---------------|---------------------------|
| spring-security-* | Yes           | 3.0.0.M1 and above |
| audit-logging     | Yes           | 2.0.0-SNAPSHOT   |
| build-test-data   | Yes           | 3.0.0 |
| cache-headers     | Yes           | [Committed but not released](https://github.com/grails-plugins/grails-cache-headers/commit/6d5a41c486e5635650cf02eee84a6a559d10143f)                          |
| code-coverage     | No            | Replaced by [Gradle plugin](https://github.com/stevesaliman/gradle-cobertura-plugin)|
| codenarc          | No            | Replaced by [Gradle plugin](https://docs.gradle.org/current/userguide/codenarc_plugin.html)|
| cookie            | Yes           | Awaiting Release |
| cookie-session    | No            |                           |
| console           | Yes           | [Since 2.0.0](https://bintray.com/sheehan/grails-plugins/org.grails.plugins%3Aconsole/view)                           |
| constraints       | No            |  To be replaced by core plugin                         |
| export            | Yes           | Since 2.0.0-SNAPSHOT                          |
| excel-export      | Yes           | Since 2.0.0-SNAPSHOT                          |
| elastic search    | Yes            |[Committed but not released](https://github.com/noamt/elasticsearch-grails-plugin/commit/46811ca516b87366660a226e197789d004836d1e)                           |
| feeds    | Yes            |   Since 2.0.0-SNAPSHOT                        |
| filter-pane    | No            |                           |
| i18n-templates    | No            |                           |
| jms               | yes            | 2.0.0.M1 |
| jasper            | No            |                           |
| jodatime          | Yes        | Since 2.0.0-SNAPSHOT |
| oauth             | Yes           | [Pull Request Submitted](https://github.com/antony/grails-oauth-scribe/pull/48)              |
| rabbitmq-native   | Yes            | 3.2.0 |
| rendering         | Yes            | Since 2.0.0-SNAPSHOT                          |
| routing           | No            |                           |
| routing-jms       | No            |                           |
| activemq          | No            | Unclear if needed. The plugin doesn't do much other than register the `jmsConnectionFactory` bean and boot can do that automatically via `org.springframework.boot.autoconfigure.jms.activemq.ActiveMQConnectionFactoryConfiguration`. See [jms plugin docs](http://gpc.github.io/jms/snapshot/guide/jmsProvider.html#activeMqExample)                          |
| greenmail         | Yes           |  Since 2.0.0-SNAPSHOT                         |
| asynchronous-mail | Yes            |  [Awaiting Release](https://github.com/kefirfromperm/grails-asynchronous-mail/commit/7f339fa276d8496133c893c8e4a429534b0684ba)                         |
| fixtures          | Yes            | [Awaiting Release] (https://github.com/purple-raven/fixtures)                           |
| shiro             | Awaiting Release   | [Pull request](https://github.com/pledbrook/grails-shiro/pull/56)                    |
| twitter-bootstrap | Yes           | [Pull Request](https://github.com/groovydev/twitter-bootstrap-grails-plugin/pull/131)                          |
| remote-control    | No            |                           |
| mail              | Yes           | [Since 2.0.0.RC1](https://bintray.com/grails/plugins/org.grails.plugins%3Amail/view)         |
| csv               | Yes           | Since 1.0 |
| resources     | No            |                           |
| spring-websocket  | Yes           | [Since 2.0.0](https://bintray.com/zyro/maven/grails-spring-websocket/view)                          |
| webflow           | No |