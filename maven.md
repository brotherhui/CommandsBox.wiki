# 导入ssl证书

keytool -delete -alias myhr-maven -keystore "cacerts" -storepass changeit

keytool -import -keystore "cacerts" -file  nexus.cer  -alias myhr-maven -storepass changeit

As the maven repository re-deployed, then we need to update the certifications.(Please make sure you are running following commands under admin permission.)

1.	Remove current existing certification.

keytool -delete -alias mykey -keystore "C:\Program Files\Java\jdk1.8.0_144\jre\lib\security\cacerts"
keytool -delete -alias mykey -keystore "C:\Program Files (x86)\Java\jre1.8.0_144\lib\security\cacerts"

2.	Add new certification for all JDK and JRE(cause I don’t know which jdk or jre you are using.)

keytool -import -keystore "cacerts" -file artifactorysvcac2io.crt -alias myhr-maven
keytool -import -keystore "cacerts" -file artifactorysvcac2io.crt -alias myhr-maven
