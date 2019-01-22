
```nginx
ssl_prefer_server_ciphers on;
ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
```


### upgrade nginx
```
curl -OL http://nginx.org/download/nginx-1.15.8.tar.gz ; tar -xf nginx-1.15.8.tar.gz ; cd nginx-1.15.8 ;  ./configure --with-http_ssl_module ; make
```
copy the config "just in case"
```
cp -av /usr/local/nginx/conf/ ~/nginx_config
```
or 
`cp -av /etc/nginx/ ~/nginx_config`

install
```
sudo make install
```