# Documentación Técnica

# NovaSys Lab - Infraestructura Empresarial Virtual

---

# 1. Introducción

**NovaSys Lab** es un laboratorio empresarial virtual diseñado para simular una infraestructura tecnológica utilizada en organizaciones reales.

El proyecto integra diferentes servicios de administración, seguridad, almacenamiento, publicación web y monitoreo, utilizando máquinas virtuales con sistemas operativos Windows Server y Linux.

La infraestructura fue desarrollada con el objetivo de aplicar los conocimientos adquiridos durante el curso de Administración de Servidores y complementarlos mediante la implementación de tecnologías adicionales como **pfSense**, **Apache**, **PostgreSQL** y **Zabbix**.

El laboratorio permite comprender la interacción entre diferentes servicios empresariales y la importancia de una correcta administración de servidores dentro de una red corporativa.

---

# 2. Objetivos

## Objetivo general

Implementar una infraestructura empresarial virtual funcional que integre servicios de red, administración, almacenamiento, publicación web y monitoreo centralizado.

## Objetivos específicos

- Implementar un firewall para administrar la comunicación de la red mediante pfSense.
- Configurar un controlador de dominio mediante Active Directory.
- Implementar el servicio DNS para la resolución de nombres dentro del dominio.
- Administrar usuarios y equipos mediante Directivas de Grupo (GPO).
- Implementar un servidor de archivos con SMB y permisos NTFS.
- Crear un servidor web utilizando Apache y HTTPS.
- Implementar una plataforma de monitoreo mediante Zabbix.
- Centralizar la administración y supervisión de los equipos de la infraestructura.

---

# 3. Arquitectura del laboratorio

La infraestructura fue implementada mediante máquinas virtuales utilizando **VMware Workstation**, simulando un entorno empresarial compuesto por diferentes servidores y estaciones de trabajo.

Cada máquina virtual cumple una función específica dentro de la organización, permitiendo separar responsabilidades y facilitar la administración de los servicios.

La arquitectura implementada está compuesta por:

| Equipo |                  Función principal                |
|--------|---------------------------------------------------|
| FW01   | Firewall y puerta de enlace de la infraestructura |
| DC01   | Controlador de dominio, Active Directory y DNS    |
| CLTO01 | Equipo cliente perteneciente al dominio           |
| FS01   | Servidor de archivos mediante SMB y permisos NTFS |
| WEB01  | Servidor web Apache con HTTPS                     |
| MON01  | Servidor de monitoreo mediante Zabbix             |

---

# 4. Topología de red

La infraestructura utiliza una red interna empresarial donde todos los servidores y clientes se comunican mediante el firewall principal.

El diseño general de la red es el siguiente:

```
                    Internet
                       |
                       |
                    [ FW01 ]
                   pfSense
                       |
                       |
              Red LAN 10.10.10.0/24
                       |
    ------------------------------------------------
    |              |              |        |        |
  DC01           FS01          WEB01    MON01   CLTO01
 Windows       Windows        Ubuntu   Ubuntu  Windows
 Server        Server         Apache   Zabbix  Cliente
 AD + DNS      SMB           HTTPS     Monitor Dominio
```

## Flujo de comunicación

- **FW01** controla la comunicación entre la red interna e Internet.
- **DC01** proporciona los servicios de autenticación mediante Active Directory y resolución de nombres mediante DNS.
- **CLTO01** se conecta al dominio administrado por DC01.
- **FS01** proporciona almacenamiento compartido y controla los accesos mediante permisos.
- **WEB01** aloja contenido web accesible mediante HTTP/HTTPS.
- **MON01** supervisa los equipos mediante Zabbix y recopila métricas utilizando agentes.

---

# 5. Direccionamiento IP

La infraestructura utiliza direccionamiento IP estático para los servidores principales, permitiendo una administración más sencilla y evitando cambios de dirección que puedan afectar la comunicación entre servicios.

| Equipo | Dirección IP | Sistema Operativo |        Función         |
|--------|--------------|-------------------|------------------------|
| FW01   | 10.10.10.1   | pfSense           | Firewall / Gateway     |
| DC01   | 10.10.10.10  | Windows Server    | Active Directory y DNS |
| CLTO01 | 10.10.10.101  | Windows Cliente   | Equipo del dominio     |
| FS01   | 10.10.10.20  | Windows Server    | Servidor de archivos   |
| WEB01  | 10.10.10.30  | Ubuntu Server     | Apache + HTTPS         |
| MON01  | 10.10.10.40  | Ubuntu Server     | Zabbix Monitoring      |

---

# 6. Inventario de máquinas virtuales

A continuación se detallan las máquinas virtuales utilizadas para la implementación de la infraestructura.

| Equipo | Sistema Operativo | CPU | RAM | Almacenamiento |                        Rol                     |
|--------|-------------------|-----|-----|----------------|------------------------------------------------|
| FW01   | pfSense           |  2  |  2  |      20GB      | Firewall y Gateway                             |
| DC01   | Windows Server    |  6  |  4  |      80GB      | Controlador de dominio, Active Directory y DNS |
| CLTO01 | Windows Cliente   |  4  |  2  |      60GB      | Estación de trabajo del usuario                |
| FS01   | Windows Server    |  4  |  2  |    60/100GB    | Servidor de archivos SMB                       |
| WEB01  | Ubuntu Server     |  2  |  2  |      40GB      | Servidor web Apache + HTTPS                    |
| MON01  | Ubuntu Server     |  4  |  2  |      30GB      | Servidor de monitoreo Zabbix                   |

> Los recursos asignados pueden variar según la disponibilidad del equipo físico utilizado para ejecutar el entorno virtual.

---

# 7. Descripción de servidores

## 7.1 FW01 - Firewall principal (pfSense)

**Sistema operativo:** pfSense

**Función principal:**

FW01 actúa como el punto central de seguridad y comunicación de la infraestructura.

Se encarga de administrar el tráfico entre la red interna y las conexiones externas, aplicando reglas de acceso y proporcionando servicios básicos de red.

### Servicios implementados:

- Configuración de interfaces WAN y LAN.
- Servicio DHCP para la red interna.
- Reglas de firewall.
- Puerta de enlace para los equipos de la infraestructura.

### Funciones dentro del laboratorio:

- Controlar la comunicación entre redes.
- Permitir la salida hacia Internet.
- Administrar el tráfico interno.
- Servir como punto principal de conexión para los servidores.

### Evidencia de implementación

La consola de pfSense muestra la correcta instalación del firewall FW01 y la configuración inicial de sus interfaces de red:

- WAN configurada mediante DHCP.
- LAN configurada con la red interna 10.10.10.0/24.
- Dirección IP del Gateway interno: 10.10.10.1.

![Configuración inicial de pfSense](../capturas/01-pfsense-consola.png)
![Dashboard 1](../Capturas/02-pfsense-dashboard.png)
![Dashboard 2](../Capturas/03-pfsense-dashboard.png)
![DHCP](../Capturas/04-pfsense-dhcp.png)
---

## 7.2 DC01 - Controlador de dominio

**Sistema operativo:** Windows Server

**Función principal:**

DC01 es el servidor encargado de administrar la identidad de los usuarios y equipos dentro de la organización mediante Active Directory.

### Servicios implementados:

- Active Directory Domain Services (AD DS).
- DNS.
- Directivas de Grupo (GPO).

### Funciones dentro del laboratorio:

- Creación y administración de usuarios.
- Organización de equipos mediante dominio.
- Aplicación de políticas centralizadas.
- Resolución de nombres mediante DNS.
- Autenticación de usuarios dentro de la red.

### Evidencias de implementación

DC01 fue configurado como controlador de dominio mediante Active Directory Domain Services, incorporando servicios de autenticación, resolución de nombres DNS y administración centralizada mediante GPO.

![Active Directory](../capturas/06-active-directory.png)

![DNS](../capturas/07-dns.png)

![GPO](../capturas/08-gpo.png)

---

## 7.3 CLTO01 - Equipo cliente del dominio

**Sistema operativo:** Windows Cliente

**Función principal:**

CLTO01 representa una estación de trabajo perteneciente a un empleado dentro de la organización.

Este equipo fue utilizado para validar la integración con el dominio y comprobar el funcionamiento de los servicios implementados en los servidores.

### Funciones dentro del laboratorio:

- Unión al dominio administrado por DC01.
- Autenticación mediante usuarios creados en Active Directory.
- Aplicación de Directivas de Grupo (GPO).
- Acceso a recursos compartidos del servidor FS01.
- Validación de permisos según el usuario autenticado.

CLTO01 permitió comprobar que los usuarios podían acceder a los recursos autorizados y que las configuraciones administradas desde el dominio se aplicaban correctamente.

### Evidencias de integración al dominio

CLTO01 fue unido al dominio empresarial para validar la autenticación centralizada mediante Active Directory.

![Equipo unido al dominio](../capturas/09-clto01-dominio.png)

El inicio de sesión fue realizado utilizando usuarios administrados desde Active Directory.

![Usuario del dominio](../capturas/10-clto01-usuario.png)

---

## 7.4 FS01 - Servidor de archivos

**Sistema operativo:** Windows Server

**Función principal:**

FS01 proporciona almacenamiento centralizado para la organización mediante recursos compartidos utilizando el protocolo **SMB (Server Message Block)**.

### Servicios implementados:

- Servicio SMB.
- Carpetas compartidas.
- Permisos de compartición.
- Permisos NTFS.
- Integración con Active Directory.

### Administración de permisos:

Para controlar el acceso a la información se utilizaron grupos de Active Directory.

Ejemplo de organización:

|   Grupo  |        Recurso asignado      |
|----------|------------------------------|
| Sistemas | Carpeta del área de Sistemas |
| Ventas   | Carpeta del área de Ventas   |

Los permisos fueron asignados a grupos y no directamente a usuarios, permitiendo una administración más sencilla y escalable.

### Validaciones realizadas:

- Usuarios accediendo únicamente a su carpeta correspondiente.
- Restricción de acceso a carpetas de otras áreas.
- Correcta aplicación de permisos NTFS.
- Acceso mediante cuentas del dominio.

### Evidencias de implementación

FS01 fue configurado como servidor de archivos utilizando SMB y permisos NTFS integrados con Active Directory.

![Carpetas compartidas FS01](../capturas/11-fs01-carpetas-compartidas.png)

Los permisos fueron administrados mediante grupos de seguridad para controlar el acceso a los recursos.

![Permisos NTFS](../capturas/12-fs01-permisos-ntfs.png)

Finalmente se realizaron pruebas desde CLTO01 para verificar que cada usuario únicamente pudiera acceder a los recursos autorizados.

![Prueba de acceso](../capturas/13-fs01-prueba-acceso.png)

---

## 7.5 WEB01 - Servidor web

**Sistema operativo:** Ubuntu Server

**Función principal:**

WEB01 es el servidor encargado de alojar y publicar contenido web dentro de la infraestructura empresarial.

### Servicios implementados:

- Nginx como servidor web.
- Página web desarrollada en HTML.
- Certificado SSL/TLS.
- Acceso mediante HTTPS.

### Funciones dentro del laboratorio:

- Publicación de contenido web mediante Nginx.
- Administración del servicio web.
- Configuración de conexiones seguras mediante HTTPS.
- Validación del acceso desde equipos cliente.

### Evidencias de implementación

El servicio Nginx fue verificado mediante el estado del servicio dentro del servidor WEB01.

![Estado del servicio Nginx](../capturas/14-web01-nginx.png)

Finalmente, se comprobó el acceso mediante HTTPS utilizando el certificado SSL/TLS configurado en el servidor.

![Certificado HTTPS](../capturas/15-web01-https-certificado.png)

La implementación de HTTPS permitió establecer una comunicación cifrada entre los usuarios y el servidor web, mejorando la seguridad de la comunicación y reduciendo advertencias de conexión insegura en el navegador.
---

## 7.6 MON01 - Servidor de monitoreo

**Sistema operativo:** Ubuntu Server

**Función principal:**

MON01 centraliza el monitoreo de la infraestructura mediante la plataforma **Zabbix**.

Su objetivo es recopilar información del estado de los equipos y mostrar métricas mediante una interfaz web.

### Servicios implementados:

- Zabbix Server.
- Zabbix Frontend.
- PostgreSQL.
- Apache HTTP Server.
- PHP.
- Zabbix Agent 2.

### Funciones dentro del laboratorio:

- Supervisión del estado de los servidores.
- Recolección de métricas del sistema.
- Monitoreo de CPU, memoria y almacenamiento.
- Visualización de disponibilidad de equipos.
- Administración centralizada del monitoreo.

### Equipo monitoreado:

Actualmente se integró:

- **DC01 mediante Zabbix Agent 2**.

La comunicación permitió visualizar métricas del sistema operativo Windows utilizando la plantilla **Windows by Zabbix Agent**.

### Evidencias de implementación

La interfaz web de Zabbix fue configurada correctamente para la administración del sistema de monitoreo.

![Inicio de sesión Zabbix](../capturas/16-mon01-zabbix-login.png)

El dashboard principal permite visualizar el estado general de la infraestructura monitoreada.

![Dashboard Zabbix](../capturas/17-mon01-dashboard.png)

El servidor DC01 fue integrado mediante Zabbix Agent 2, permitiendo la recopilación de métricas del sistema operativo.

![DC01 monitorizado](../capturas/18-mon01-dc01-monitorizado.png)

---

# 8. Servicios implementados

La infraestructura implementada integra diferentes servicios orientados a la administración, seguridad, almacenamiento, publicación web y monitoreo de una organización empresarial.

|         Servicio          | Servidor |Tecnología utilizada|                            Descripción                             |
|---------------------------|----------|--------------------|--------------------------------------------------------------------|
| Firewall                  | FW01     | pfSense            | Control de tráfico de red, reglas de seguridad y Gateway principal |
| DHCP                      | FW01     | pfSense            | Asignación automática de direcciones IP dentro de la red LAN       |
| Directorio empresarial    | DC01     | Active Directory   | Administración centralizada de usuarios, equipos y autenticación   |
| Resolución de nombres     | DC01     | DNS                | Traducción de nombres de dominio a direcciones IP                  |
| Políticas administrativas | DC01     | GPO                | Configuración centralizada de equipos y usuarios                   |
| Servidor de archivos      | FS01     | SMB                | Compartición de recursos dentro de la red empresarial              |
| Control de acceso         | FS01     | NTFS               | Administración de permisos sobre archivos y carpetas               |
| Servidor web              | WEB01    | Apache HTTP Server | Publicación de contenido web                                       |
| Lenguaje web              | WEB01    | HTML               | Desarrollo de la página web alojada                                |
| Seguridad web             | WEB01    | SSL/TLS - HTTPS    | Cifrado de comunicación entre cliente y servidor                   |
| Base de datos             | MON01    | PostgreSQL         | Almacenamiento de información utilizada por Zabbix                 |
| Monitoreo                 | MON01    | Zabbix             | Supervisión centralizada de servidores y métricas                  |
| Agente de monitoreo       | DC01     | Zabbix Agent 2     | Envío de información del sistema hacia Zabbix                      |

---

# 9. Seguridad y administración de accesos

La infraestructura implementa diferentes mecanismos de seguridad para controlar el acceso y proteger los recursos.

## 9.1 Administración mediante Active Directory

Los usuarios y equipos fueron administrados mediante un dominio centralizado utilizando Active Directory.

Esto permitió:

- Crear usuarios organizados por áreas.
- Administrar autenticación desde un servidor central.
- Aplicar configuraciones mediante GPO.
- Facilitar la administración de equipos pertenecientes al dominio.

---

## 9.2 Control de permisos mediante grupos

En el servidor FS01 se implementó un modelo de permisos basado en grupos de seguridad.

Los permisos fueron asignados a grupos de Active Directory en lugar de usuarios individuales.

Beneficios:

- Mayor facilidad de administración.
- Reducción de errores al modificar permisos.
- Mejor organización de los recursos compartidos.
- Escalabilidad para agregar nuevos usuarios.

---

## 9.3 Seguridad del servidor web

El servidor WEB01 implementó HTTPS mediante certificado SSL/TLS.

Esto permitió:

- Cifrar la comunicación entre usuario y servidor.
- Proteger la transferencia de información.
- Evitar advertencias de conexión insegura.
- Simular una configuración utilizada en ambientes reales.

---

## 9.4 Monitoreo de infraestructura

Mediante Zabbix se implementó supervisión continua de los equipos.

El monitoreo permite:

- Detectar cambios en disponibilidad.
- Revisar consumo de recursos.
- Identificar posibles problemas de rendimiento.
- Centralizar información de los servidores.

---

# 10. Pruebas realizadas

Durante la implementación se realizaron diferentes pruebas para validar el correcto funcionamiento de los servicios y la comunicación entre los equipos de la infraestructura.

---

## 10.1 Pruebas de conectividad

Se verificó la comunicación entre las máquinas virtuales mediante pruebas de red.

Validaciones realizadas:

- Comunicación entre servidores y clientes.
- Conectividad hacia el Gateway proporcionado por FW01.
- Acceso a Internet desde la red interna.
- Resolución de nombres mediante DNS.

---

## 10.2 Pruebas de dominio y Active Directory

Se validó el funcionamiento del dominio empresarial.

Pruebas realizadas:

- Unión del equipo CLTO01 al dominio.
- Inicio de sesión con usuarios creados en Active Directory.
- Verificación de autenticación centralizada.
- Aplicación correcta de Directivas de Grupo.

---

## 10.3 Pruebas del servidor de archivos

Se realizaron pruebas de acceso a los recursos compartidos administrados por FS01.

Validaciones realizadas:

- Acceso mediante usuarios del dominio.
- Visualización correcta de carpetas compartidas.
- Aplicación de permisos NTFS.
- Restricción de acceso entre diferentes áreas de la organización.

---

## 10.4 Pruebas del servidor web

Se verificó el funcionamiento del servicio web alojado en WEB01.

Pruebas realizadas:

- Acceso mediante navegador web.
- Carga correcta de la página HTML.
- Funcionamiento del servidor Apache.
- Acceso mediante HTTPS.
- Validación del certificado SSL/TLS.

---

## 10.5 Pruebas del sistema de monitoreo

Se validó la comunicación entre MON01 y los equipos supervisados mediante Zabbix.

Pruebas realizadas:

- Registro del host DC01 en Zabbix.
- Instalación y configuración de Zabbix Agent 2.
- Comunicación entre agente y servidor.
- Asociación de plantilla Windows by Zabbix Agent.
- Recepción de métricas del sistema.
- Visualización de disponibilidad del equipo.

---

# 11. Futuras mejoras

Aunque la infraestructura implementada cumple con los objetivos planteados, existen diferentes mejoras que podrían incorporarse para acercarla aún más a un entorno empresarial real.

## Mejoras de seguridad

- Implementación de certificados SSL mediante una autoridad certificadora interna.
- Configuración de VPN para acceso remoto seguro.
- Implementación de políticas de contraseña más avanzadas.
- Configuración de auditoría de eventos en Windows Server.

## Mejoras de infraestructura

- Implementación de un segundo controlador de dominio para alta disponibilidad.
- Configuración de RAID en servidores de almacenamiento.
- Implementación de copias de seguridad automatizadas.
- Separación de redes mediante VLAN.

## Mejoras de monitoreo

- Agregar monitoreo de todos los servidores de la infraestructura.
- Configurar alertas por correo electrónico.
- Crear paneles personalizados en Zabbix.
- Implementar monitoreo de servicios específicos.

## Nuevos servicios posibles

- Implementación de un servidor de correo.
- Configuración de un servidor FTP/SFTP.
- Implementación de contenedores mediante Docker.
- Implementación de una plataforma de gestión de logs.
- Automatización de tareas administrativas mediante scripts.

---

# Conclusión de la documentación

El laboratorio **NovaSys Lab** representa una infraestructura empresarial virtual funcional que integra servicios esenciales utilizados en organizaciones reales.

La implementación permitió aplicar conceptos de administración de servidores, redes, seguridad, almacenamiento y monitoreo, logrando una arquitectura donde cada servicio cumple una función específica dentro del entorno.

El proyecto puede continuar evolucionando mediante la incorporación de nuevos servicios y mejoras orientadas a disponibilidad, seguridad y automatización.