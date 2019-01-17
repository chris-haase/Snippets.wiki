### troubleshoot client certificate negotiation
```nginx
openssl s_client -connect homasote.icetec.com:443 -prexit
```

### List ciphers for a host
```bash
ssh <user>@<server>  "openssl ciphers 'ALL:eNULL' | tr ':' '\n'"
```
```bash
openssl ciphers -v | awk '{print $2}' | sort | uniq
openssl ciphers -v | awk '{print $2}' | sort -u
openssl s_client -help 2>&1  > /dev/null | egrep "\-(ssl|tls)[^a-z]"
openssl ciphers -ssl3

```

### Check ciphers
```bash

server='example.com'
port=443

for v in ssl2 ssl3 tls1 tls1_1 tls1_2; do
 for c in $(openssl ciphers 'ALL:eNULL' | tr ':' ' '); do
   openssl s_client -connect $server:$port -cipher $c -$v < /dev/null > /dev/null 2>&1 

 # check exit code $?
 if [[ "$?" > 1]] ; then
  echo -e "$v:\t$c"
 fi

 done
done
```


https://www.owasp.org/index.php/TLS_Cipher_String_Cheat_Sheet