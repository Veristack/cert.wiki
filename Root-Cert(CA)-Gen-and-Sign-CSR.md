## Generate Root Cert:
#### 1) Create a root key:

No Password:
```
openssl genrsa -out rootCA.key 2048
```

Password Protected:
```
openssl genrsa -des3 -out rootCA.key 2048
```

#### 2) Self sign this root cert.
```
openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem
```

## Sign the CSR

```
openssl x509 -req -in device.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out device.crt -days 500 -sha256
```