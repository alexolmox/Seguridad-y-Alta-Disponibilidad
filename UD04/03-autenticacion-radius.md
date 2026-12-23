# Práctica 3 · Autenticación centralizada con RADIUS en la pasarela


## 0. Preparación

### 0.1 Certificado nuevo

El certificado de `tecnico01` está revocado, así que se emite uno nuevo (`tecnico03`) siguiendo los apartados 1.4 y 1.6 de la Práctica 2.

**[Cliente]** Generar la petición:

```console
root@cliente:~# cd ~/easy-rsa
root@cliente:~/easy-rsa# ./easyrsa gen-req tecnico03 nopass
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa/vars
[...]
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [tecnico03]:tecnico03

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /root/easy-rsa/pki/reqs/tecnico03.req
* key: /root/easy-rsa/pki/private/tecnico03.key
```

**[Cliente]** Servir la petición por HTTP:

```console
root@cliente:~/easy-rsa# cd /root/enviar
root@cliente:~/enviar# python3 -m http.server 8000 --bind 0.0.0.0
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
203.0.113.10 - - [18/Dec/2026 15:36:12] "GET /tecnico03.req HTTP/1.1" 200 -
```

**[dmz-vpn]** Descargarla y pasarla a la CA:

```console
root@dmz-vpn:/home/dmz-vpn# wget http://203.0.113.50:8000/tecnico03.req
--2026-12-15 17:54:00--  http://203.0.113.50:8000/tecnico03.req
Connecting to 203.0.113.50:8000... connected.
HTTP request sent, awaiting response... 200 OK
Length: 891 [application/octet-stream]
Saving to: ‘tecnico03.req’

tecnico03.req       100%[===================>]     891  --.-KB/s    in 0s

2026-12-15 17:54:00 (124 KB/s) - ‘tecnico03.req’ saved [891/891]

root@dmz-vpn:/home/dmz-vpn# scp /home/dmz-vpn/tecnico03.req srv-ca@10.0.20.30:/tmp/
srv-ca@10.0.20.30's password:
tecnico03.req
```

**[srv-ca]** Importar y firmar la petición:

```console
root@srv-ca:~# cd ~/easy-rsa-ca
root@srv-ca:~/easy-rsa-ca# ls -l /tmp/tecnico03.req
-rw-r--r-- 1 srv-ca srv-ca 891 Dec 18 15:39 /tmp/tecnico03.req
root@srv-ca:~/easy-rsa-ca# ./easyrsa import-req /tmp/tecnico03.req tecnico03
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

Notice
------
Request successfully imported with short-name: tecnico03
This request is now ready to be signed.

root@srv-ca:~/easy-rsa-ca# ./easyrsa sign-req client tecnico03
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Please check over the details shown below for accuracy. Note that this request
has not been cryptographically verified. Please be sure it came from a trusted
source or that you have verified the request checksum with the sender.
You are about to sign the following certificate:

  Requested CN:     'tecnico03'
  Requested type:   'client'
  Valid for:        '825' days

subject=
    commonName                = tecnico03
[...]
```

**Repartir el certificado**

**[srv-ca]** → dmz-vpn:

```console
root@srv-ca:~/easy-rsa-ca# scp ~/easy-rsa-ca/pki/issued/tecnico03.crt dmz-vpn@10.0.20.1:/home/dmz-vpn/
dmz-vpn@10.0.20.1's password:
tecnico03.crt
```

**[dmz-vpn]** → cliente:

```console
root@dmz-vpn:/home/dmz-vpn# scp /home/dmz-vpn/tecnico03.crt cliente@203.0.113.50:/home/cliente/
cliente@203.0.113.50's password:
tecnico03.crt
```

**[Cliente]** Colocar el certificado y comprobar que la clave y el certificado se corresponden:

```console
root@cliente:~/vpn-torrent# cp /root/easy-rsa/pki/private/tecnico03.key .
root@cliente:~/vpn-torrent# cp /home/cliente/tecnico03.crt .
root@cliente:~/vpn-torrent# chmod 600 tecnico03.key
root@cliente:~/vpn-torrent# openssl verify -CAfile ca.crt tecnico03.crt
tecnico03.crt: OK
root@cliente:~/vpn-torrent# openssl x509 -in tecnico03.crt -noout -pubkey | sha256sum
04fc3d2675c95e6b9c89a42374b06224333c7f2b9adb7b00e16c2c97f0f822b2  -
root@cliente:~/vpn-torrent# openssl pkey -in tecnico03.key -pubout | sha256sum
04fc3d2675c95e6b9c89a42374b06224333c7f2b9adb7b00e16c2c97f0f822b2  -
```

Los dos `sha256sum` coinciden: la clave privada corresponde al certificado.

**[Cliente]** Cambiar solo las líneas `cert` y `key` de `cliente.conf`:

```console
root@cliente:~/vpn-torrent# sudo sed -i 's/^cert .*/cert tecnico03.crt/; s/^key .*/key tecnico03.key/' cliente.conf
root@cliente:~/vpn-torrent# grep -E "^(cert|key) " cliente.conf
cert tecnico03.crt
key tecnico03.key
```

**Conectar y comprobar** (con los adaptadores de gestión desconectados):

```console
root@cliente:~/vpn-torrent# sudo openvpn --config cliente.conf --daemon --log /tmp/openvpn-cliente.log
2026-12-18 16:39:32 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.
root@cliente:~/vpn-torrent# tail -n 30 /tmp/openvpn-cliente.log
2026-12-18 16:39:32 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
2026-12-18 16:39:32 VERIFY KU OK
2026-12-18 16:39:32 Validating certificate extended key usage
2026-12-18 16:39:32 ++ Certificate has EKU (str) TLS Web Server Authentication, expects TLS Web Server Authentication
2026-12-18 16:39:32 VERIFY EKU OK
2026-12-18 16:39:32 VERIFY OK: depth=0, CN=vpn.torrent.local
2026-12-18 16:39:32 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, [...]
2026-12-18 16:39:32 [vpn.torrent.local] Peer Connection Initiated with [AF_INET]203.0.113.10:1194
2026-12-18 16:39:32 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
2026-12-18 16:39:32 TLS: tls_multi_process: initial untrusted session promoted to trusted
[...]
2026-12-18 16:39:32 net_iface_new: add tun0 type ovpn
2026-12-18 16:39:32 DCO device tun0 opened
2026-12-18 16:39:32 net_iface_up: set tun0 up
2026-12-18 16:39:32 net_addr_v4_add: 10.8.0.2/24 dev tun0
2026-12-18 16:39:32 net_route_v4_add: 10.0.20.0/24 via 10.8.0.1 dev [NULL] table 0 metric 200
2026-12-18 16:39:32 Initialization Sequence Completed
2026-12-18 16:39:32 Data Channel: cipher 'AES-256-GCM', peer-id: 0
2026-12-18 16:39:32 Timers: ping 10, ping-restart 120
2026-12-18 16:39:32 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```

```console
root@cliente:~/vpn-torrent# ip -br a show tun0
tun0             UP             10.8.0.2/24 fe80::4685:c9a8:de4c:f5cb/64
root@cliente:~/vpn-torrent# ip route
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
10.0.2.3 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
10.0.20.0/24 via 10.8.0.1 dev tun0 metric 200
10.8.0.0/24 dev tun0 proto kernel scope link src 10.8.0.2
203.0.113.0/24 dev enp0s8 proto kernel scope link src 203.0.113.50
root@cliente:~/vpn-torrent# ping -c 2 10.8.0.1
PING 10.8.0.1 (10.8.0.1) 56(84) bytes of data.
64 bytes from 10.8.0.1: icmp_seq=1 ttl=64 time=4.75 ms
64 bytes from 10.8.0.1: icmp_seq=2 ttl=64 time=1.18 ms

--- 10.8.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 1.181/2.964/4.748/1.783 ms
root@cliente:~/vpn-torrent# ping -c 2 10.0.20.20
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=4.04 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=2.47 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 2.473/3.257/4.042/0.784 ms
```

Acceso por SSH al HMI:

```console
root@cliente:~/vpn-torrent# ssh srv-hmi@10.0.20.20
The authenticity of host '10.0.20.20 (10.0.20.20)' can't be established.
ED25519 key fingerprint is: SHA256:[...]
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.20.20' (ED25519) to the list of known hosts.
srv-hmi@10.0.20.20's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-48-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of mar 15 dic 2026 17:10:09 UTC

  System load:             0.0
  Usage of /:              48.6% of 11.21GB
  Memory usage:            14%
  Swap usage:              0%
  Processes:               113
  Users logged in:         1
  IPv4 address for enp0s8: 10.0.2.15

Last login: Tue Dec 15 13:00:28 2026 from 10.8.0.2
```

### 0.2 Snapshot

Instantánea de `dmz-vpn` tomada desde VirtualBox antes de modificarla: *Instantánea 2*, hecha con la VM en línea, a partir de *Instantánea 1*.

### 0.3 VM nueva `srv-radius`

Ubuntu Server mínimo, 512 MB de RAM y 8 GB de disco. Adaptador 1 de gestión y adaptador 2 en la red interna `net-lan`:

| Ajuste (Adaptador 2) | Valor |
|---|---|
| Habilitar adaptador de red | Sí |
| Conectado a | Red interna |
| Nombre | `net-lan` |
| Tipo de adaptador | Intel PRO/1000 MT Desktop (82540EM) |
| Modo promiscuo | Denegar |
| Cable conectado | Sí |

### 0.4 Hora correcta

En todas las VM:

```bash
timedatectl
```

---

## Parte 1 · Servidor srv-radius

### 1.1 Red

Adaptador de net-lan con **10.0.20.40/24**. En **[srv-radius]**:

```console
srv-radius@srv-radius:~$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100
enp0s8           UP             10.0.20.40/24
srv-radius@srv-radius:~$ ping -c2 10.0.20.1
PING 10.0.20.1 (10.0.20.1) 56(84) bytes of data.
64 bytes from 10.0.20.1: icmp_seq=1 ttl=64 time=1.05 ms
64 bytes from 10.0.20.1: icmp_seq=2 ttl=64 time=0.908 ms

--- 10.0.20.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.908/0.978/1.049/0.070 ms
```

### 1.2 Instalar FreeRADIUS

**[srv-radius]**

```bash
sudo apt update
sudo apt install -y freeradius freeradius-utils
sudo systemctl stop freeradius
```

### 1.3 Declarar dmz-vpn como cliente RADIUS

**[srv-radius]** Generar un secreto aleatorio largo:

```console
srv-radius@srv-radius:~$ openssl rand -base64 24
********
```

Editar `clients.conf`:

```bash
sudo nano /etc/freeradius/3.0/clients.conf
```

Bloque añadido al final:

```
client dmz-vpn {
        ipaddr    = 10.0.20.1
        secret    = ********
        shortname = dmz-vpn
}
```

Buscar `client localhost` y cambiar su `secret` (por defecto `testing123`, que es público) por **otro secreto aleatorio distinto**:

```console
srv-radius@srv-radius:~$ openssl rand -base64 24
********
```

```
#  not be used in any real environment.
#
secret = ********
```

### 1.4 Dar de alta usuarios

**[srv-radius]**

```bash
sudo nano /etc/freeradius/3.0/mods-config/files/authorize
```

Añadido **al principio del fichero**, antes de cualquier otra línea:

```
tecnico01       Cleartext-Password := "********"
tecnico02       Cleartext-Password := "********"
```

Cada línea define un usuario y su contraseña en texto plano (solo válido para laboratorio). No se debe usar el fichero `users`: FreeRADIUS 3 no lo lee.

### 1.5 Probar el servidor

Dos terminales en **[srv-radius]**.

**Terminal 1:** arrancar en primer plano con depuración y esperar a `Ready to process requests`:

```console
srv-radius@srv-radius:~$ sudo freeradius -X
[...]
listen {
        type = "auth"
        ipaddr = 127.0.0.1
        port = 18120
}
Listening on auth address * port 1812 bound to server default
Listening on acct address * port 1813 bound to server default
Listening on auth address :: port 1812 bound to server default
Listening on acct address :: port 1813 bound to server default
Listening on auth address 127.0.0.1 port 18120 bound to server inner-tunnel
Listening on proxy address * port 52023
Listening on proxy address :: port 51235
Ready to process requests
```

**Terminal 2:** tres pruebas con `radtest USUARIO CONTRASEÑA SERVIDOR PUERTO SECRETO`.

### Entrega 1

**Correcta → `Access-Accept`**

```console
srv-radius@srv-radius:~$ radtest tecnico01 '********' 127.0.0.1 0 ********
Sent Access-Request Id 204 from 0.0.0.0:38162 to 127.0.0.1:1812 length 79
        User-Name = "tecnico01"
        User-Password = "********"
        NAS-IP-Address = 127.0.1.1
        NAS-Port = 0
        Message-Authenticator = 0x00
        Cleartext-Password = "********"
Received Access-Accept Id 204 from 127.0.0.1:1812 to 127.0.0.1:38162 length 38
        Message-Authenticator = 0x8f7b10d021e3bc8ad5084deba78e5728
```

**Contraseña mala → `Access-Reject`**

```console
srv-radius@srv-radius:~$ radtest tecnico01 'incorrecto' 127.0.0.1 0 ********
Sent Access-Request Id 84 from 0.0.0.0:54189 to 127.0.0.1:1812 length 79
        User-Name = "tecnico01"
        User-Password = "incorrecto"
        NAS-IP-Address = 127.0.1.1
        NAS-Port = 0
        Message-Authenticator = 0x00
        Cleartext-Password = "incorrecto"
Received Access-Reject Id 84 from 127.0.0.1:1812 to 127.0.0.1:54189 length 38
        Message-Authenticator = 0xaf48d005c5a246e4618d57bde62e89c2
(0) -: Expected Access-Accept got Access-Reject
```

**Secreto malo → «No reply from server»**

```console
srv-radius@srv-radius:~$ radtest tecnico01 '********' 127.0.0.1 0 ********incorrecto
Sent Access-Request Id 83 from 0.0.0.0:44296 to 127.0.0.1:1812 length 79
        User-Name = "tecnico01"
        User-Password = "********"
        NAS-IP-Address = 127.0.1.1
        NAS-Port = 0
        Message-Authenticator = 0x00
        Cleartext-Password = "********"
Sent Access-Request Id 83 from 0.0.0.0:44296 to 127.0.0.1:1812 length 79
        [...mismo contenido...]
Sent Access-Request Id 83 from 0.0.0.0:44296 to 127.0.0.1:1812 length 79
        [...mismo contenido...]
(0) No reply from server for ID 83 socket 3
```

---

## Parte 2 · Conectar la pasarela con RADIUS

### 2.1 Instalar el plugin

**[dmz-vpn]**

```console
root@dmz-vpn:~# sudo apt install -y openvpn-auth-radius
Instalando:
  openvpn-auth-radius

Resumen:
  Actualizando: 0, Instalando 1, Eliminando: 0, no actualizando: 65
  Tamaño de la descarga: 95,4 kB
  Espacio necesario: 281 kB / 5.509 MB disponible
[...]
root@dmz-vpn:~# ls -l /usr/lib/openvpn/radiusplugin.so
-rw-r--r-- 1 root root 252168 Nov 11  2025 /usr/lib/openvpn/radiusplugin.so
```

### 2.2 Configurar el plugin

**[dmz-vpn]**

```bash
sudo nano /etc/openvpn/server/radiusplugin.cnf
```

```
NAS-Identifier=dmz-vpn
Service-Type=5
Framed-Protocol=1
NAS-Port-Type=5
NAS-IP-Address=10.0.20.1
OpenVPNConfig=/etc/openvpn/server/server.conf
subnet=255.255.255.0
overwriteccfiles=false
nonfatalaccounting=false

server
{
        acctport=1813
        authport=1812
        name=10.0.20.40
        retry=1
        wait=1
        sharedsecret=********
}
```

El `sharedsecret` debe ser **idéntico** al de `clients.conf` (el de `client dmz-vpn`, no el de localhost).

Proteger el fichero:

```console
root@dmz-vpn:~# sudo chown root:root /etc/openvpn/server/radiusplugin.cnf
root@dmz-vpn:~# sudo chmod 600 /etc/openvpn/server/radiusplugin.cnf
root@dmz-vpn:~#
```

### 2.3 Modificar `server.conf` (Entrega 2)

**[dmz-vpn]**

```bash
sudo nano /etc/openvpn/server/server.conf
```

Añadido al final (cada directiva en **una sola línea**):

```
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/server/radiusplugin.cnf
verify-client-cert require
```

La primera línea carga el plugin y exige usuario y contraseña validados contra RADIUS. La segunda exige además certificado válido.

Reiniciar y comprobar:

```console
root@dmz-vpn:~# sudo systemctl restart openvpn-server@server
root@dmz-vpn:~# sudo systemctl status openvpn-server@server
● openvpn-server@server.service - OpenVPN service for server
     Loaded: loaded (/usr/lib/systemd/system/openvpn-server@.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-19 16:08:59 UTC; 3s ago
 Invocation: a3f21324ad3847569998139d0c5b572c
       Docs: man:openvpn(8)
             https://openvpn.net/community-resources/reference-manual-for-openvpn-2-7/
             https://community.openvpn.net/openvpn/wiki/HOWTO
   Main PID: 3624 (openvpn)
     Status: "Initialization Sequence Completed"
      Tasks: 3 (limit: 1888)
     Memory: 2.6M (peak: 2.8M)
        CPU: 27ms
     CGroup: /system.slice/system-openvpn\x2dserver.slice/openvpn-server@server.service
             ├─3624 /usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppre[...]
             ├─3630 /usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppre[...]
             └─3631 /usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppre[...]

dic 19 16:08:59 dmz-vpn openvpn[3624]: Socket Buffers: R=[212992->212992] S=[212992->212992]
dic 19 16:08:59 dmz-vpn openvpn[3624]: UDPv4 link local (bound): [AF_INET][undef]:1194
dic 19 16:08:59 dmz-vpn openvpn[3624]: UDPv4 link remote: [AF_UNSPEC]
dic 19 16:08:59 dmz-vpn openvpn[3624]: UID set to nobody
dic 19 16:08:59 dmz-vpn openvpn[3624]: GID set to nogroup
dic 19 16:08:59 dmz-vpn openvpn[3624]: Capabilities retained: CAP_NET_ADMIN
dic 19 16:08:59 dmz-vpn openvpn[3624]: MULTI: multi_init called, r=256 v=256
dic 19 16:08:59 dmz-vpn openvpn[3624]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
dic 19 16:08:59 dmz-vpn openvpn[3624]: MULTI: MULTI_IO INIT maxclients=1024 maxevents=1029
dic 19 16:08:59 dmz-vpn openvpn[3624]: Initialization Sequence Completed
```

### 2.4 Modificar el cliente

**[Cliente]** Contenido añadido a `/root/vpn-torrent/cliente.conf`:

```
auth-user-pass
auth-nocache
```

| Directiva | Qué hace |
|---|---|
| `auth-user-pass` | Pide usuario y contraseña al conectar |
| `auth-nocache` | No deja la contraseña en la memoria del proceso una vez usada |

---

## Parte 3 · Conectar y comprobar

Tres ventanas abiertas a la vez.

**[srv-radius]**

```console
srv-radius@srv-radius:~$ sudo freeradius -X
[...]
listen {
        type = "auth"
        ipaddr = 127.0.0.1
        port = 18120
}
Listening on auth address * port 1812 bound to server default
Listening on acct address * port 1813 bound to server default
Listening on auth address :: port 1812 bound to server default
Listening on acct address :: port 1813 bound to server default
Listening on auth address 127.0.0.1 port 18120 bound to server inner-tunnel
Listening on proxy address * port 56204
Listening on proxy address :: port 50803
Ready to process requests
```

**[dmz-vpn]**

```console
root@dmz-vpn:~# sudo journalctl -fu openvpn-server@server
dic 19 16:08:59 dmz-vpn openvpn[3624]: Socket Buffers: R=[212992->212992] S=[212992->212992]
dic 19 16:08:59 dmz-vpn openvpn[3624]: UDPv4 link local (bound): [AF_INET][undef]:1194
dic 19 16:08:59 dmz-vpn openvpn[3624]: UDPv4 link remote: [AF_UNSPEC]
dic 19 16:08:59 dmz-vpn openvpn[3624]: UID set to nobody
dic 19 16:08:59 dmz-vpn openvpn[3624]: GID set to nogroup
dic 19 16:08:59 dmz-vpn openvpn[3624]: Capabilities retained: CAP_NET_ADMIN
dic 19 16:08:59 dmz-vpn openvpn[3624]: MULTI: multi_init called, r=256 v=256
dic 19 16:08:59 dmz-vpn openvpn[3624]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
dic 19 16:08:59 dmz-vpn openvpn[3624]: MULTI: MULTI_IO INIT maxclients=1024 maxevents=1029
dic 19 16:08:59 dmz-vpn openvpn[3624]: Initialization Sequence Completed
```

### 3.1 Conexión correcta (Entrega 3)

**[Cliente]** Usuario RADIUS: `tecnico01` (distinto del nombre del certificado).

```console
root@cliente:~# cd /root/vpn-torrent
root@cliente:~/vpn-torrent# sudo openvpn --config cliente.conf
2026-12-19 11:52:15 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted [...]
2026-12-19 11:52:15 Note: --cipher is not set. OpenVPN versions before 2.5 defaulted to BF-CBC as f[...]
eed this fallback please add '--data-ciphers-fallback BF-CBC' to your configuration and/or add BF-C[...]
-GCM:BF-CBC
2026-12-19 11:52:15 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [...]
2026-12-19 11:52:15 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-19 11:52:15 DCO version: 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC [...]
Enter Auth Username: tecnico01
```

En otra terminal del cliente:

```console
cliente@cliente:~$ ip -br a show tun0
tun0             UP             10.8.0.2/24 fe80::ff4c:2dc0:2b52:1c24/64
cliente@cliente:~$ ssh srv-hmi@10.0.20.20
```

### 3.2 Casos que deben fallar (Entrega 4)

| Prueba | Qué cambias | Lo que ves en el cliente | Lo que ves en el servidor |
|---|---|---|---|
| Contraseña mala | Usuario correcto, contraseña incorrecta | `AUTH: Received control message: AUTH_FAILED` | `pap: Passwords don't match` y `Sent Access-Reject` |
| Usuario inexistente | Un usuario que no está en `authorize` | `AUTH_FAILED` | `[files] = noop` (no ha encontrado al usuario) y `Sent Access-Reject` |
| Sin contraseña | Quita `auth-user-pass` de `cliente.conf` (y devuélvelo después) | `AUTH_FAILED` | `Auth Username/Password was not provided by peer` |
| RADIUS caído | `sudo systemctl stop freeradius` en `srv-radius` y conecta con todo correcto | `AUTH_FAILED` | Timeout y falta de respuesta del servidor RADIUS |

Después, volver a arrancar RADIUS en **[srv-radius]**:

```bash
sudo freeradius -X
```

Si ya estaba arrancado como servicio, aparece este error:

```console
srv-radius@srv-radius:~$ sudo freeradius -X
[...]
listen {
        type = "auth"
        ipaddr = *
        port = 0
   limit {
        max_connections = 16
        lifetime = 0
        idle_timeout = 900
   }
}
Failed binding to auth address * port 1812 bound to server default: Address already in use
/etc/freeradius/3.0/sites-enabled/default[59]: Error binding to port for 0.0.0.0 port 1812
srv-radius@srv-radius:~$
```

Solución: parar antes el servicio y volver a lanzar el modo depuración.

```bash
sudo systemctl stop freeradius
sudo freeradius -X
```

### 3.3 ¿Quién es quién? (Entrega 5)

**[Cliente]** Conectar con el certificado de siempre pero con el usuario y la contraseña de `tecnico02`.

**[dmz-vpn]**

```console
root@dmz-vpn:~# sudo journalctl -fu openvpn -fu openvpn-server@server
dic 19 19:35:37 dmz-vpn openvpn[3624]: udp4:203.0.113.50:35637 peer info: IV_TCPNL=1
dic 19 19:35:37 dmz-vpn openvpn[3624]: udp4:203.0.113.50:35637 peer info: IV_MTU=1600
dic 19 19:35:37 dmz-vpn openvpn[3624]: udp4:203.0.113.50:35637 peer info: IV_NCP=2
dic 19 19:35:37 dmz-vpn openvpn[3624]: udp4:203.0.113.50:35637 peer info: IV_CIPHERS=AES-256-GCM:AES-128-GCM[...]
```

**[Cliente]** Comprobar que `auth-user-pass` está activo (debe salir sin `#` delante):

```console
root@cliente:~/vpn-torrent# grep -n "auth-user-pass" cliente.conf
1:auth-user-pass
```

Entrar como `tecnico02`:

```console
root@cliente:~/vpn-torrent# sudo openvpn --config cliente.conf
2026-12-23 21:08:08 DEPRECATED OPTION: --persist-key option ignored. Keys are [...]
2026-12-23 21:08:08 Note: --cipher is not set. OpenVPN versions before 2.5 def[...]
eed this fallback please add '--data-ciphers-fallback BF-CBC' to your configur[...]
-GCM:BF-CBC
2026-12-23 21:08:08 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [L[...]
2026-12-23 21:08:08 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-23 21:08:08 DCO version: 7.0.0-48-generic #48-Ubuntu SMP PREEMPT_DYNAM[...]
Enter Auth Username: tecnico02
Enter Auth Password: ********
2026-12-23 21:08:38 TCP/UDP: Preserving recently used remote address: [AF_INET[...]
```

**Qué se ve en las máquinas:**

**[Cliente]** Conecta, aunque el certificado y el usuario no coincidan:

```console
2026-12-23 21:08:38 net_iface_up: set tun0 up
2026-12-23 21:08:38 net_addr_v4_add: 10.8.0.2/24 dev tun0
2026-12-23 21:08:38 net_route_v4_add: 10.0.20.0/24 via 10.8.0.1 dev [NULL] table 0 metric 200
2026-12-23 21:08:38 Initialization Sequence Completed
2026-12-23 21:08:38 Data Channel: cipher 'AES-256-GCM', peer-id: 0
2026-12-23 21:08:38 Timers: ping 10, ping-restart 120
2026-12-23 21:08:38 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```

**[srv-radius]**

```console
(1)           &Acct-Unique-Session-Id := 9d4bcfe82aac544f16032853403d5c3f
(1)         } # update request = noop
(1)       } # else = noop
(1)       update request {
(1)         &Tmp-String-9 !* ANY
(1)       } # update request = noop
(1)     } # policy acct_unique = noop
(1) suffix: Checking for suffix after "@"
(1) suffix: No '@' in User-Name = "tecnico02", looking up realm NULL
(1) suffix: No such realm "NULL"
(1)     [suffix] = noop
(1)     [files] = noop
(1)   } # preacct = ok
(1) # Executing section accounting from file /etc/freeradius/3.0/sites-enabled/default
(1)   accounting {
(1) detail: EXPAND /var/log/freeradius/radacct/%{%{Packet-Src-IP-Address}:-%{Packet-Src-IPv6-Address}}/detail-%Y%m%d
(1) detail:    --> /var/log/freeradius/radacct/10.0.20.1/detail-20261219
```

**[dmz-vpn]** Access-Request para `tecnico02`:

```console
dic 19 19:48:27 dmz-vpn openvpn[3624]: RADIUS-PLUGIN: FOREGROUND THREAD: Add user to map.
dic 19 19:48:27 dmz-vpn openvpn[3624]: udp4:203.0.113.50:34270 PLUGIN_CALL: POST /usr/lib/openvpn/radiusplugin.so/PLUGIN_AUTH_USER_PASS_VERI[...]
dic 19 19:48:27 dmz-vpn openvpn[3624]: udp4:203.0.113.50:34270 TLS: Username/Password authentication succeeded for username 'tecnico02'
dic 19 19:48:27 dmz-vpn openvpn[3624]: udp4:203.0.113.50:34270 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
dic 19 19:48:27 dmz-vpn openvpn[3624]: udp4:203.0.113.50:34270 WARNING: Failed to stat CRL file, not reloading CRL
```

**Análisis:** *(pendiente de redactar)*

- ¿Fallo de configuración o comportamiento esperado?
- ¿Qué nombre aparece en el registro de OpenVPN?
- ¿Qué problema de seguridad crea?

---

## Parte 4 · Accounting (Entrega 6)

**[srv-radius]**

```console
srv-radius@srv-radius:~$ sudo ls /var/log/freeradius/radacct/10.0.20.1/
[sudo: authenticate] Password:
detail-20261219
srv-radius@srv-radius:~$ sudo cat /var/log/freeradius/radacct/10.0.20.1/detail-20261219
Sat Dec 19 17:19:28 2026
        User-Name = "tecnico01"
        NAS-IP-Address = 10.0.20.1
        NAS-Port = 2
        Service-Type = Outbound-User
        Framed-Protocol = PPP
        Framed-IP-Address = 10.8.0.2
        Calling-Station-Id = "203.0.113.50"
        NAS-Identifier = "dmz-vpn"
        Acct-Status-Type = Start
        Acct-Session-Id = "DB8003C106C568AE915E826929A9D6E0"
        NAS-Port-Type = Virtual
        Event-Timestamp = "Dec 19 2026 17:19:28 UTC"
        Acct-Unique-Session-Id = "fbc0131e76c87c81a3ecf04956841348"
        Timestamp = 1797700768

Sat Dec 19 19:25:21 2026
        User-Name = "tecnico01"
        NAS-IP-Address = 10.0.20.1
        NAS-Port = 2
        Service-Type = Outbound-User
        Framed-Protocol = PPP
        Framed-IP-Address = 10.8.0.2
        Calling-Station-Id = "203.0.113.50"
        NAS-Identifier = "dmz-vpn"
        Acct-Status-Type = Stop
        Acct-Input-Octets = 0
        Acct-Output-Octets = 0
        Acct-Session-Id = "DB8003C106C568AE915E826929A9D6E0"
        Acct-Session-Time = 6961
        Acct-Input-Gigawords = 0
        Acct-Output-Gigawords = 0
        NAS-Port-Type = Virtual
        Event-Timestamp = "Dec 19 2026 19:25:21 UTC"
        Acct-Unique-Session-Id = "fbc0131e76c87c81a3ecf04956841348"
        Timestamp = 1797708321

Sat Dec 19 20:42:01 2026
        User-Name = "tecnico02"
        NAS-IP-Address = 10.0.20.1
        NAS-Port = 1
        Service-Type = Outbound-User
        Framed-Protocol = PPP
        Framed-IP-Address = 10.8.0.2
        Calling-Station-Id = "203.0.113.50"
        NAS-Identifier = "dmz-vpn"
        Acct-Status-Type = Start
        Acct-Session-Id = "CE6664D2BB57BC89070E6B4147A8D0A0"
        NAS-Port-Type = Virtual
        Event-Timestamp = "Dec 19 2026 20:42:01 UTC"
        Acct-Unique-Session-Id = "9d4bcfe82aac544f16032853403d5c3f"
        Timestamp = 1797712921
```

Extracto localizado:

| Usuario | Evento | Hora | IP del túnel | Origen |
|---|---|---|---|---|
| `tecnico01` | `Start` | 19 dic 2026, 17:19:28 | 10.8.0.2 | 203.0.113.50 |
| `tecnico01` | `Stop` | 19 dic 2026, 19:25:21 (sesión de 6961 s) | 10.8.0.2 | 203.0.113.50 |
| `tecnico02` | `Start` (conexión de la prueba 3.3) | 19 dic 2026, 20:42:01 | 10.8.0.2 | 203.0.113.50 |

**Utilidad forense:** *(pendiente de redactar)*

---

## Parte 5 · Certificado revocado (Entrega 7)

**[srv-ca]** Revocar el certificado de `cliente.conf` y regenerar la CRL:

```console
root@srv-ca:~/easy-rsa-ca# ./easyrsa revoke tecnico03
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars

WARNING
=======
This process is destructive!

These files will be MOVED to the 'revoked' sub-directory:
* /root/easy-rsa-ca/pki/issued/tecnico03.crt
[...]
root@srv-ca:~/easy-rsa-ca# ./easyrsa gen-crl
Using Easy-RSA 'vars' configuration:
* /root/easy-rsa-ca/vars
Using configuration from /root/easy-rsa-ca/pki/27c47545/temp.00
Enter pass phrase for /root/easy-rsa-ca/pki/private/ca.key:
```

Copiar la nueva `crl.pem` a **[dmz-vpn]**:

```console
root@srv-ca:~/easy-rsa-ca# scp pki/crl.pem dmz-vpn@10.0.20.1:/tmp/crl.pem
dmz-vpn@10.0.20.1's password:
crl.pem
root@srv-ca:~/easy-rsa-ca#
```

**[Cliente]** Intentar conectar con usuario y contraseña:

```console
root@cliente:~/vpn-torrent# sudo openvpn --config cliente.conf
2026-12-23 21:38:24 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.
2026-12-23 21:38:24 Note: --cipher is not set. OpenVPN versions before 2.5 defaulted to BF-CBC as fallback when cipher [...]
-GCM:BF-CBC
2026-12-23 21:38:24 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD]
2026-12-23 21:38:24 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-23 21:38:24 DCO version: 7.0.0-48-generic #48-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 13:12:37 UTC 2026
Enter Auth Username: tecnico03
Enter Auth Password: ********
2026-12-23 21:38:35 TCP/UDP: Preserving recently used remote address: [AF_INET]203.0.113.10:1194
2026-12-23 21:38:35 Socket Buffers: R=[212992->212992] S=[212992->212992]
2026-12-23 21:38:35 UDPv4 link local: (not bound)
2026-12-23 21:38:35 UDPv4 link remote: [AF_INET]203.0.113.10:1194
2026-12-23 21:38:35 TLS: Initial packet from [AF_INET]203.0.113.10:1194, sid=02b584b2 0fb6a50d
2026-12-23 21:38:35 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
2026-12-23 21:38:35 VERIFY KU OK
2026-12-23 21:38:35 Validating certificate extended key usage
2026-12-23 21:38:35 ++ Certificate has EKU (str) TLS Web Server Authentication, expects TLS Web Server Authentication
2026-12-23 21:38:35 VERIFY EKU OK
2026-12-23 21:38:35 VERIFY OK: depth=0, CN=vpn.torrent.local
2026-12-23 21:38:36 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, [...]
2026-12-23 21:38:36 [vpn.torrent.local] Peer Connection Initiated with [AF_INET]203.0.113.10:1194
2026-12-23 21:38:36 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
2026-12-23 21:38:36 TLS: tls_multi_process: initial untrusted session promoted to trusted
2026-12-23 21:38:36 AUTH: Received control message: AUTH_FAILED
2026-12-23 21:38:36 SIGTERM[soft,auth-failure] received, process exiting
root@cliente:~/vpn-torrent#
```

**[srv-radius]** Mirar en el registro si llegó alguna petición: **no recibió la petición.** La última entrada de `detail-20261219` sigue siendo el `Start` de `tecnico02` de las 20:42:01.

**Explicación:** OpenVPN rechaza el certificado en el handshake TLS, antes de pedir usuario y contraseña, así que nunca se consulta a RADIUS.

---

## Parte 6 · Respuestas

*(pendiente: no figura en el PDF)*
