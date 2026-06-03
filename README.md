# Laboratorium 12

## Tworzenie sieci mostkowej lab12net

Komenda:
```bash
docker network create --driver bridge lab12net
```

Wynik:
```bash
7a1a13dc031f97ecd10e99155e53e5855befd69b003f6f12fd0bbaf540f5c88c
```

Sprawdzenie

Komenda:
```bash
docker network ls
```

Wynik:
```bash
NETWORK ID     NAME       DRIVER    SCOPE
ae0318f2d223   bridge     bridge    local
7d2766bc787a   host       host      local
7a1a13dc031f   lab12net   bridge    local
d17f1c92cbcf   none       null      local
640dc256df49   skynett    bridge    local
```

## Uruchomienie kontenerów Nginx

Uruchomienie serwerów w tle w trybie readonly.

```bash
docker run -d --name web1 \
  --network=lab12net \
  --mount type=bind,source=$HOME/lab12/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab12/web1,target=/var/log/nginx \
  -p 8081:80 nginx:latest

ca8a94b19b539f385b859822baf28607dc6a30888c17039967327fd99c78a56f

docker run -d --name web2 \
  --network=lab12net \
  --mount type=bind,source=$HOME/lab12/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab12/web2,target=/var/log/nginx \
  -p 8082:80 nginx:latest

107529edd38b85264fbd101504d23bbe4622d4d50e54b8b074e76c5e1acbc578

docker run -d --name web3 \
  --network=lab12net \
  --mount type=bind,source=$HOME/lab12/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab12/web3,target=/var/log/nginx \
  -p 8083:80 nginx:latest

caf91675fad40f714334865cbccb0417805ea5d2f2bc382ab5efb6ca60632153
```

## Weryfikacja działania (inspect)

Komenda:
```bash
docker network inspect lab12net | jq '.[].Containers'
```

Wynik:
```bash
{
  "107529edd38b85264fbd101504d23bbe4622d4d50e54b8b074e76c5e1acbc578": {
    "Name": "web2",
    "EndpointID": "d836bdd2cc88f495ee8ec7fed6f68625b3c761d46d5756b34030b369c7647364",
    "MacAddress": "8a:08:57:84:4b:7f",
    "IPv4Address": "172.19.0.3/16",
    "IPv6Address": ""
  },
  "ca8a94b19b539f385b859822baf28607dc6a30888c17039967327fd99c78a56f": {
    "Name": "web1",
    "EndpointID": "4b8f0c286cb76a50a684ce2883a290c1b07f7bbadda0b637944f5a3f7a7416e2",
    "MacAddress": "92:49:cd:8d:2c:51",
    "IPv4Address": "172.19.0.2/16",
    "IPv6Address": ""
  },
  "caf91675fad40f714334865cbccb0417805ea5d2f2bc382ab5efb6ca60632153": {
    "Name": "web3",
    "EndpointID": "09a4d06e96a71bb48afc35c030eb1c3f8e40da7c72e96217acb70ba3d084a7ae",
    "MacAddress": "82:05:cc:d1:34:73",
    "IPv4Address": "172.19.0.4/16",
    "IPv6Address": ""
  }
}
```

## Weryfikacja podłączenia wolumenów

```bash
docker container inspect web1 | jq '.[].Mounts'
```

```bash
[
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/html",
    "Destination": "/usr/share/nginx/html",
    "Mode": "",
    "RW": false,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/web1",
    "Destination": "/var/log/nginx",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```

```bash
docker container inspect web2 | jq '.[].Mounts'
```

```bash
[
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/html",
    "Destination": "/usr/share/nginx/html",
    "Mode": "",
    "RW": false,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/web2",
    "Destination": "/var/log/nginx",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```

```bash
docker container inspect web3 | jq '.[].Mounts'
```

```bash
[
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/html",
    "Destination": "/usr/share/nginx/html",
    "Mode": "",
    "RW": false,
    "Propagation": "rprivate"
  },
  {
    "Type": "bind",
    "Source": "/home/maksr/lab12/web3",
    "Destination": "/var/log/nginx",
    "Mode": "",
    "RW": true,
    "Propagation": "rprivate"
  }
]
```

## Testy połączeń z zewnątrz i zapisywanie logów

Komenda:
```bash
curl http://localhost:8081
```

Wynik:
```bash
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium 12</h1>
    <p>Maksymilian Rachubik</p>
</body>
</html>
```

Komenda:
```bash
curl http://localhost:8082
```

Wynik:
```bash
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium 12</h1>
    <p>Maksymilian Rachubik</p>
</body>
</html>
```

Komenda:
```bash
curl http://localhost:8083
```

Wynik:
```bash
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium 12</h1>
    <p>Maksymilian Rachubik</p>
</body>
</html>
```


## Logi dostępowe serwera Nginx

Komenda:
```bash
cat ~/lab12/web1/access.log
```

Wynik:
```bash
172.19.0.1 - - [03/Jun/2026:20:40:43 +0000] "GET / HTTP/1.1" 200 156 "-" "curl/8.5.0" "-"
172.19.0.1 - - [03/Jun/2026:20:41:09 +0000] "GET / HTTP/1.1" 200 156 "-" "curl/8.5.0" "-"
```