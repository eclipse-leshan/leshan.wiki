To use RPK or X509 certificate with Leshan demos your need to provide credentials files :lock:.  
This page aims to share information about how generate such files.

## RPK  :key:
### Using OpenSSL
Create EC keys in pem format:
```
openssl ecparam -out keys.pem -name prime256v1 -genkey 
```
Convert private Key to PKCS#8 format (DER encoding)  :
```
openssl pkcs8 -topk8 -inform PEM -outform DER -in keys.pem -out cprik.der -nocrypt
```
Output public key portion in DER format (DER encoding) :
```
openssl ec -in keys.pem -pubout -outform DER -out cpubk.der
```

## X509   :scroll:
(Not yet available)


