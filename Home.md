Welcome to the nginx_proxy_waf wiki!

前言,大伙在做智能家庭,往往都是架服務,並沒有考慮到服務架完後,會被惡意攻擊,所以需有 WAF 網站應用防火牆
但往往硬體式waf ,動則幾10萬-幾百萬不等,不是一舨人可支付的起,所以就有軟式 WAF
今天小弟,將 nginx_proxy mange 和 nginx modsecurity 包在一起做為後台化,一体設定
流的方向為 caddy 或 ngnix  > nginx waf > ha 8123
原本為  caddy 或 ngnix  > nginx waf > ha 8123
現在只要調整下就可以做到防護
這份是說明文件,含docker 如何制作
[說明文件](https://drive.google.com/file/d/1flgR6I0PHnLj3S8VIKd4n_ykpbmIhG44/view?usp=sharing)

另以下檔案是 整個包好 pve lxc
[pve 完整包](https://drive.google.com/file/d/1flgR6I0PHnLj3S8VIKd4n_ykpbmIhG44/view?usp=sharing)
docker portainer http://ip:9800
帳號:admin
密碼：1qaz@WSX3edc
nginx proxy manage 
http://ip:8082
帳號:admin@example.com
密碼：changeme
新增ha 域名 
指到 ha ip 8123

advace 頁 請加入換成你ha ip

`modsecurity on;`
`modsecurity_rules_file /data/modsec/main.conf;`

以下為ha 用, 請指到你目地ip port 


`location /api {`
    `proxy_pass http://192.168.31.6:8123/api;`
    `proxy_http_version 1.1;`
    `proxy_set_header Upgrade $http_upgrade;`
    `proxy_set_header Connection "upgrade";`
`}`

