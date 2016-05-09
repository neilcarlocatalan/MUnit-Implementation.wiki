Below is the values of the property variables that I set for testing, it is suggested to parametized this values and make one property file for production deployment. With this we will not affect the anything during live execution of the flows when deployed on production.

`ftp.host=localhost`


`ftp.port=22`


`ftp.user=sample_user_name`


`ftp.password=sample_password`


`ftp.path.inbound=/sampleMUnitTestInFolder`


`ftp.path.outbound=/sampleMUnitTestOutFolder`


`ftp.pattern=ftp-jsonResult.txt`


`db.driver=org.h2.Driver`


`db.url=jdbc:h2:mem:inMemorySampleDB;MODE=MySQL`


`db.user=`


`db.password=`


`jms.borker.url=vm://localhost`


`jms.queue=sample.queue`


`http.host=sampleAPIHostName.ms3.org`


`http.port=8085`


`http.path=samplePath`