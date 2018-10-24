```
# 提取证书
keytool -list -rfc -keystore server.jks 
keytool -exportcert -rfc -keystore truststore.jks -file trust.cer -alias xxx

# 生成密钥
openssl rsa -in MYKEY.pem -pubout > MYKEY.pub
ssh-keygen -f MYKEY.pub -i -m PKCS8 

# 从p12文件中导出私钥
openssl pkcs12 -in key.p12 -out key.pem