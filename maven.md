# 导入ssl证书

keytool -delete -alias myhr-maven -keystore "C:\Program Files\Java\jdk1.8.0_161\jre\lib\security\cacerts" -storepass changeit

keytool -import -keystore "C:\Program Files\Java\jdk1.8.0_161\lib\security\cacerts" -file  nexus.cer  -alias myhr-maven -storepass changeit