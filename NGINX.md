# NGINX
## NGINX install
[참고자료](https://docs.3rdeyesys.com/compute/ncloud_compute_lemp_nginx_install_setting_ubuntu_guide.html)로 설명을 대신

## NGINX SSL
1. 인증서 이동
  - key: `/root/ssl/nginx-ssl.key`
  - cet: `/root/ssl/nginx-ssl.crt`

2. config 수정
  - `/etc/nginx/conf.d/default.conf`
    - `$SERVER_NAME` 큰 영향 없다.
    - `$HOST_DOMAIN` http로 접속시 리다이렉트 할 호스트 도메인 주소
    - `$request_uri` http로 접속할 때, 하위 URI를 가지고 리턴으로 이동
```
server {
    listen	 80;
    server_name  $SERVER_NAME;
    return 301 https://$HOST_DOMAIN$request_uri;
}

server {
    listen	 443 ssl;
    server_name  $SERVER_NAME;

    ssl_certificate /root/ssl/nginx-ssl.crt;
    ssl_certificate_key /root/ssl/nginx-ssl.key;
}
```
3. restart
   - `systemctl restart nginx`

## NGINX proxy
1. config 수정
  - `/etc/nginx/conf.d/default.conf`
    - `location`에 `proxy_pass` 작성
    - `$PORT`서버 내부에 실행되는 포트입력
  - server 에서 listen 하는 포트는 당연 ACG나 방화벽을 열어주어야 한다
```
server {
    listen	 443 ssl;
    server_name  $SERVER_NAME;

    ssl_certificate /root/ssl/nginx-ssl.crt;
    ssl_certificate_key /root/ssl/nginx-ssl.key;

    location / {
        proxy_pass http://localhost:$PORT;
    }
}
```
### 참고자료
- install: https://docs.3rdeyesys.com/compute/ncloud_compute_lemp_nginx_install_setting_ubuntu_guide.html
- SSL: https://docs.3rdeyesys.com/compute/ncloud_compute_lemp_nginx_ssl_setting_ubuntu_guide.html
- proxy: https://hello-bryan.tistory.com/173
- proxy URI: https://www.lesstif.com/system-admin/nginx-http-https-force-redirect-to-ssl-113344694.html