# Lessons learned for applying TDD and using MUnit

* TDD lifecycle:
 
       * Add a test

       * Run all tests and see if the new test fails

       * Write some code

       * Run tests

       * Refactor code

       * Repeat

* TDD will force Mule developers to modularize flows.

* The first rule of thumb is that unit test must test the smallest piece of code; for Mule application, It is suggested to start a unit test from the most independent and smallest flow up to the most dependent and complex flow.

* By default, MUnit configurations is mock-inbounds="true" mock-connectors="true".

* It is suggested that unit test should not be dependent to external system. Thus, MUnit provides a mock definition component which is best to use for calling external systems(best to use for outbound transports/endpoint). Important note: we should not mock the flow-refs, we mock the flows or sub-flows it calls.

* In case you need to call a flow from the test suite that has inbound endpoints, you can use outbound connectors or Mule Client(best to use for http and jms); make sure to set MUnit configurations to false.

* In case you need to mimic some external system which makes your test much more close to reality, and it will give you the benefit not to right complex mock definition, it is best to make use of MUnit's Mock FTP Server and DB Server. For JMS you can make use of Embedded Message Broker.

* Some would argue that anything we do on JUnit for a Mule app can be done using MUnit and vice versa. I believe it is more of the preference and what you exactly needed to do. So make your choice! :)


* TODO: write about the parametized way of coding.

* As of the date of writing this, MUnit still have limitations. One worth mentioning, is when you are testing domain's shared resource. As of now there is no way in MUnit to shared resource. see this link: https://forums.mulesoft.com/questions/41788/shared-resources-from-domain-project-are-not-seen.html#answer-41815

* Another limitation is that when testing APIkit it seems MUnit 1.1.0 does not supports it, however MUnit 1.1.1 supports it.

* If I'm not mistaken, MUnit can be done using XML based or Java based programming. For Java based programming I think you need to extend or implement some Mule classes.