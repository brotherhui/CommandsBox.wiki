```
# 提取证书
keytool -list -rfc -keystore server.jks 
keytool -exportcert -rfc -keystore truststore.jks -file trust.cer -alias xxx