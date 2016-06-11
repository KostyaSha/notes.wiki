## Proxy docker TLS connection with `socat`
```
socat \
TCP4-LISTEN:2377,fork,reuseaddr \
\
SSL:192.168.99.100:2376,\
cert=/Users/kostyasha/.docker/machine/machines/default/cert.pem,\
cafile=/Users/koyasha/.docker/machine/machines/default/ca.pem,\
key=/Users/kostyasha/.docker/machine/machines/default/key.pem,\
method=TLS1.2,\
verify=0
```

## Proxy docker unix connection with `socat`
```
socat TCP4-LISTEN:2376,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```