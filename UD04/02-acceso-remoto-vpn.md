# Práctica 2 (v2) · Pasarela de acceso con OpenVPN y Easy-RSA

## Preparación de Virtualbox

1. Añadir a los adaptadores de Red Interna:
   - dmz-vpn (net-externa y net-lan)
   - srv-hmi (net-lan)
   - srv-ca (net-lan)
   - cliente (net-externa)
2. Arrancar las MV y comprobar la hora en cada una (si está desfasada, los certificados darán error):

**srv-ca**

```console
srv-ca@srv-ca:~$ date
vie 27 nov 2026 17:37:43 UTC
srv-ca@srv-ca:~$
```

**srv-hmi**

```console
srv-hmi@srv-hmi:~$ date
Fri Nov 27 17:37:46 UTC 2026
srv-hmi@srv-hmi:~$
```

**dmz-vpn**

```console
dmz-vpn@dmz-vpn:~$ date
Fri Nov 27 17:37:47 UTC 2026
dmz-vpn@dmz-vpn:~$
```

**cliente**

```console
cliente@cliente:~$ date
vie 27 nov 2026 17:37:49 UTC
cliente@cliente:~$
```

---

## Paso 1 – Direcciones IP

- En DMZ-VPN:

```console
root@dmz-vpn:~# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100 fd00::a00:27ff:fe0a:2392/64 fe80::a00:27ff:fe0a:2392/64
enp0s8           UP             10.0.20.1/24
enp0s9           UP             203.0.113.10/24
root@dmz-vpn:~#
```

- En SRV_HMI:

```console
root@srv-hmi:~# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.20.20/24 fe80::a00:27ff:fe6a:177b/64
root@srv-hmi:~#
```

- En SRV-CA:

```console
srv-ca@srv-ca:~$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.20.30/24
srv-ca@srv-ca:~$
```

- En el cliente:

```console
cliente@cliente:~$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             203.0.113.50/24
cliente@cliente:~$
```

Comprobar la conectividad de cada red:

- [cliente] ¿llega a la pasarela por net-externa?

```console
cliente@cliente:~$ ping -c 2 203.0.113.10
PING 203.0.113.10 (203.0.113.10) 56(84) bytes of data.
64 bytes from 203.0.113.10: icmp_seq=1 ttl=64 time=1.87 ms
64 bytes from 203.0.113.10: icmp_seq=2 ttl=64 time=1.22 ms

--- 203.0.113.10 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 1.219/1.546/1.873/0.327 ms
cliente@cliente:~$
```

- [dmz-vpn] ¿llega al HMI por net-lan?

```console
root@dmz-vpn:~# ping -c 2 10.0.20.20
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=64 time=1.15 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=64 time=1.38 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 1.145/1.262/1.379/0.117 ms
root@dmz-vpn:~#
```

---

## Paso 2 – Entrega 0: prueba sin VPN

1. En VirtualBox, desmarcar "Cable conectado" en el adaptador de gestión de todas las VM

```console
cliente@cliente:~$ ping -c 2 10.0.20.20
ping: connect: Network is unreachable
cliente@cliente:~$
cliente@cliente:~$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           DOWN           203.0.113.50/24
cliente@cliente:~$
```

---

## Paso 3 – Instalar software y generar peticiones

### SRV-CA

```console
srv-ca@srv-ca:~$ sudo apt update
Obj:1 http://security.ubuntu.com/ubuntu resolute-security InRelease
Obj:2 http://es.archive.ubuntu.com/ubuntu resolute InRelease
Obj:3 http://es.archive.ubuntu.com/ubuntu resolute-updates InRelease
```

- Instalar Easy-RSA:

```console
root@srv-ca:/home/srv-ca# apt install -y easy-rsa
Instalando:
  easy-rsa

Instalando dependencias:
  libccid  libeac3  libpcsclite1  opensc  opensc-pkcs11  pcscd

Paquetes sugeridos:
```

- Crear la carpeta de trabajo de la CA:

```console
root@srv-ca:/home/srv-ca# make-cadir ~/easy-rsa-ca
```

- Entrar y comprobar si es 3.1 o superior:

```console
root@srv-ca:/home/srv-ca# make-cadir ~/easy-rsa-ca
root@srv-ca:/home/srv-ca# cd ~/easy-rsa-ca
root@srv-ca:~/easy-rsa-ca# ./easyrsa version
EasyRSA Version Information
Version:     3.2.5
Generated:   Sat Dec 13 07:46:19 CST 2025
SSL Lib:     OpenSSL 3.5.5 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)
Git Commit:  6dc6b9c606d43785064dd790f8df38655a6918ff
Source Repo: https://github.com/OpenVPN/easy-rsa
root@srv-ca:~/easy-rsa-ca#
```

- Crear pki/ (solo una vez, borrar la anterior)

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa init-pki

Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /root/easy-rsa-ca/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /root/easy-rsa-ca/vars
```

- Crear la ca.key (con contraseña) y ca.crt; CN: Torrent S.L. VPN CA:

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa build-ca
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

Enter New CA Key Passphrase:

Confirm New CA Key Passphrase:
....+.....+...+.+..+...+.....+.+..............+.+++++++++++
..+.+++++++++++++++++++++++++++++++++++++++*....+.......+...
(líneas de progreso de la generación de la clave)
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [Easy-RSA CA]:
```

### DMZ-VPN

```console
root@dmz-vpn:/home/dmz-vpn# apt update
Hit:1 http://es.archive.ubuntu.com/ubuntu resolute InRelease
Get:2 http://es.archive.ubuntu.com/ubuntu resolute-updates InRelease
Get:3 http://security.ubuntu.com/ubuntu resolute-security InRelease
```

- Instalar todo lo que se usará:

```console
root@dmz-vpn:/home/dmz-vpn# sudo apt install -y easy-rsa openvpn nftables
nftables is already the newest version (1.1.6-1).
nftables set to manually installed.
Installing:

Installing dependencies:
  libccid  libeac3  libpcsclite1  libpkcs11-helper1t64  opensc  opensc-pkcs11  pcscd

Suggested packages:
  pcmciautils  openvpn-systemd-resolved
```

- Crear la carpeta de trabajo de Easy-RSA:

```console
root@dmz-vpn:/home/dmz-vpn# make-cadir ~/easy-rsa
```

- Entrar y crear su pki/ local (no es una CA)

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa init-pki

WARNING!!!

You are about to remove the EASYRSA_PKI at:
* /root/easy-rsa-ca/pki

and initialize a fresh PKI here.

Type the word 'yes' to continue, or any other input to abort.
  Confirm removal: yes

Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /root/easy-rsa-ca/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /root/easy-rsa-ca/vars
```

- Generar clave y petición; CN: vpn.torrent.local

```console
root@dmz-vpn:~/easy-rsa# ./easyrsa gen-req vpn-gw nopass
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa/vars
..+.+............+.+...+.....+....+........+..........+.....+.......
(líneas de progreso de la generación de la clave)
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [vpn-gw]:vpn.torrent.local

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /root/easy-rsa/pki/reqs/vpn-gw.req
* key: /root/easy-rsa/pki/private/vpn-gw.key

root@dmz-vpn:~/easy-rsa#
```

- Asegurarse de que existe la carpeta:

```console
root@dmz-vpn:~/easy-rsa# cd /etc/openvpn/server 2>/dev/null || sudo mkdir -p /etc/openvpn/server
root@dmz-vpn:/etc/openvpn/server#
```

- Clave compartida del canal de control:

```console
root@dmz-vpn:~/easy-rsa# sudo openvpn --genkey secret /etc/openvpn/server/ta.key
root@dmz-vpn:~/easy-rsa#
```

- Solo root puede leerla:

```console
root@dmz-vpn:~/easy-rsa# sudo chmod 600 /etc/openvpn/server/ta.key
root@dmz-vpn:~/easy-rsa#
```

### CLIENTE

```console
cliente@cliente:~$ sudo apt update
[sudo: authenticate] Password:
Ign:1 http://es.archive.ubuntu.com/ubuntu resolute InRelease
Ign:2 http://security.ubuntu.com/ubuntu resolute-security InRelease
```

- Instalar Easy-RSA y OpenVPN:

```console
root@cliente:/home/cliente# apt install -y easy-rsa openvpn
Instalando:
  easy-rsa  openvpn

Instalando dependencias:
  libccid  libeac3  libpcsclite1  libpkcs11-helper1t64  opensc  opensc-pkcs11  pcscd

Paquetes sugeridos:
  pcmciautils  openvpn-systemd-resolved

Resumen:
  Actualizando: 0, Instalando: 9, Eliminando: 0, no actualizando: 53
```

- Crear la carpeta de trabajo y entrar en ella:

```console
root@cliente:/home/cliente# make-cadir ~/easy-rsa
root@cliente:/home/cliente# cd ~/easy-rsa
root@cliente:~/easy-rsa#
```

- Crear su pki/ local:

```console
root@cliente:~/easy-rsa# ./easyrsa init-pki

Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /root/easy-rsa/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /root/easy-rsa/vars

root@cliente:~/easy-rsa#
```

- Generar la clave y petición; CN: tecnico01

```console
root@cliente:~/easy-rsa# ./easyrsa gen-req tecnico01 nopass
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa/vars
.+............+.+..+.......+.....+....+..+...+...+.+...........+....
(líneas de progreso de la generación de la clave)
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [tecnico01]:tecnico01

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /root/easy-rsa/pki/reqs/tecnico01.req
* key: /root/easy-rsa/pki/private/tecnico01.key

root@cliente:~/easy-rsa#
```

---

## Paso 4 – Llevar las peticiones a srv-ca y firmar

- Copiar las peticiones a srv-ca (con la gestión conectada):
  - DMZ-VPN:

```console
root@dmz-vpn:/home/dmz-vpn# scp ~/easy-rsa/pki/reqs/vpn-gw.req srv-ca@10.0.20.30:/tmp/
The authenticity of host '10.0.20.30 (10.0.20.30)' can't be established.
ED25519 key fingerprint is: SHA256:IYzee5I9cPL/iWovbE+/9ZsEUksHDK2SWDLiHolft68
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.20.30' (ED25519) to the list of known hosts.
srv-ca@10.0.20.30's password:
vpn-gw.req
root@dmz-vpn:/home/dmz-vpn#
```

  - Cliente:

Con Python, que ya viene instalado en Ubuntu y Debian, se envía una carpeta por HTTP desde la máquina que tiene el fichero, y la otra máquina lo descarga con wget. Como el cliente y srv-ca no se ven, el fichero hace dos saltos: cliente → dmz-vpn → srv-ca.

**Cliente => DMZ-VPN**

```console
root@cliente:~/vpn-torrent# mkdir -p ~/enviar
root@cliente:~/vpn-torrent# cp ~/easy-rsa/pki/reqs/tecnico01.req ~/enviar/
root@cliente:~/vpn-torrent# cd ~/enviar
root@cliente:~/enviar# python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...

203.0.113.10 - - [02/Dec/2026 14:13:24] "GET /tecnico01.req HTTP/1.1" 200 -
```

```console
root@dmz-vpn:/etc/openvpn/server# wget http://203.0.113.50:8000/tecnico01.req
--2026-12-03 10:13:36--  http://203.0.113.50:8000/tecnico01.req
Connecting to 203.0.113.50:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 891 [application/octet-stream]
Saving to: 'tecnico01.req'

tecnico01.req                  100%[=====================>]

2026-12-03 10:13:37 (127 KB/s) - 'tecnico01.req' saved [891/891]
```

**DMZ-VPN => SRV-CA**

```console
root@dmz-vpn:/etc/openvpn/server# python3 -m http.server 8000 --bind 10.0.20.1
Serving HTTP on 10.0.20.1 port 8000 (http://10.0.20.1:8000/) ...
10.0.20.30 - - [03/Dec/2026 10:15:13] "GET /tecnico01.req HTTP/1.1" 200 -
^C
Keyboard interrupt received, exiting.
```

```console
root@srv-ca:~/easy-rsa-ca# wget http://10.0.20.1:8000/tecnico01.req -O /tmp/tecnico01.req
--2026-12-13 03:24:22--  http://10.0.20.1:8000/tecnico01.req
Connecting to 10.0.20.1:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 891 [application/octet-stream]
Saving to: '/tmp/tecnico01.req'

/tmp/tecnico01.req             100%[=====================>]

2026-12-13 03:24:22 (112 MB/s) - '/tmp/tecnico01.req' saved [891/891]

root@srv-ca:~/easy-rsa-ca# ls -l /tmp/tecnico01.req
-rw-r--r-- 1 root root 891 Dec  2 14:08 /tmp/tecnico01.req
```

**Firma en srv-ca:**

- Entrar en la carpeta de la CA:

```console
root@srv-ca:/home/srv-ca# cd ~/easy-rsa-ca
```

- Registrar la petición de la pasarela:

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa import-req /tmp/vpn-gw.req vpn-gw
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

Notice
------
Request successfully imported with short-name: vpn-gw
This request is now ready to be signed.
```

- Firmar como servidor (ServerAuth):

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa --subject-alt-name="DNS:vpn.torrent.local.IP:203.0.113.10" sign-req server vpn-gw
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Please check over the details shown below for accuracy. Note that this request
has not been cryptographically verified. Please be sure it came from a trusted
source or that you have verified the request checksum with the sender.
You are about to sign the following certificate:

  Requested CN:     'vpn.torrent.local'
  Requested type:   'server'
  Valid for:        '825' days


subject=
    commonName                = vpn.torrent.local

          X509v3 Subject Alternative Name:
              DNS:vpn.torrent.local.IP:203.0.113.10

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /root/easy-rsa-ca/pki/d1204928/temp.00
Enter pass phrase for /root/easy-rsa-ca/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'vpn.torrent.local'
Certificate is to be certified until Mar  5 18:46:20 2029 GMT (825 days)

Write out database with 1 new entries
Database updated

WARNING
=======
INCOMPLETE Inline file created:
* /root/easy-rsa-ca/pki/inline/vpn-gw.inline


Notice
------
Certificate created at:
* /root/easy-rsa-ca/pki/issued/vpn-gw.crt

root@srv-ca:~/easy-rsa-ca#
```

- Registrar la petición del técnico:

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa import-req /tmp/tecnico01.req tecnico01
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

Notice
------
Request successfully imported with short-name: tecnico01
This request is now ready to be signed.

root@srv-ca:~/easy-rsa-ca#
```

- Firmar como cliente (clientAuth):

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa sign-req client tecnico01
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Please check over the details shown below for accuracy. Note that this request
has not been cryptographically verified. Please be sure it came from a trusted
source or that you have verified the request checksum with the sender.
You are about to sign the following certificate:

  Requested CN:     'tecnico01'
  Requested type:   'client'
  Valid for:        '825' days


subject=
    commonName                = tecnico01

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /root/easy-rsa-ca/pki/c4a8e5f9/temp.00
Enter pass phrase for /root/easy-rsa-ca/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'tecnico01'
Certificate is to be certified until Mar  5 18:49:53 2029 GMT (825 days)

Write out database with 1 new entries
Database updated

WARNING
=======
INCOMPLETE Inline file created:
* /root/easy-rsa-ca/pki/inline/tecnico01.inline


Notice
------
Certificate created at:
* /root/easy-rsa-ca/pki/issued/tecnico01.crt

root@srv-ca:~/easy-rsa-ca#
```

- Generar la lista de revocación inicial:

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa gen-crl
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Using configuration from /root/easy-rsa-ca/pki/b0b1f151/temp.00
Enter pass phrase for /root/easy-rsa-ca/pki/private/ca.key:

Notice
------
An updated CRL DER copy has been created:
* /root/easy-rsa-ca/pki/crl.der

An updated CRL has been created:
* /root/easy-rsa-ca/pki/crl.pem

IMPORTANT: When the CRL expires, an OpenVPN Server which uses a
CRL will reject ALL new connections, until the CRL is replaced.

root@srv-ca:~/easy-rsa-ca#
```

**Comprobaciones y capturas de la Entrega 1:**

- Validar el cert de la pasarela contra la CA y el técnico:

```console
root@srv-ca:~/easy-rsa-ca# openssl verify -CAfile pki/ca.crt pki/issued/vpn-gw.crt
pki/issued/vpn-gw.crt: OK
root@srv-ca:~/easy-rsa-ca# openssl verify -CAfile pki/ca.crt pki/issued/tecnico01.crt
pki/issued/tecnico01.crt: OK
root@srv-ca:~/easy-rsa-ca#
```

- Mostrar serverAuth y la IP:

```console
root@srv-ca:~/easy-rsa-ca# openssl x509 -in pki/issued/vpn-gw.crt -noout -ext extendedKeyUsage,subjectAltName
X509v3 Extended Key Usage:
    TLS Web Server Authentication
X509v3 Subject Alternative Name:
    DNS:vpn.torrent.local.IP:203.0.113.10
root@srv-ca:~/easy-rsa-ca#
```

- Mostrar clientAuth:

```console
root@srv-ca:~/easy-rsa-ca# openssl x509 -in pki/issued/tecnico01.crt -noout -ext extendedKeyUsage
X509v3 Extended Key Usage:
    TLS Web Client Authentication
root@srv-ca:~/easy-rsa-ca#
```

- Extensiones que aplica el papel server:

```console
root@srv-ca:~/easy-rsa-ca# cat x509-types/server
# X509 extensions for a server

basicConstraints = CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
extendedKeyUsage = serverAuth
keyUsage = digitalSignature,keyEncipherment
root@srv-ca:~/easy-rsa-ca#
```

- Extensiones que aplica el papel client:

```console
root@srv-ca:~/easy-rsa-ca# cat x509-types/client
# X509 extensions for a client

basicConstraints = CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
extendedKeyUsage = clientAuth
keyUsage = digitalSignature
root@srv-ca:~/easy-rsa-ca#
```

- Registro de emitidos (dos líneas con V)

```console
root@srv-ca:~/easy-rsa-ca# cat pki/index.txt
V       290305184620Z           A3271D5D405FCA93EDBBC8ECD2BAEE64        unknown /CN=vpn.torrent.local
V       290305184953Z           06FF60474E9796CA4DF85707AFFFC553        unknown /CN=tecnico01
root@srv-ca:~/easy-rsa-ca#
```

- Fecha de caducidad de la CRL:

```console
root@srv-ca:~/easy-rsa-ca# openssl crl -in pki/crl.pem -noout -nextupdate
nextUpdate=May 30 18:51:35 2027 GMT
root@srv-ca:~/easy-rsa-ca#
```

- Pruebas finales:

```bash
openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/vpn-gw.crt      # debe fallar
openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/tecnico01.crt   # debe fallar
openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/vpn-gw.crt      # debe dar OK
openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/tecnico01.crt   # debe dar OK
```

```console
root@srv-ca:~/easy-rsa-ca# openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/vpn-gw.crt
CN=vpn.torrent.local
error 26 at 0 depth lookup: unsuitable certificate purpose
error pki/issued/vpn-gw.crt: verification failed
root@srv-ca:~/easy-rsa-ca# openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/tecnico01.crt
CN=tecnico01
error 26 at 0 depth lookup: unsuitable certificate purpose
error pki/issued/tecnico01.crt: verification failed
root@srv-ca:~/easy-rsa-ca# openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/vpn-gw.crt
pki/issued/vpn-gw.crt: OK
root@srv-ca:~/easy-rsa-ca# openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/tecnico01.crt
pki/issued/tecnico01.crt: OK
root@srv-ca:~/easy-rsa-ca#
```

---

## Paso 5 – Repartir los ficheros (Parte 1.6)

- [srv-ca] => dmz-vpn:

```console
root@srv-ca:~/easy-rsa-ca# scp pki/ca.crt pki/issued/vpn-gw.crt pki/crl.pem dmz-vpn@10.0.20.1:~/
The authenticity of host '10.0.20.1 (10.0.20.1)' can't be established.
ED25519 key fingerprint is: SHA256:JAAJOMszALjOS/qNDnu5wcYaG05qGaXcz6fn+I+OGqs
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.20.1' (ED25519) to the list of known hosts.
dmz-vpn@10.0.20.1's password:
ca.crt
vpn-gw.crt
crl.pem
root@srv-ca:~/easy-rsa-ca#
```

- [srv-ca] => cliente:
  - [srv-ca] => dmz-vpn:

```console
root@srv-ca:~/easy-rsa-ca# scp pki/ca.crt pki/issued/tecnico01.crt dmz-vpn@10.0.20.1:~/
dmz-vpn@10.0.20.1's password:
ca.crt
tecnico01.crt
root@srv-ca:~/easy-rsa-ca#
```

  - [dmz-vpn] => cliente:

```console
root@dmz-vpn:/home/dmz-vpn# sudo cp /etc/openvpn/server/ta.key /home/dmz-vpn/ta.key
root@dmz-vpn:/home/dmz-vpn# sudo chown dmz-vpn:dmz-vpn /home/dmz-vpn/ta.key
root@dmz-vpn:/home/dmz-vpn# ls -l /home/dmz-vpn/ta.key
-rw------- 1 dmz-vpn dmz-vpn 636 Dec  2 15:11 /home/dmz-vpn/ta.key
root@dmz-vpn:/home/dmz-vpn#
root@dmz-vpn:/home/dmz-vpn# scp /home/dmz-vpn/ta.key cliente@203.0.113.50:~/
The authenticity of host '203.0.113.50 (203.0.113.50)' can't be established.
ED25519 key fingerprint is: SHA256:LzT8gfDDx0MlHghxiUEeCLhZToV03uMa5vUFMitjsKU
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '203.0.113.50' (ED25519) to the list of known hosts.
cliente@203.0.113.50's password:
ta.key
root@dmz-vpn:/home/dmz-vpn#
```

- Borrar las copias intermedias porque ta.key es secreta:

```console
root@dmz-vpn:/home/dmz-vpn# rm /home/dmz-vpn/ta.key /root/ta.key
root@dmz-vpn:/home/dmz-vpn#
```

Después, apagar srv-ca.

---

## Paso 6 – Configurar la pasarela (Parte 2)

Desde dmz-vpn:

- Colocar la clave privada de la pasarela:

```console
root@dmz-vpn:/home/dmz-vpn# sudo cp ~/easy-rsa/pki/private/vpn-gw.key /etc/openvpn/server/
root@dmz-vpn:/home/dmz-vpn#
```

- Guardar el reenvío de paquetes:

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
```

- Cargar el ajuste:

```bash
sudo sysctl –system
```

- Verificar (debe marcar '1'):

```console
root@dmz-vpn:/home/dmz-vpn# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
```

- Hay que confirmar que OpenVPN está instalado:

```console
root@dmz-vpn:/home/dmz-vpn# openvpn --version | head -1
OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [DCO]
root@dmz-vpn:/home/dmz-vpn# sudo cp ~/easy-rsa/pki/private/vpn-gw.key /etc/openvpn/server/
```

Crear en /etc/openvpn/server/server.conf con el contenido del enunciado (apartado 2.4):

```conf
port 1194
proto udp
dev tun
topology subnet
server 10.8.0.0 255.255.255.0
push "route 10.0.20.0 255.255.255.0"

ca ca.crt
cert vpn-gw.crt
key vpn-gw.key
dh none
tls-crypt ta.key
remote-cert-tls client
crl-verify crl.pem

data-ciphers AES-256-GCM:AES-128-GCM
tls-version-min 1.2

user nobody
group nogroup
persist-key
persist-tun
keepalive 10 120
verb 3
```

Arrancar y comprobar (Entrega 2):

```console
root@dmz-vpn:/etc/openvpn/server# systemctl status openvpn-server@server --no-pager
● openvpn-server@server.service - OpenVPN service for server
     Loaded: loaded (/usr/lib/systemd/system/openvpn-server@.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-03 00:38:27 UTC; 7min ago
 Invocation: 96dd23e180af41708bdda9b89f734fbc
       Docs: man:openvpn(8)
             https://openvpn.net/community-resources/reference-manual-for-openvpn-2-7/
             https://community.openvpn.net/openvpn/wiki/HOWTO
   Main PID: 8059 (openvpn)
     Status: "Initialization Sequence Completed"
      Tasks: 1 (limit: 1883)
     Memory: 1.7M (peak: 1.9M)
        CPU: 49ms
     CGroup: /system.slice/system-openvpn\x2dserver.slice/openvpn-server@server.service
             └─8059 /usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppress-timestamps

Dec 03 00:38:27 dmz-vpn openvpn[8059]: Socket Buffers: R=[212992->212992] S=[212992->212992]
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UDPv4 link local (bound): [AF_INET][undef]:1194
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UDPv4 link remote: [AF_UNSPEC]
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UID set to nobody
Dec 03 00:38:27 dmz-vpn openvpn[8059]: GID set to nogroup
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Capabilities retained: CAP_NET_ADMIN
Dec 03 00:38:27 dmz-vpn openvpn[8059]: MULTI: multi_init called, r=256 v=256
Dec 03 00:38:27 dmz-vpn openvpn[8059]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
Dec 03 00:38:27 dmz-vpn openvpn[8059]: MULTI IO: MULTI_IO INIT maxclients=1024 maxevents=1029
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Initialization Sequence Completed
root@dmz-vpn:/etc/openvpn/server#
```

```console
root@dmz-vpn:/etc/openvpn/server# ip -br a show tun0
tun0             UNKNOWN        10.8.0.1/24 fe80::c478:8ba:a26d:cda7/64
```

```console
root@dmz-vpn:/etc/openvpn/server# sudo ss -ulpn | grep 1194
UNCONN 0      0            0.0.0.0:1194       0.0.0.0:*    users:(("openvpn",pid=8059,fd=5))
```

```console
root@dmz-vpn:/etc/openvpn/server# sudo journalctl -u openvpn-server@server -n 20 --no-pager
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_route_v4_best_gw query: dst 0.0.0.0
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_route_v4_best_gw result: via 10.0.2.2 dev enp0s3
Dec 03 00:38:27 dmz-vpn openvpn[8059]: CRL: loaded 1 CRLs from file crl.pem
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_iface_new: add tun0 type ovpn
Dec 03 00:38:27 dmz-vpn openvpn[8059]: DCO device tun0 opened
Dec 03 00:38:27 dmz-vpn openvpn[8059]: ovpn-dco device [tun0] opened
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_iface_mtu_set: mtu 1500 for tun0
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_iface_up: set tun0 up
Dec 03 00:38:27 dmz-vpn openvpn[8059]: net_addr_v4_add: 10.8.0.1/24 dev tun0
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Could not determine IPv4/IPv6 protocol. Using AF_INET
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Socket Buffers: R=[212992->212992] S=[212992->212992]
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UDPv4 link local (bound): [AF_INET][undef]:1194
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UDPv4 link remote: [AF_UNSPEC]
Dec 03 00:38:27 dmz-vpn openvpn[8059]: UID set to nobody
Dec 03 00:38:27 dmz-vpn openvpn[8059]: GID set to nogroup
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Capabilities retained: CAP_NET_ADMIN
Dec 03 00:38:27 dmz-vpn openvpn[8059]: MULTI: multi_init called, r=256 v=256
Dec 03 00:38:27 dmz-vpn openvpn[8059]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
Dec 03 00:38:27 dmz-vpn openvpn[8059]: MULTI IO: MULTI_IO INIT maxclients=1024 maxevents=1029
Dec 03 00:38:27 dmz-vpn openvpn[8059]: Initialization Sequence Completed
root@dmz-vpn:/etc/openvpn/server#
```

---

## Paso 7 · Cortafuegos en la pasarela (Parte 3)

[dmz-vpn]: Confirmar los nombres de las interfaces:

```console
root@dmz-vpn:/etc/openvpn/server# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100 fd00::a00:27ff:fe0a:2392/64 fe80::a00:27ff:fe0a:2392/64
enp0s8           UP             10.0.20.1/24 fe80::a00:27ff:fe40:e335/64
enp0s9           UP             203.0.113.10/24 fe80::a00:27ff:fed0:5e5a/64
tun0             UNKNOWN        10.8.0.1/24 fe80::c478:8ba:a26d:cda7/64
root@dmz-vpn:/etc/openvpn/server#
```

Pegar las reglas con las interfaces:

```nft
#!/usr/sbin/nft -f

flush ruleset

define EXT = "enp0s8"
define LAN = "enp0s9"
define MGMT = "enp0s3"
define VPN = "tun0"
define MMI = 10.0.20.20

table inet filter {
        chain input {
                type filter hook input priority 0; policy drop;
                ct state established,related accpet
                iif "lo" accept
                iifname $EXT udp dport 1194 accept
                iifname { $LAN, $MGMT } tcp dport 22 accept
                iifname $VPN icmp type echo-request accept
        }
        chain forward {
                type filter hook forward priority 0; policy drop;
                ct state established,related accept
                iifname $VPN oifname $LAN ip daddr $HMI tcp dport 22 accept
                iifname $VPN oifname $LAN ip daddr $HMI icmp type echo-request accept
        }
}
```

Comprobar sintaxis y guardar cambios (Entrega 3):

```console
root@dmz-vpn:/etc/openvpn/server# sudo nft -c -f /etc/nftables.conf
root@dmz-vpn:/etc/openvpn/server# sudo nft -f /etc/nftables.conf
root@dmz-vpn:/etc/openvpn/server# sudo systemctl enable --now nftables
Created symlink '/etc/systemd/system/sysinit.target.wants/nftables.service' → '/usr/lib/systemd/system/nftables.service'
root@dmz-vpn:/etc/openvpn/server# sudo nft list ruleset
table inet filter {
        chain input {
                type filter hook input priority filter; policy drop;
                ct state established,related accept
                iif "lo" accept
                iifname "enp0s8" udp dport 1194 accept
                iifname { "enp0s3", "enp0s9" } tcp dport 22 accept
                iifname "tun0" icmp type echo-request accept
        }

        chain forward {
                type filter hook forward priority filter; policy drop;
                ct state established,related accept
                iifname "tun0" oifname "enp0s9" ip daddr 10.0.20.20 tcp dport 22 accept
                iifname "tun0" oifname "enp0s9" ip daddr 10.0.20.20 icmp type echo-request accept
        }
}
root@dmz-vpn:/etc/openvpn/server#
```

---

## Paso 8 · Configurar el cliente (Parte 4)

Carpeta de trabajo:

```console
root@cliente:~/enviar# mkdir -p ~/vpn-torrent && cd ~/vpn-torrent
root@cliente:~/vpn-torrent#
```

Copiar ahí la clave privada:

```console
root@cliente:~/vpn-torrent# cp ~/easy-rsa/pki/private/tecnico01.key .
root@cliente:~/vpn-torrent#
```

Traer ahí los ficheros recibidos:

```bash
mv ~/ca.crt ~/tecnico01.crt ~/ta.key .
```

Proteger las claves:

```bash
chmod 600 tecnico01.key ta.key
```

Crea ~/vpn-torrent/cliente.conf:

```conf
client
dev tun
proto udp
remote 203.0.113.10 1194
nobind
persist-key
persist-tun

ca ca.crt
cert tecnico01.crt
key tecnico01.key
tls-crypt ta.key
remote-cert-tls server

data-ciphers AES-256-GCM:AES-128-GCM
verb 3
```

Comparar el hash con el de la pasarela:

```console
root@cliente:~/enviar# sha256sum /root/vpn-torrent/ta.key
969af82021924989a0a4ff47a664de248394bbc82b995bdb26b93cb2c718071d  /root/vpn-torrent/ta.key
root@cliente:~/enviar#
```

En dmz-vpn: El hash debe ser idéntico:

```console
root@dmz-vpn:/etc/openvpn/server# sha256sum /etc/openvpn/server/ta.key
969af82021924989a0a4ff47a664de248394bbc82b995bdb26b93cb2c718071d  /etc/openvpn/server/ta.key
```

---

## Paso 9 · Desconectar gestión y conectar (Parte 4.3 y 5)

Desconectar de nuevo los adaptadores de gestión de todas las VM.

Comprobar que el HMI tiene SSH activo y que sigue configurada su ruta de retorno.

Con los adaptadores de gestión desconectados:

```bash
cd ~/vpn-torrent
sudo openvpn --config cliente.conf
```

### Entrega 4:

- [Cliente] - Terminal 1

```console
root@cliente:~/vpn-torrent# sudo openvpn --config cliente.conf
2026-12-15 09:09:52 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.
2026-12-15 09:09:52 Note: --cipher is not set. OpenVPN versions before 2.5 defaulted to BF-CBC as fallback when cipher n
eed this fallback please add '--data-ciphers-fallback BF-CBC' to your configuration and/or add BF-CBC to --data-ciphers.
-GCM:BF-CBC
2026-12-15 09:09:52 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [
2026-12-15 09:09:52 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-15 09:09:52 DCO version: 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC Fri Nov  6 02:38:04 UTC 2026
2026-12-15 09:09:52 TCP/UDP: Preserving recently used remote address: [AF_INET]203.0.113.10:1194
2026-12-15 09:09:52 Socket Buffers: R=[212992->212992] S=[212992->212992]
2026-12-15 09:09:52 UDPv4 link local: (not bound)
2026-12-15 09:09:52 UDPv4 link remote: [AF_INET]203.0.113.10:1194
2026-12-15 09:09:52 TLS: Initial packet from [AF_INET]203.0.113.10:1194, sid=e26cee29 6fdec325
2026-12-15 09:09:52 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
2026-12-15 09:09:52 VERIFY KU OK
2026-12-15 09:09:52 Validating certificate extended key usage
2026-12-15 09:09:52 ++ Certificate has EKU (str) TLS Web Server Authentication, expects TLS Web Server Authentication
2026-12-15 09:09:52 VERIFY EKU OK
2026-12-15 09:09:52 VERIFY OK: depth=0, CN=vpn.torrent.local
2026-12-15 09:09:52 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, si
/type: rsa_pss_rsae_sha256 RSASSA-PSS, key agreement: X25519MLKEM768
2026-12-15 09:09:52 [vpn.torrent.local] Peer Connection Initiated with [AF_INET]203.0.113.10:1194
2026-12-15 09:09:52 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
2026-12-15 09:09:52 TLS: tls_multi_process: initial untrusted session promoted to trusted
2026-12-15 09:09:52 PUSH: Received control message: 'PUSH_REPLY,route 10.0.20.0 255.255.255.0,route-gateway 10.8.0.1,top
config 10.8.0.2 255.255.255.0,peer-id 0,cipher AES-256-GCM,protocol-flags cc-exit tls-ekm dyn-tls-crypt,tun-mtu 1500'
2026-12-15 09:09:52 OPTIONS IMPORT: --ifconfig/up options modified
2026-12-15 09:09:52 OPTIONS IMPORT: route options modified
2026-12-15 09:09:52 OPTIONS IMPORT: route-related options modified
2026-12-15 09:09:52 OPTIONS IMPORT: tun-mtu set to 1500
2026-12-15 09:09:52 net_route_v4_best_gw query: dst 0.0.0.0
2026-12-15 09:09:52 net_route_v4_best_gw result: via 0.0.0.0 dev
2026-12-15 09:09:52 net_route_v4_best_gw query: dst 203.0.113.10
2026-12-15 09:09:52 net_route_v4_best_gw result: via 0.0.0.0 dev enp0s8
2026-12-15 09:09:52 net_iface_new: add tun0 type ovpn
2026-12-15 09:09:52 DCO device tun0 opened
2026-12-15 09:09:52 ovpn-dco device [tun0] opened
2026-12-15 09:09:52 net_iface_mtu_set: mtu 1500 for tun0
2026-12-15 09:09:52 net_iface_up: set tun0 up
2026-12-15 09:09:52 net_addr_v4_add: 10.8.0.2/24 dev tun0
2026-12-15 09:09:52 net_route_v4_add: 10.0.20.0/24 via 10.8.0.1 dev [NULL] table 0 metric 200
2026-12-15 09:09:52 Initialization Sequence Completed
2026-12-15 09:09:52 Data Channel: cipher 'AES-256-GCM', peer-id: 0
2026-12-15 09:09:52 Timers: ping 10, ping-restart 120
2026-12-15 09:09:52 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```

- [cliente] - Terminal 2

```console
cliente@cliente:~$ ip -br a show tun0
tun0             UP             10.8.0.2/24 fe80::1b4a:3ef2:4e22:380e/64
cliente@cliente:~$ ip route
10.0.20.0/24 via 10.8.0.1 dev tun0 metric 200
10.8.0.0/24 dev tun0 proto kernel scope link src 10.8.0.2
203.0.113.0/24 dev enp0s8 proto kernel scope link src 203.0.113.50
cliente@cliente:~$ ping -c 2 10.8.0.1
PING 10.8.0.1 (10.8.0.1) 56(84) bytes of data.
64 bytes from 10.8.0.1: icmp_seq=1 ttl=64 time=5.42 ms
64 bytes from 10.8.0.1: icmp_seq=2 ttl=64 time=1.80 ms

--- 10.8.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 1.796/3.607/5.418/1.811 ms
```

```console
cliente@cliente:~$ ping -c 2 10.0.20.20
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=3.88 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=2.84 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 2.844/3.361/3.879/0.517 ms
cliente@cliente:~$ ssh srv-hmi@10.0.20.20
The authenticity of host '10.0.20.20 (10.0.20.20)' can't be established.
ED25519 key fingerprint is: SHA256:e7+BMgKpqAIs6d8rkSNSZYfUqVcOJevPaEEHO/0fU7g
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.20.20' (ED25519) to the list of known hosts.
srv-hmi@10.0.20.20's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of mar 15 dic 2026 13:00:27 UTC

  System load:             0.0
  Usage of /:              48.7% of 11.21GB
  Memory usage:            25%
  Swap usage:              0%
  Processes:               107
  Users logged in:         1
  IPv4 address for enp0s8: 10.0.2.15
  IPv6 address for enp0s8: fd00::a00:27ff:fe2a:8f19


El mantenimiento de seguridad expandido para Applications está desactivado

Se pueden aplicar 65 actualizaciones de forma inmediata.
Para ver estas actualizaciones adicionales, ejecute: apt list --upgradable

Active ESM Apps para recibir futuras actualizaciones de seguridad adicionales.
Vea https://ubuntu.com/esm o ejecute «sudo pro status»

*** Es necesario reiniciar el sistema ***
srv-hmi@srv-hmi:~$
```

---

## Paso 10 · Pruebas de ataque y defensa (Parte 6)

### 6.1 Desde el cliente con la VPN conectada:

```console
cliente@cliente:~$ ping -c 2 10.0.20.20
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=64 time=0.023 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=64 time=0.026 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1039ms
rtt min/avg/max/mdev = 0.023/0.024/0.026/0.001 ms
```

```console
cliente@cliente:~$ nmap -Pn -p 22 10.0.20.30
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-15 15:03 +0000
Nmap scan report for 10.0.20.30
Host is up.

PORT   STATE    SERVICE
22/tcp filtered ssh

Nmap done: 1 IP address (1 host up) scanned in 2.55 seconds
```

```console
cliente@cliente:~$ nmap -Pn -p 22 10.0.20.20
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-15 15:03 +0000
Nmap scan report for cliente.local (10.0.20.20)
Host is up (0.000053s latency).

PORT   STATE SERVICE
22/tcp open  ssh

Nmap done: 1 IP address (1 host up) scanned in 0.09 seconds
```

```console
root@cliente:~# sudo ip route add 192.168.99.0/24 dev tun0
root@cliente:~# ping -c 2 192.168.99.1
PING 192.168.99.1 (192.168.99.1) 56(84) bytes of data.

--- 192.168.99.1 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1041ms
```

no debe llegar: el filtro no depende de las rutas

### 6.2 Capturar en la pasarela mientras se hace SSH al HMI desde el cliente

- Tráfico cifrado por fuera:

```console
root@dmz-vpn:/etc/openvpn/server# sudo tcpdump -i enp0s9 -n udp port 1194 -c 20
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s9, link-type EN10MB (Ethernet), snapshot length 262144 bytes
14:07:29.587388 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:07:30.078247 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:07:39.827026 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:07:41.171881 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:07:50.066858 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:07:52.265468 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:00.307303 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:08:03.359343 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:10.546977 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:08:14.453856 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:20.787301 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:25.546010 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:31.027024 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:08:36.639405 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:41.267115 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:08:47.734132 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:08:51.506807 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:08:58.826775 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
14:09:01.747256 IP 203.0.113.10.1194 > 203.0.113.50.41821: UDP, length 40
14:09:09.921162 IP 203.0.113.50.41821 > 203.0.113.10.1194: UDP, length 40
20 packets captured
20 packets received by filter
0 packets dropped by kernel
root@dmz-vpn:/etc/openvpn/server#
```

- Tráfico dentro del túnel:

```console
root@dmz-vpn:/etc/openvpn/server# sudo tcpdump -i tun0 -n -c 20
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on tun0, link-type RAW (Raw IP), snapshot length 262144 bytes
14:14:03.314757 IP6 fe80::dbe5:322a:824a:e05c > ff02::2: ICMP6, router solicitation, length 8
^C
1 packet captured
1 packet received by filter
0 packets dropped by kernel
```

### 6.3 Revocación:

- Marcar el certificado como revocado (pide yes y contraseña):

```console
root@srv-ca:~/easy-rsa-ca# cd ~/easy-rsa-ca
root@srv-ca:~/easy-rsa-ca# ./easyrsa revoke tecnico01
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

WARNING
=======
This process is destructive!

These files will be MOVED to the 'revoked' sub-directory:
* /root/easy-rsa-ca/pki/issued/tecnico01.crt
* /root/easy-rsa-ca/pki/reqs/tecnico01.req
```

- Regenerar la CRL con la revocación

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa gen-crl
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Using configuration from /root/easy-rsa-ca/pki/97858e16/temp.00
Enter pass phrase for /root/easy-rsa-ca/pki/private/ca.key:

Notice
------
An updated CRL DER copy has been created:
* /root/easy-rsa-ca/pki/crl.der

An updated CRL has been created:
* /root/easy-rsa-ca/pki/crl.pem

IMPORTANT: When the CRL expires, an OpenVPN Server which uses a
CRL will reject ALL new connections, until the CRL is replaced.

root@srv-ca:~/easy-rsa-ca#
```

- Mostrar el certificado movido; anota el número de serie

```console
root@srv-ca:~/easy-rsa-ca# ls pki/revoked/certs_by_serial/
CFBB93634213563878FED5B444AEE8CC.crt
```

- La línea del técnico debe empezar por R

```console
root@srv-ca:~/easy-rsa-ca# cat pki/index.txt
V       290319083807Z           D1AB6BF82B16C21C4FA68EBD56943C32        unknown /CN=vpn.torrent.local
R       290319083942Z   261215142334Z   CFBB93634213563878FED5B444AEE8CC        unknown /CN=tecnico01
root@srv-ca:~/easy-rsa-ca#
```

- Debe decir "certificate revoked"

```console
root@srv-ca:~/easy-rsa-ca# openssl verify -crl_check -CAfile pki/ca.crt -CRLfile pki/crl.pem pki/revoked/certs_by_serial/*.crt
CN=tecnico01
error 23 at 0 depth lookup: certificate revoked
error pki/revoked/certs_by_serial/CFBB93634213563878FED5B444AEE8CC.crt: verification failed
root@srv-ca:~/easy-rsa-ca#
```

- Sustituir la CRL:

```console
root@srv-ca:~/easy-rsa-ca# scp pki/crl.pem dmz-vpn@10.0.2.15:~/
The authenticity of host '10.0.2.15 (10.0.2.15)' can't be established.
ED25519 key fingerprint is: SHA256:IYzee5I9cPL/iWovbE+/9ZsEUksHDK2SWDLiHolft68
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:4: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.2.15' (ED25519) to the list of known hosts.
dmz-vpn@10.0.2.15's password:
```

- Debe fallar:

```console
root@cliente:~# sudo openvpn --config cliente.conf
Options error: In [CMD-LINE]:1: Error opening configuration file: cliente.conf
Use --help for more information.
root@cliente:~#
```

- Línea del rechazo:

```console
root@dmz-vpn:/etc/openvpn/server# sudo journalctl -u openvpn-server@server -n 30 --no-pager | grep -iE "revoked|crl"
Dec 15 14:01:41 dmz-vpn openvpn[39078]: udp4:203.0.113.50:41821 WARNING: Failed to stat CRL file, not reloading CRL.
Dec 15 14:01:41 dmz-vpn openvpn[39078]: udp4:203.0.113.50:41821 WARNING: Failed to stat CRL file, not reloading CRL.
Dec 15 14:01:41 dmz-vpn openvpn[39078]: udp4:203.0.113.50:41821 WARNING: Failed to stat CRL file, not reloading CRL.
root@dmz-vpn:/etc/openvpn/server#
```

---

## Parte 7 · Preguntas de reflexión

Responde con tus palabras, en 3 o 4 líneas cada una:

**Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?**

- Con la clave privada puede firmar el handshake TLS haciéndose pasar por tecnico01, porque eso es lo que la clave demuestra.
- Pero sola no basta: necesita además tecnico01.crt (es público y fácil de conseguir), ta.key (para que la pasarela le responda) y ca.crt.

**¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?**

- Porque todo lo que la pasarela acepta lo acepta porque lo firmó ca.key.
- Quien la robe (y consiga la contraseña) puede emitir certificados de cliente válidos para entrar en la VPN con cualquier nombre.

**¿Qué ocurre si la CRL caduca y nadie la renueva?**

- Si una CRL caduca y no se renueva, el sistema no puede comprobar si un certificado sigue siendo válido o fue revocado.

**La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?**

- El push "route" es solo una indicación de por dónde enviar el tráfico, no un permiso.
- Se habría convertido en un problema con un forward en accept o una regla que dejara pasar todo desde tun0 hacia la LAN.

**Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.**

- El atacante controla dmz-vpn: tiene vpn-gw.key, ta.key, y ve en claro el tráfico de los túneles.
- Lo que lo frena es que no tiene ca.key y que el HMI sigue exigiendo contraseña y segundo factor.

**Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?**

- Su certificado llevaría serverAuth, y con él podría montar su propio servidor OpenVPN y presentarlo como si fuera la pasarela.
- Lo impide la opción remote-cert-tls
