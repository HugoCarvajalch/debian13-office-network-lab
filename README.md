<div align="center">

# Red de oficina con routers Debian 13

**Infraestructura de red multi-sede virtualizada: enrutamiento, NAT y DHCP con routers Debian 13 y clientes Windows 11.**

![Debian 13](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![nftables](https://img.shields.io/badge/firewall-nftables-333333?logo=linux&logoColor=white)
![Kea DHCP](https://img.shields.io/badge/DHCP-Kea%20DHCPv4-0A6EBD)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?logo=vmware&logoColor=white)
![Estado](https://img.shields.io/badge/estado-completado-2ea44f)

[Topología](#topología) · [Direccionamiento](#direccionamiento) · [Configuración](#configuración) · [Verificación](#verificación) · [Seguridad](#análisis-de-seguridad-y-mejoras)

</div>

---

## Descripción

Simulación de la red de una empresa con **tres segmentos**: una red troncal con salida a Internet y dos oficinas. Cada segmento tiene su propio router **Debian 13**, que ofrece:

- **DHCP** a sus clientes, con **Kea DHCPv4**.
- **NAT** hacia la red superior, con **nftables**.
- **Enrutamiento estático** para que todas las oficinas se comuniquen entre sí.

Los clientes son equipos **Windows 11** que reciben su configuración por DHCP.

## Topología

<div align="center">
<img src="docs/topologia.png" alt="Topología de la red" width="720">
</div>

```mermaid
flowchart TB
    INET(("Internet"))
    R4["RouEx4<br/>router principal<br/>ens32: DHCP (NAT VMware)<br/>ens33: 192.168.100.1"]
    R5["RouEx5<br/>192.168.100.5 / 192.168.5.1"]
    R6["RouEx6<br/>192.168.100.6 / 192.168.6.1"]
    W100["W11-100<br/>DHCP .201–.230"]
    W5["W11-5<br/>DHCP .100–.200"]
    W6["W11-6<br/>DHCP .100–.200"]

    INET --- R4
    R4 ---|"VMnet4 · 192.168.100.0/24"| R5
    R4 ---|"VMnet4 · 192.168.100.0/24"| R6
    R4 --- W100
    R5 ---|"VMnet10 · Oficina 5 · 192.168.5.0/24"| W5
    R6 ---|"VMnet11 · Oficina 6 · 192.168.6.0/24"| W6
```

## Direccionamiento

| Equipo | Interfaz externa (`ens32`) | Interfaz interna (`ens33`) | Rol |
|---|---|---|---|
| **RouEx4** | DHCP (NAT de VMware) | `192.168.100.1/24` · VMnet4 | Router principal, NAT a Internet, DHCP de la red troncal |
| **RouEx5** | `192.168.100.5/24` · gw `.100.1` | `192.168.5.1/24` · VMnet10 | Router de la Oficina 5 |
| **RouEx6** | `192.168.100.6/24` · gw `.100.1` | `192.168.6.1/24` · VMnet11 | Router de la Oficina 6 |

| Red | Segmento VMware | Rango DHCP | Puerta de enlace | Cliente |
|---|---|---|---|---|
| Troncal `192.168.100.0/24` | VMnet4 | `.201 – .230` | `192.168.100.1` | W11-100 |
| Oficina 5 `192.168.5.0/24` | VMnet10 | `.100 – .200` | `192.168.5.1` | W11-5 |
| Oficina 6 `192.168.6.0/24` | VMnet11 | `.100 – .200` | `192.168.6.1` | W11-6 |

DNS entregado a los clientes: `8.8.8.8`, `1.1.1.1`.

## Configuración

Los ficheros de cada router están en [`configs/`](configs):

| Fichero | Ruta en el router | Función |
|---|---|---|
| `interfaces` | `/etc/network/interfaces` | Direccionamiento y, en RouEx4, rutas estáticas a las oficinas |
| `kea-dhcp4.conf` | `/etc/kea/kea-dhcp4.conf` | Ámbito DHCP, puerta de enlace y DNS |
| `nftables.conf` | `/etc/nftables.conf` | NAT (masquerade) hacia la red superior |
| `99-ip_forward.conf` | `/etc/sysctl.d/99-ip_forward.conf` | Activa el reenvío IPv4 de forma persistente |

<details>
<summary><b>Pasos de despliegue</b></summary>

1. **Clonar los routers** como clones enlazados a partir de una plantilla Debian 13, con MAC propias y dos adaptadores: externo e interno.
2. **Nombre del equipo** en `/etc/hostname` y `/etc/hosts`.
3. **Red** en `/etc/network/interfaces`, y después `systemctl restart networking`.
4. **DHCP:** instalar `kea-dhcp4-server`, configurar el ámbito y ejecutar `systemctl restart kea-dhcp4-server`.
5. **Reenvío IPv4:** `net.ipv4.ip_forward=1` en `/etc/sysctl.d/` y `sysctl --system`.
6. **NAT con nftables:** configurar `/etc/nftables.conf`, ejecutar `systemctl enable --now nftables` y comprobar que el servicio sigue activo tras reiniciar.
7. **Rutas estáticas** en RouEx4 hacia `192.168.5.0/24` y `192.168.6.0/24`, para que las oficinas se vean entre sí.
8. **Clientes Windows 11** conectados a su VMnet; reciben la IP por DHCP.

</details>

```bash
# Comprobaciones útiles en los routers
ip -br addr
ip route
nft list ruleset
systemctl status kea-dhcp4-server nftables
cat /var/lib/kea/kea-leases4.csv
```

## Verificación

| # | Prueba | Resultado |
|:-:|---|:-:|
| 1 | RouEx4 accede a Internet y se actualiza (`apt update && apt upgrade`) | ✅ |
| 2 | W11-100 recibe IP del rango `.201–.230` y hace ping a RouEx4 | ✅ |
| 3 | W11-100 navega por Internet a través del NAT de RouEx4 | ✅ |
| 4 | El enrutamiento y el NAT siguen activos tras reiniciar el router | ✅ |
| 5 | W11-5 recibe IP de la Oficina 5 y llega a Internet | ✅ |
| 6 | W11-6 recibe IP de la Oficina 6 y llega a Internet | ✅ |
| 7 | W11-100, W11-5 y W11-6 se hacen ping entre sí | ✅ |

La documentación completa, con capturas de cada paso, está en [`docs/documentacion-laboratorio-red-debian13.docx`](docs/documentacion-laboratorio-red-debian13.docx).

## Análisis de seguridad y mejoras

Revisión del diseño con criterio de **hardening** (bastionado), pensando en cómo sería en producción:

| Aspecto | Situación en el laboratorio | Mejora propuesta |
|---|---|---|
| Filtrado | Solo hay tablas NAT, sin cadena `filter` (todo el tráfico reenviado está permitido) | Cadenas `input` y `forward` con `policy drop`, permitiendo solo el tráfico necesario y `ct state established,related` |
| Segmentación | Todas las oficinas se ven entre sí sin restricciones | Reglas entre oficinas según el principio de mínimo privilegio |
| Doble NAT | Las oficinas salen con NAT en su router y otra vez en RouEx4 | Con rutas estáticas en RouEx4 basta un único NAT en el borde, lo que simplifica la trazabilidad y los registros |
| Gestión | Acceso por consola | SSH solo con clave, desde una red de administración |
| DNS | Resolutores públicos | DNS interno con reenvío y filtrado |
| Registros | Contadores nftables | Envío de logs a un servidor central (syslog o SIEM) |

## Estructura del repositorio

```
├── configs/
│   ├── rouex4/    interfaces · kea-dhcp4.conf · nftables.conf · 99-ip_forward.conf
│   ├── rouex5/
│   └── rouex6/
└── docs/
    ├── topologia.png
    └── documentacion-laboratorio-red-debian13.docx
```

---

<div align="center">
<sub>Laboratorio de redes · <a href="https://github.com/HugoCarvajalch">@HugoCarvajalch</a></sub>
</div>
