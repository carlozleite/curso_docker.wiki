**===== Proxy no linux =====**

`http_proxy='USER:SENHA@http://proxylatam.indra.es:8080'`
`https_proxy='USER:SENHA@http://proxylatam.indra.es:8080'`
`ftp_proxy='USER:SENHA@http://proxylatam.indra.es:8080'`

`export http_proxy https_proxy ftp_proxy`

`vi .bash_profile`


**===== PROXY DOCKER =====**

**(1) Create a systemd drop-in directory:**

`mkdir /etc/systemd/system/docker.service.d`

**(2) Add proxy in /etc/systemd/system/docker.service.d/http-proxy.conf file:**

`[Service]`

`Environment="HTTP_PROXY=USER:SENHA@http://proxylatam.indra.es:8080"`
`Environment="HTTPS_PROXY=USER:SENHA@http://proxylatam.indra.es:8080"`
`Environment="NO_PROXY=USER:SENHA@http://proxylatam.indra.es:8080"`

**(3) Flush changes:**

`systemctl daemon-reload`

**(4) Restart Docker:**

`systemctl restart docker`