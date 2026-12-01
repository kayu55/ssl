## ssl sultan
````
cat /etc/xray/domain 2>/dev/null || cat /etc/domain 2>/dev/null || cat /usr/local/etc/xray/domain 2>/dev/null
cat /etc/haproxy/haproxy.cfg | grep -i "crt\|hap.pem"
s
````

````
systemctl stop nginx haproxy xray

~/.acme.sh/acme.sh --issue -d DOMAINMU --standalone --keylength ec-256 --force

cat ~/.acme.sh/DOMAINMU_ecc/fullchain.cer ~/.acme.sh/DOMAINMU_ecc/DOMAINMU.key > /etc/haproxy/hap.pem
chmod 600 /etc/haproxy/hap.pem

# Gawe juga gawe nginx / xray ben podo
cp ~/.acme.sh/DOMAINMU_ecc/fullchain.cer /etc/xray/xray.crt
cp ~/.acme.sh/DOMAINMU_ecc/DOMAINMU.key /etc/xray/xray.key

systemctl restart nginx haproxy xray
````

````
curl https://get.acme.sh | sh
source ~/.bashrc
~/.acme.sh/acme.sh --register-account -m admin@DOMAINMU --server letsencrypt
````
## status
````

haproxy -c -f /etc/haproxy/haproxy.cfg
ls -lh /etc/haproxy/hap.pem
systemctl status haproxy --no-pager
````

