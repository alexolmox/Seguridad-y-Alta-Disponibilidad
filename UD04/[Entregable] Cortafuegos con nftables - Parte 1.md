# Práctica 4 – Cortafuegos con nftables

## PASO 1. Crear snapshots (dmz-vpn, srv-hmi y cliente)

*Capturas de VirtualBox:* se crea «Instantánea 1» (15/12/2026 17:11) en las máquinas `dmz-vpn`, `srv-hmi` y `cliente`.

## PASO 2. Guardar la configuración anterior

```console
root@dmz-vpn:~# sudo cp /etc/nftables.conf ~/nftables.conf.p2
root@dmz-vpn:~# 
```

Después:

```console
root@dmz-vpn:~# sudo nft list ruleset > ~/ruleset-p2.nft
root@dmz-vpn:~# 
```

## PASO 3. Comprobar el reenvío de paquetes

```console
root@dmz-vpn:~# sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
root@dmz-vpn:~# 
```

## PASO 4. Comprobar el servidor web

```console
root@srv-hmi:~# python3 -m http.server 8080 --bind 10.0.20.20
Serving HTTP on 10.0.20.20 port 8080 (http://10.0.20.20:8080/) ...
```

- Abrir otra terminal y ejecutar:

```console
srv-hmi@srv-hmi:~$ ss -tlnp | grep 8080
LISTEN 0      5         10.0.20.20:8080      0.0.0.0:*
srv-hmi@srv-hmi:~$
```

## PASO 5. Añadir la ruta de red

```console
cliente@cliente:~$ sudo ip route add 10.0.20.0/24 via 203.0.113.10
[sudo: authenticate] Password:
cliente@cliente:~$
```

## PASO 6. Comprobar la conexión inicial

```console
root@cliente:~/vpn-torrent# curl -m5 http://10.0.20.20:8080/
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<style type="text/css">
:root {
color-scheme: light dark;
}
</style>
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_logout">.bash_logout</a></li>
<li><a href=".bashrc">.bashrc</a></li>
<li><a href=".cache/">.cache/</a></li>
<li><a href=".lesshst">.lesshst</a></li>
<li><a href=".profile">.profile</a></li>
<li><a href=".ssh/">.ssh/</a></li>
</ul>
<hr>
</body>
</html>
root@cliente:~/vpn-torrent# 
```

## 2. Parte A · Cadena input (proteger dmz-vpn)

### A.1 Tabla de reglas

| # | Origen | Protocolo / puerto | Acción | Motivo |
|---|---|---|---|---|
| 1 | cualquiera | estado established,related | accept | Que vuelvan las respuestas |
| 2 | interfaz enp0s3 | cualquiera | accept | No quedarnos sin acceso |
| 3 | 203.0.113.50 (cliente) | tcp/22 | accept | SSH solo desde el cliente |
| 4 | cualquiera | icmp echo-request | accept | Permitir ping |
| 5 | cualquiera | udp/1194 | accept | OpenVPN (no romper Práctica 2) |
| | el resto | | drop (policy) | Denegar por defecto |

### A.2 Comandos

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft flush ruleset
root@dmz-vpn:~# sudo nft add table inet practica
root@dmz-vpn:~# sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'
root@dmz-vpn:~# sudo nft add rule inet practica input ct state established,related accept
root@dmz-vpn:~# sudo nft add rule inet practica input iifname "enp0s3" accept
root@dmz-vpn:~# sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
root@dmz-vpn:~# sudo nft add rule inet practica input icmp type echo-request accept
root@dmz-vpn:~# sudo nft add rule inet practica input udp dport 1194 accept
root@dmz-vpn:~# sudo nft add chain inet practica input '{ policy drop ; }'
root@dmz-vpn:~# sudo nft -a list ruleset
table inet practica { # handle 5
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related accept # handle 2
                iifname "enp0s3" accept # handle 3
                ip saddr 203.0.113.50 tcp dport 22 accept # handle 4
                icmp type echo-request accept # handle 5
                udp dport 1194 accept # handle 6
        }
}
root@dmz-vpn:~# 
```

**Pregunta de comprobación: ¿qué habría pasado con policy drop antes de la regla 2?**

Todo lo que no coincidiera con la regla 1 se descartaría, incluidas las conexiones nuevas por la interfaz de gestión.

### A.3 Comprobaciones desde cliente

| Prueba | Esperado | Por qué |
|---|---|---|
| `ping -c 2 203.0.113.10` | Responde (0 % pérdida) | Regla 4 |
| `ssh usuario@203.0.113.10` | Conecta | Regla 3 (origen = cliente) |
| puerto 80 | `filtered` | Sin regla: policy drop, sin respuesta |
| puerto 1194 (nmap TCP por defecto) | `filtered` | La regla 5 es solo **UDP**; para verlo: `sudo nmap -sU -p 1194` (saldrá `open\|filtered`) |

```console
root@cliente:~/vpn-torrent# ping -c 2 203.0.113.10
PING 203.0.113.10 (203.0.113.10) 56(84) bytes of data.
64 bytes from 203.0.113.10: icmp_seq=1 ttl=64 time=3.81 ms
64 bytes from 203.0.113.10: icmp_seq=2 ttl=64 time=0.952 ms

--- 203.0.113.10 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.952/2.382/3.812/1.430 ms
root@cliente:~/vpn-torrent# 
```

```console
root@cliente:~/vpn-torrent# ssh dmz-vpn@203.0.113.10
The authenticity of host '203.0.113.10 (203.0.113.10)' can't be established.
ED25519 key fingerprint is: SHA256:JAAJOMszALjOS/qNDnu5wcYaG05qGaXcz6fn+I+OGqs
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '203.0.113.10' (ED25519) to the list of known hosts.
dmz-vpn@203.0.113.10's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-48-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of dom 20 dic 2026 03:53:09 UTC

  System load:             0.0
  Usage of /:              49.0% of 11.21GB
  Memory usage:            18%
  Swap usage:              0%
  Processes:               131
  Users logged in:         1
  IPv4 address for enp0s3: 10.0.2.15
  IPv6 address for enp0s3: fd00::a00:27ff:fe8a:2392

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

El mantenimiento de seguridad expandido para Applications está desactivado

Se pueden aplicar 65 actualizaciones de forma inmediata.
Para ver estas actualizaciones adicionales, ejecute: apt list --upgradable

2 actualizaciones de seguridad adicionales se pueden aplicar con ESM Apps.
Aprenda más sobre cómo activar el servicio ESM Apps at https://ubuntu.com/esm


dmz-vpn@dmz-vpn:~$
```

Salida esperada de `nmap -Pn -p 22,80,1194 203.0.113.10`:

```console
root@cliente:~/vpn-torrent# nmap -Pn -p 22,80,1194 203.0.113.10
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 07:07 +0000
Nmap scan report for 203.0.113.10
Host is up (0.0014s latency).

PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   filtered http
1194/tcp filtered openvpn
MAC Address: 08:00:27:D0:5E:5A (Oracle VirtualBox virtual NIC)

Nmap done: 1 IP address (1 host up) scanned in 2.15 seconds
root@cliente:~/vpn-torrent# 
```

`filtered`: nmap no recibe respuesta (o recibe un ICMP de prohibición); el cortafuegos descarta los paquetes y no se puede saber si hay un servicio detrás.

## 3. Parte B · Cadena forward (proteger srv-hmi)

### B.1 Tabla de reglas

| # | Origen → destino | Protocolo / puerto | Acción | Motivo |
|---|---|---|---|---|
| 1 | cualquiera | ct state established,related | accept | Respuestas |
| 2 | cliente → srv-hmi | tcp/8080 | accept | Servicio web |
| 3 | cliente → srv-hmi | icmp echo-request | accept | Ping |
| | resto EXT↔LAN | | drop (policy) | Denegar por defecto |

### B.2 Comandos

```console
root@dmz-vpn:~# sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'
root@dmz-vpn:~# sudo nft add rule inet practica forward ct state established,related accept
root@dmz-vpn:~# sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
root@dmz-vpn:~# sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
root@dmz-vpn:~# sudo nft add chain inet practica forward '{ policy drop ; }'
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 8
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
        }
}
root@dmz-vpn:~# 
```

Resultados desde cliente:

```console
root@cliente:~/vpn-torrent# nmap -Pn -p 22,80,1194 203.0.113.10
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 12:35 +0000
Nmap scan report for 203.0.113.10
Host is up (0.0032s latency).

PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   filtered http
1194/tcp filtered openvpn
MAC Address: 08:00:27:D0:5E:5A (Oracle VirtualBox virtual NIC)

Nmap done: 1 IP address (1 host up) scanned in 1.95 seconds
root@cliente:~/vpn-torrent# 
```

### B.3 Qué pasa sin la regla de estado

**[srv-hmi]:**

```console
srv-hmi@srv-hmi:~$ sudo tcpdump -ni any tcp port 8080
[sudo: authenticate] Password:
tcpdump: WARNING: any: That device doesn't support promiscuous mode
(Promiscuous mode not supported on the "any" device)
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on any, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144 bytes
```

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 8
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
        }
}
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 8
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
        }
}
root@dmz-vpn:~# 
```

```console
root@dmz-vpn:~# sudo nft delete rule inet practica forward handle 8
root@dmz-vpn:~# 
```

**[cliente]:**

```console
root@cliente:~/vpn-torrent# curl -m5 http://10.0.20.20:8080/
curl: (28) Connection timed out after 5000 milliseconds
root@cliente:~/vpn-torrent# 
```

Cliente: timeout (`curl: (28) Connection timed out`).

tcpdump en srv-hmi: el SYN sí llega y srv-hmi responde con SYN-ACK; ambos se repiten (retransmisiones) sin que llegue el ACK final.

Por qué: el SYN pasa por la regla 2, pero el SYN-ACK de vuelta (origen srv-hmi) no coincide con ninguna regla y cae en la policy drop en el cortafuegos. El cliente nunca ve la respuesta.

Reparar (insertar **al principio**):

```console
root@dmz-vpn:~# sudo nft insert rule inet practica forward ct state established,related accept
root@dmz-vpn:~# 
```

### B.4 DROP frente a REJECT

#### Prueba 1: DROP

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 drop
```

**[cliente]:**

```console
root@cliente:~/vpn-torrent# time curl -m5 http://10.0.20.20:22/
curl: (28) Connection timed out after 5000 milliseconds

real    0m5,454s
user    0m0,008s
sys     0m0,006s
root@cliente:~/vpn-torrent# 
```

```console
root@cliente:~/vpn-torrent# sudo nmap -Pn -p 22 10.0.20.20
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 13:14 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
22/tcp filtered ssh

Nmap done: 1 IP address (1 host up) scanned in 2.73 seconds
root@cliente:~/vpn-torrent# 
```

Borrar la regla antes de pasar a la siguiente:

```console
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 drop # handle 12
        }
}
root@dmz-vpn:~# sudo nft delete rule inet practica forward handle 12
```

#### Prueba 2: REJECT

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject
```

**[cliente]:**

```console
root@cliente:~/vpn-torrent# time curl -m5 http://10.0.20.20:22/
curl: (28) Connection timed out after 5000 milliseconds

real    0m5,455s
user    0m0,006s
sys     0m0,006s
root@cliente:~/vpn-torrent# sudo nmap -Pn -p 22 10.0.20.20
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 13:21 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
22/tcp filtered ssh

Nmap done: 1 IP address (1 host up) scanned in 2.62 seconds
root@cliente:~/vpn-torrent# 
```

Borrar la regla antes de pasar a la siguiente:

```console
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 reject with icmp port-unreachable # handle 14
        }
}
root@dmz-vpn:~# sudo nft delete rule inet practica forward handle 14
root@dmz-vpn:~# 
```

#### Prueba 3: REJECT WITH TCP RESET

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft replace rule inet practica forward handle 15 ip daddr 10.0.20.20 tcp dport 22 counter reject with tcp reset
```

**[cliente]:**

```console
root@cliente:~/vpn-torrent# time curl -m5 http://10.0.20.20:22/
curl: (28) Connection timed out after 5000 milliseconds

real    0m5,445s
user    0m0,008s
sys     0m0,002s
root@cliente:~/vpn-torrent# sudo nmap -Pn -p 22 10.0.20.20
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 13:45 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
22/tcp closed ssh

Nmap done: 1 IP address (1 host up) scanned in 2.55 seconds
root@cliente:~/vpn-torrent# 
```

Borrar la regla antes de avanzar:

```console
root@dmz-vpn:~# sudo nft -a list chain inet practica forward
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 counter packets 0 bytes 0 reject with tcp reset # handle 15
        }
}
root@dmz-vpn:~# sudo nft delete rule inet practica forward handle 15
root@dmz-vpn:~# 
```

| Acción | curl | nmap |
|---|---|---|
| drop | ~5 s hasta el timeout (exit 28) | `filtered` |
| reject (ICMP port-unreachable por defecto) | Inmediato: `Connection refused` | `filtered` (recibe ICMP de error) |
| reject with tcp reset | Inmediato: `Connection refused` | `closed` |

**¿Cuál elegir?**

- **Hacia Internet: drop.** No da información al atacante, ralentiza los escaneos y no genera tráfico de respuesta que se pueda usar en amplificación.
- **Hacia la LAN: `reject` (con tcp reset para TCP).** Los usuarios y administradores reciben un error inmediato, se diagnostica más rápido y no hay timeouts que parezcan averías.

### B.5 Contadores y registro

**[dmz-vpn]:**

```console
root@dmz-vpn:~# sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
```

**[cliente]:**

```console
root@cliente:~/vpn-torrent# sudo nmap -Pn -p 20-30 10.0.20.20
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-24 13:55 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
20/tcp filtered ftp-data
21/tcp filtered ftp
22/tcp filtered ssh
23/tcp filtered telnet
24/tcp filtered priv-mail
25/tcp filtered smtp
26/tcp filtered rsftp
27/tcp filtered nsw-fe
28/tcp filtered unknown
29/tcp filtered msg-icp
30/tcp filtered unknown

Nmap done: 1 IP address (1 host up) scanned in 5.67 seconds
root@cliente:~/vpn-torrent# 
```

Línea de campo:

```text
FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 SRC=203.0.113.50 DST=10.0.20.20 LEN=44 TTL=63 PROTO=TCP SPT=43210 DPT=22 SYN
```

| Campo | Significado |
|---|---|
| IN | Interfaz por la que entró el paquete (EXT) |
| OUT | Interfaz por la que saldría (LAN) |
| SRC | IP origen |
| DST | IP destino |
| PROTO | Protocolo de transporte (TCP/UDP/ICMP) |
| DPT | Puerto de destino (el que se intentaba alcanzar) |

**Qué cuenta el `counter`:** paquetes y bytes que **llegan a esa regla y superan el `limit`**. Como `limit` va antes, el contador **no refleja todo** lo descartado; para el total, pon `counter` antes del `limit`. Si no hay nada en `journalctl`, comprueba que el contador sube (en VM el log del kernel puede no mostrarse).

## 4. Parte C · Fichero y persistencia

`GNU nano 8.7.1 — /root/practica4.nft`

```nft
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
        chain input {
                type filter hook input priority 0; policy drop;
                ct state established,related accept
                iifname "enp0s3" accept
                iifname "lo" accept
                ip saddr 203.0.113.50 tcp dport 22 accept
                icmp type echo-request accept
        }
        chain forward {
                type filter hook forward priority 0; policy drop;
                ct state established,related accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
                limit rate 5/minute log prefix "FW-DROP-FWD: " counter
        }
}
```

Comprueba la sintaxis sin aplicar: `sudo nft -c -f ~/practica4.nft`

```console
root@dmz-vpn:~# sudo nft -c -f ~/practica4.nft
```

Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.

Fichero con el error (falta `{` tras `chain input`):

```nft
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
        chain input
                type filter hook input priority 0; policy drop;
                ct state established,related accept
                iifname "enp0s3" accept
                iifname "lo" accept
                ip saddr 203.0.113.50 tcp dport 22 accept
                icmp type echo-request accept
        }
        chain forward {
                type filter hook forward priority 0; policy drop;
                ct state established,related accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
                limit rate 5/minute log prefix "FW-DROP-FWD: " counter
        }
}
```

```console
root@dmz-vpn:~# sudo nft -c -f ~/practica4.nft
/root/practica4.nft:5:13-13: Error: syntax error, unexpected newline, expecting '{'
        chain input
                   ^

/root/practica4.nft:6:3-6: Error: syntax error, unexpected type
                type filter hook input priority 0; policy drop;
                ^^^^

/root/practica4.nft:6:38-43: Error: syntax error, unexpected policy
                type filter hook input priority 0; policy drop;
                                                   ^^^^^^

/root/practica4.nft:7:6-10: Error: syntax error, unexpected state, expecting timeout or expectation or helper
                ct state established,related accept
                   ^^^^^

/root/practica4.nft:8:3-9: Error: syntax error, unexpected iifname
                iifname "enp0s3" accept
                ^^^^^^^

/root/practica4.nft:9:3-9: Error: syntax error, unexpected iifname
                iifname "lo" accept
                ^^^^^^^

/root/practica4.nft:10:3-4: Error: syntax error, unexpected ip
                ip saddr 203.0.113.50 tcp dport 22 accept
                ^^

/root/practica4.nft:11:3-6: Error: syntax error, unexpected icmp
                icmp type echo-request accept
                ^^^^

/root/practica4.nft:13:16-16: Error: syntax error, unexpected '{', expecting string or last
        chain forward {
                      ^

/root/practica4.nft:14:3-6: Error: syntax error, unexpected type
                type filter hook forward priority 0; policy drop;
                ^^^^
```

Fichero corregido:

```nft
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
        chain input {
                type filter hook input priority 0; policy drop;
                ct state established,related accept
                iifname "enp0s3" accept
                iifname "lo" accept
                ip saddr 203.0.113.50 tcp dport 22 accept
                icmp type echo-request accept
        }
        chain forward {
                type filter hook forward priority 0; policy drop;
                ct state established,related accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
                limit rate 5/minute log prefix "FW-DROP-FWD: " counter
        }
}
```

(Corregido)

```console
root@dmz-vpn:~# sudo nft -c -f ~/practica4.nft
root@dmz-vpn:~# sudo nft -f ~/practica4.nft
root@dmz-vpn:~# 
```

Ventaja de cargar el fichero entero: se aplica de forma atómica (todo o nada, sin estados intermedios con reglas a medias), es reproducible, versionable y documentable, y sobrevive a reinicios si se guarda en `/etc/nftables.conf` y se activa `systemctl enable nftables`.

## 5. Parte D · Caza de errores (roto.nft)

| # | Síntoma desde cliente | Cómo se descubre | Causa | Arreglo |
|---|---|---|---|---|
| 1 | Al cargar, pierdes la gestión desde el anfitrión | Desde la consola de VirtualBox; el listado no tiene regla para enp0s3 | input con policy drop sin aceptar la interfaz de gestión (ni lo) | `iifname "enp0s3" accept` y `iifname "lo" accept` |
| 2 | SSH/nmap al 22: filtered | `nft list ruleset`: contador de la regla SSH a 0; el de la policy sube | `iifname $LAN`: el cliente llega por EXT, no por LAN | `iifname $EXT ip saddr $CLIENTE tcp dport 22 accept` |
| 3 | La web 8080 no responde (timeout); ping a dmz-vpn sí funciona | Contador de `ip saddr 203.0.113.0/24 ... drop` sube; el de accept queda a 0 | Orden: el drop del /24 va antes del accept y el primer veredicto gana (el cliente está dentro del /24) | Quitar el drop o ponerlo después del accept |
| 4 | Tras arreglar el 3: sigue el timeout | tcpdump en srv-hmi: llega el SYN y se ve salir SYN-ACK repetido | Falta `ct state established,related accept` en forward: la respuesta se descarta | Insertar la regla de estado al principio de forward |
| 5 | (Si se pretendía hacer ping a srv-hmi) sin respuesta | Contador de policy sube con ICMP | No hay regla ICMP en forward (el ping a dmz-vpn sí está en input) | `ip saddr $CLIENTE ip daddr $HMI icmp type echo-request accept` |

## Preguntas de reflexión

**1. ¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?**

- Porque el tráfico hacia srv-hmi no va dirigido a dmz-vpn, la atraviesa. `input` solo ve paquetes destinados a la propia máquina.

**2. ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.**

- Significa que se aplica la primera regla que coincide con un veredicto terminal y no se siguen evaluando las demás. Ejemplo: en `roto.nft`, el drop del /24 anulaba el `accept` posterior del cliente.

**3. En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?**

- Tcpdump. Porque, sin él, el cliente solo ve un timeout y no sabría qué ha fallado.

**4. ¿Qué diferencia hay entre nmap mostrando filtered y closed? ¿Qué información le das a un atacante en cada caso?**

- filtered = sin respuesta o ICMP de error, no se sabe si hay servicio (poca información).
- closed = respuesta RST, el host está vivo y el puerto cerrado (confirma que el equipo existe y la política).
- Es mejor dar poca información hacia fuera.

**5. Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?**

- Habría que añadir una regla en forward y actualizar el fichero. Si se olvida, el servicio funciona en local pero queda inaccesible (policy drop, timeouts).

**6. ¿Por qué se comprueba un fichero con `nft -c` antes de cargarlo?**

- Porque `nft -c` detecta errores de sintaxis sin aplicar.
