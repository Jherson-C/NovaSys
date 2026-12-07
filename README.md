# NovaSys Lab

## Acerca del proyecto

NovaSys Lab es un laboratorio personal desarrollado con el objetivo de aplicar y ampliar los conocimientos adquiridos durante el curso de Sistemas Operativos.

Aunque el curso estuvo enfocado principalmente en Windows Server 2022 (Active Directory, DNS, GPO, DHCP y FTP), este proyecto incorpora tecnologías adicionales utilizadas en entornos empresariales, permitiendo construir una infraestructura virtual más completa y cercana a un escenario real.

La infraestructura fue implementada utilizando máquinas virtuales y está compuesta por servidores Windows y Linux, integrando servicios de autenticación, almacenamiento, publicación web, firewall y monitoreo centralizado.

---

## Objetivos

* Aplicar los conocimientos adquiridos durante el curso.
* Aprender tecnologías no abordadas en clase mediante investigación y práctica.
* Diseñar una infraestructura empresarial virtual.
* Centralizar la administración de usuarios y equipos.
* Implementar un sistema de monitoreo para la infraestructura.

---

## Infraestructura implementada

| Servidor   | Función                                              |
| ---------- | ---------------------------------------------------- |
| **FW01**   | Firewall y enrutamiento mediante pfSense             |
| **DC01**   | Controlador de Dominio (Active Directory, DNS y GPO) |
| **CLTO01** | Equipo cliente unido al dominio                      |
| **FS01**   | Servidor de archivos con SMB y permisos NTFS         |
| **WEB01**  | Servidor web Linux con Nginx y HTTPS                |
| **MON01**  | Servidor de monitoreo con Zabbix                     |

---

## Topología de red

```mermaid
flowchart TB
  INET((Internet)) --- FW01["FW01 · pfSense<br/>10.10.10.1<br/>Firewall, gateway y DHCP"]
  FW01 --- LAN{{"Red LAN 10.10.10.0/24"}}
  LAN --- DC01["DC01 · Windows Server<br/>10.10.10.10<br/>Active Directory, DNS, GPO"]
  LAN --- FS01["FS01 · Windows Server<br/>10.10.10.20<br/>SMB + permisos NTFS"]
  LAN --- WEB01["WEB01 · Ubuntu Server<br/>10.10.10.30<br/>Nginx + HTTPS"]
  LAN --- MON01["MON01 · Ubuntu Server<br/>10.10.10.40<br/>Zabbix + PostgreSQL"]
  LAN --- CLTO01["CLTO01 · Windows 11<br/>10.10.10.101<br/>Cliente del dominio"]
```

---

## Capturas

| pfSense | Active Directory | Zabbix |
|---|---|---|
| ![Dashboard de pfSense](Capturas/02-pfsense-dashboard.png) | ![Active Directory](Capturas/06-active-directory.png) | ![Dashboard de Zabbix](Capturas/17-mon01-dashboard.png) |

Las 18 capturas, servidor por servidor, están en la [documentación técnica](Documentacion/Documentacion.md).

---

## Tecnologías utilizadas

### Virtualización

* VMware Workstation

### Sistemas Operativos

* Windows Server 2025
* Windows 11
* Ubuntu Server

### Servicios

* Active Directory
* DNS
* Group Policy (GPO)
* SMB
* Nginx
* HTTPS (SSL/TLS)
* PostgreSQL
* Zabbix Server
* Zabbix Agent 2
* pfSense

---

## Funcionalidades implementadas

* Firewall y administración de la red mediante pfSense.
* Dominio de Active Directory.
* Resolución de nombres mediante DNS.
* Administración centralizada mediante GPO.
* Compartición de archivos con permisos NTFS.
* Publicación de una página web mediante Nginx.
* HTTPS en la intranet (`intranet.ad.novasys.local`) con un certificado emitido por una autoridad certificadora propia, **NovaSys-CA**.
* Monitoreo de servidores mediante Zabbix.
* Supervisión de equipos Windows desde un servidor Linux.

---

## Documentación

Este repositorio incluye:

* [Bitácora de implementación](Documentacion/Bitacora.md) del proyecto.
* [Documentación técnica](Documentacion/Documentacion.md) de la infraestructura: topología, direccionamiento IP, servidores y pruebas.
* Diagrama de red (arriba).
* [Capturas de pantalla](Capturas/) como evidencia de cada servicio.

---

## Estado del proyecto

Proyecto funcional.

Actualmente la infraestructura cuenta con monitoreo operativo mediante Zabbix y todos los servidores implementados se encuentran funcionando correctamente.

---

## Próximas mejoras

* Implementar VPN para acceso remoto seguro.
* Incorporar un servidor de copias de seguridad.
* Integrar Grafana para visualización avanzada de métricas.
* Implementar Docker para nuevos servicios.
* Automatizar tareas administrativas mediante scripts.

---

## Autor

Proyecto desarrollado por **Jherson** como laboratorio personal para el aprendizaje y práctica de administración de infraestructura TI.
