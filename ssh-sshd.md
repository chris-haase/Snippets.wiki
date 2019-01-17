https://caniuse.com

Hardening of SSH daemon

edit the supported Ciphers in the etc/..../sshd_config

override/set the daemon/server's offer
```
# Ciphers to offer (stoc)
Ciphers aes128-ctr,aes192-ctr,aes256-ctr

# MAC to offer (stoc)
MACs hmac-sha1,umac-64@openssh.com,hmac-ripemd160
```


testing MAC
`ssh -vv -oMACs=hmac-md5 <IP Address>`

testing Ciphers
`ssh -vv -oCiphers=aes128-cbc,3des-cbc,blowfish-cbc <IP Address>`


Assuming any of the implementations are unsupported, the command will fail

```
Unable to negotiate with 45.79.133.84 port 22: no matching MAC found. Their offer: hmac-sha1,umac-64@openssh.com,hmac-ripemd160
```
