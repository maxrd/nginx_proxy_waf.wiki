Welcome to the nginx_proxy_waf wiki!

寫在前頭,waf 有可能會檔掉特定行為頁面,我是有針對HA 的頁面去做測試及修改會被檔的規則,如有特定頁面被檔請照說明檔去調整規則.
前言,大伙在做智能家庭,往往都是架服務,可能沒有考慮到服務架完後,會被惡意攻擊,所以需有 WAF 網站應用防火牆
但往往硬體式waf ,動則幾10萬-幾百萬不等,不是一舨人可支付的起,所以就有軟式 WAF
今天小弟,將 nginx_proxy mange 和 nginx modsecurity 包在一起做為後台化,一体設定
流的方向為 caddy 或 ngnix  > nginx waf > ha 8123
原本為  caddy 或 ngnix  > ha 8123
現在只要調整下就可以做到防護
這份是說明文件,含docker 如何制作
[docker waf](https://drive.google.com/file/d/1Q4fWmossBC3A-dSbYeeUgTigSFfbXSWW/view?usp=sharing)

另以下檔案是 整個包好 pve lxc
[pve 完整包](https://drive.google.com/file/d/1v1GVCkQ506aYJSxLu1W10vpMVI-XrlWQ/view?usp=sharing)

ubuntu
帳號:root
密碼：12345678
docker portainer http://ip:9800
帳號:admin
密碼：1qaz@WSX3edc
nginx proxy manage 
http://ip:8082
帳號:admin@example.com
密碼：changeme
新增ha 域名 
指到 ha ip 8123


caddy 指到 waf ip  reverse_proxy waf ip:8081

![4](https://user-images.githubusercontent.com/525434/232436502-2c468b11-56af-4972-a7eb-b8121f452595.jpg)


以下為ha 用, 請指到你目地ip port 
![1](https://user-images.githubusercontent.com/525434/232433960-dbec8c28-48e6-44a2-a2d3-0ab78c17ee08.jpg)

![2](https://user-images.githubusercontent.com/525434/232434023-f34e3e29-a984-4406-9913-fbda3802a316.jpg)

`modsecurity on;`
`modsecurity_rules_file /data/modsec/main.conf;`
`location /api {`
    `proxy_pass http://192.168.31.6:8123/api;`
    `proxy_http_version 1.1;`
    `proxy_set_header Upgrade $http_upgrade;`
    `proxy_set_header Connection "upgrade";`
`}`

advace 頁 請加入換成你ha ip

![3](https://user-images.githubusercontent.com/525434/232434067-4638b0e9-574d-4644-b39f-938985850c88.jpg)

頁面測試sqlinjection 注入sql 攻擊,如報出400 401 403 就代表成功阻檔

http://你的域名:port/lovelace/default_view?productid=123%20or%201=1

參考文獻
[https://learnku.com/articles/62414](https://learnku.com/articles/62414)

[https://www.nginx.com/blog/compiling-and-installing-modsecurity-for-open-source-nginx/](https://www.nginx.com/blog/compiling-and-installing-modsecurity-for-open-source-nginx/)


[https://nginxproxymanager.com/guide/#quick-setup](https://nginxproxymanager.com/guide/#quick-setup)



