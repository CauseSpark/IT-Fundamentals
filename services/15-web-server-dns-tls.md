# Lab 15: Web Server, Internal DNS Name and TLS

**Track:** Services  **Time:** 75 min  **Needs:** web01 (10.99.30.30), dc01 (DNS), win11-01 or lnx01 as a client

## Objective

Publish a website at `https://web01.corp.lab.test`, with a DNS record in AD DNS and a certificate your clients trust because you created the certificate authority.

## Steps

1. **Install nginx** on `web01`:
   ```
   # apt install nginx
   # echo '<h1>web01 lab</h1>' > /var/www/html/index.html
   # systemctl enable --now nginx
   $ curl -s localhost
   ```
2. **DNS record.** On `dc01`:
   ```
   PS> Add-DnsServerResourceRecordA -ZoneName corp.lab.test -Name web01 -IPv4Address 10.99.30.30
   PS> Add-DnsServerResourceRecordCName -ZoneName corp.lab.test -Name www -HostNameAlias web01.corp.lab.test
   ```
   Test from the client: `nslookup web01.corp.lab.test` and `nslookup www.corp.lab.test`.
3. **Make a lab CA** (on `web01` or a safer admin host; keep the CA key off the web server in real life):
   ```
   $ mkdir -p ~/ca && cd ~/ca
   $ openssl genrsa -out lab-ca.key 4096
   $ openssl req -x509 -new -key lab-ca.key -sha256 -days 1825 -subj "/CN=Corp Lab Root CA" -out lab-ca.crt
   ```
4. **Create and sign the server certificate** with subject alternative names (browsers ignore the CN):
   ```
   $ openssl genrsa -out web01.key 2048
   $ cat > web01.cnf <<'EOF'
   [req]
   distinguished_name=dn
   req_extensions=v3
   prompt=no
   [dn]
   CN=web01.corp.lab.test
   [v3]
   subjectAltName=DNS:web01.corp.lab.test,DNS:www.corp.lab.test
   extendedKeyUsage=serverAuth
   EOF
   $ openssl req -new -key web01.key -config web01.cnf -out web01.csr
   $ openssl x509 -req -in web01.csr -CA lab-ca.crt -CAkey lab-ca.key -CAcreateserial -days 397 -sha256 -extfile web01.cnf -extensions v3 -out web01.crt
   $ openssl x509 -in web01.crt -noout -text | grep -A1 "Alternative"
   ```
5. **Configure nginx for TLS:**
   ```
   # install -m 644 web01.crt /etc/ssl/certs/web01.crt
   # install -m 600 -o root -g root web01.key /etc/ssl/private/web01.key   # nginx's master process reads it as root
   # cat > /etc/nginx/sites-available/web01 <<'EOF'
   server {
     listen 80;
     server_name web01.corp.lab.test www.corp.lab.test;
     return 301 https://web01.corp.lab.test$request_uri;
   }
   server {
     listen 443 ssl;
     server_name web01.corp.lab.test;
     ssl_certificate     /etc/ssl/certs/web01.crt;
     ssl_certificate_key /etc/ssl/private/web01.key;
     ssl_protocols TLSv1.2 TLSv1.3;
     add_header Strict-Transport-Security "max-age=31536000" always;
     root /var/www/html;
   }
   EOF
   # ln -sf /etc/nginx/sites-available/web01 /etc/nginx/sites-enabled/web01
   # rm -f /etc/nginx/sites-enabled/default
   # nginx -t && systemctl reload nginx
   ```
6. **Trust the CA on clients.**
   - Windows (domain): import `lab-ca.crt` into *Computer Configuration > Windows Settings > Security Settings > Public Key Policies > Trusted Root Certification Authorities* in a GPO. Run `gpupdate /force` on the client. For one machine: `Import-Certificate -FilePath .\lab-ca.crt -CertStoreLocation Cert:\LocalMachine\Root`.
   - Debian: copy to `/usr/local/share/ca-certificates/lab-ca.crt` and `# update-ca-certificates`.
7. **Firewall:** with Lab 03's default-deny, allow 80 and 443 to `web01` from VLAN 10/20 (the rule already exists), and nothing else.

## Verify

```
$ curl -v https://web01.corp.lab.test 2>&1 | grep -E "subject|issuer|expire|SSL certificate verify"
$ openssl s_client -connect web01.corp.lab.test:443 -servername web01.corp.lab.test </dev/null 2>/dev/null | openssl x509 -noout -dates -issuer
$ curl -sI http://web01.corp.lab.test | head -3        # 301 to https
```
A browser on a client that trusts the CA shows no warning. A client that does not trust it shows one.

## Break it

- Request it by IP (`https://10.99.30.30`). Why does the browser complain? (Name mismatch with SAN.)
- Make a cert with a 1-day lifetime, wait or set the client clock forward, and see the expired error.
- Capture the connection (Lab 04) before and after TLS and compare what is visible.

## Write-up

Explain the chain of trust you built (root CA -> server cert), what each file is (`.key` secret, `.csr` request, `.crt` public), and the renewal plan. A real certificate that expires unnoticed is a classic outage.
