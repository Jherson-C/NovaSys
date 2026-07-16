# Bitácora de Implementación

## Implementación de un Homelab Empresarial para Administración y Monitoreo de Infraestructura

---

# Objetivo

Diseñar e implementar una infraestructura empresarial virtual con el propósito de aplicar los conocimientos adquiridos durante el curso de Administración de Servidores y ampliar dichos conocimientos mediante la integración de tecnologías no abordadas en clase, como **pfSense**, **Apache**, **PostgreSQL**, **Ubuntu Server** y **Zabbix** para el monitoreo centralizado de la infraestructura.

---

# Fase 1. Creación de la infraestructura virtual

Como primer paso se diseñó la infraestructura que serviría como base para el proyecto. Se crearon las máquinas virtuales necesarias para representar los diferentes servicios de una organización empresarial.

## 1.1 Firewall principal (FW01)

Se creó la máquina virtual **FW01**, utilizando **pfSense** como sistema operativo.

Este servidor fue destinado a administrar la comunicación entre las redes, controlar el acceso mediante reglas de firewall y actuar como puerta de enlace para toda la infraestructura.

## 1.2 Controlador de Dominio (DC01)

Posteriormente se creó el servidor **DC01**, utilizando **Windows Server**.

Este equipo fue destinado a convertirse en el controlador de dominio principal de la organización y alojar los servicios centrales de **Active Directory**.

## 1.3 Equipo cliente (CLTO01)

Se creó la máquina **CLTO01**, la cual representa el equipo de un empleado dentro del dominio.

Este cliente sería utilizado posteriormente para validar el funcionamiento del dominio, las políticas de grupo y los diferentes servicios implementados.

## 1.4 Servidor de archivos (FS01)

Se implementó el servidor **FS01**, destinado a proporcionar almacenamiento centralizado y compartir recursos dentro de la red empresarial.

## 1.5 Servidor Web (WEB01)

Se creó la máquina virtual **WEB01**, destinada a alojar los servicios web requeridos durante el desarrollo del proyecto.

## 1.6 Servidor de Monitoreo (MON01)

Finalmente se implementó **MON01**, basado en **Ubuntu Server**, el cual fue destinado a alojar la plataforma de monitoreo **Zabbix**, encargada de supervisar el estado de los servidores y equipos de la infraestructura.

---

# Fase 2. Configuración inicial de la infraestructura

## 2.1 Configuración de FW01 (pfSense)

Se inició la configuración del firewall **FW01**, utilizando el sistema operativo **pfSense** como dispositivo principal de seguridad de la red.

Las actividades realizadas fueron:

- Configuración de las interfaces de red (**WAN** y **LAN**).
- Asignación de direcciones IP a cada interfaz.
- Configuración de la puerta de enlace (**Gateway**).
- Habilitación del servicio **DHCP** para la red interna.
- Verificación de la conectividad entre las máquinas virtuales.
- Comprobación del acceso a Internet desde la red LAN.

Con esta configuración, **FW01** quedó funcionando como el firewall principal de la infraestructura y como punto central para la comunicación entre los equipos de la red.

---

## 2.2 Configuración de DC01

Una vez establecida la conectividad mediante pfSense, se procedió a configurar el servidor **DC01** con **Windows Server**.

Inicialmente se realizaron las siguientes tareas:

- Configuración de una dirección IP estática.
- Asignación del nombre del servidor (**DC01**).
- Instalación de las actualizaciones necesarias del sistema.
- Verificación de la comunicación con el firewall y los demás equipos de la red.

Con el servidor preparado, quedó listo para la instalación de los servicios de **Active Directory** y los demás roles que formarían parte del proyecto.

---

## 2.3 Implementación de Active Directory en DC01

Con la configuración inicial finalizada, se procedió a instalar el rol **Active Directory Domain Services (AD DS)** en el servidor **DC01**.

Durante esta etapa se realizaron las siguientes actividades:

- Instalación del rol **Active Directory Domain Services**.
- Promoción del servidor como **Controlador de Dominio**.
- Creación del dominio de la organización.
- Configuración de la base de datos de Active Directory y **SYSVOL**.
- Reinicio del servidor para aplicar la configuración.
- Verificación del correcto funcionamiento del dominio.

La implementación de Active Directory permitió centralizar la administración de usuarios, equipos y recursos de la red.

---

## 2.4 Configuración del servicio DNS

Una vez implementado el controlador de dominio, se configuró el servicio **DNS (Domain Name System)**, indispensable para el funcionamiento del dominio.

Las tareas realizadas fueron:

- Instalación del rol DNS.
- Verificación de las zonas de búsqueda directa generadas automáticamente por Active Directory.
- Configuración de los registros necesarios para el dominio.
- Pruebas de resolución de nombres entre los equipos de la infraestructura.

Con esta configuración, los equipos pudieron localizar correctamente los servicios del dominio mediante nombres en lugar de direcciones IP.

---

## 2.5 Configuración de Directivas de Grupo (GPO)

Posteriormente se implementaron las **Directivas de Grupo (Group Policy Objects - GPO)** para administrar de forma centralizada el comportamiento de los equipos y usuarios pertenecientes al dominio.

Las actividades desarrolladas fueron:

- Creación de nuevas políticas de grupo.
- Vinculación de las GPO a las unidades organizativas correspondientes.
- Aplicación de configuraciones administrativas sobre los equipos del dominio.
- Actualización de políticas mediante el comando `gpupdate`.
- Validación de la correcta aplicación de las políticas en los equipos cliente.

La utilización de GPO permitió automatizar configuraciones y mantener una administración uniforme dentro del entorno del dominio.

---

## 2.6 Implementación del servidor de archivos (FS01)

Se implementó el servidor **FS01** utilizando **Windows Server**, con el objetivo de centralizar el almacenamiento de información y administrar el acceso a los recursos compartidos de la organización.

Las actividades realizadas fueron:

- Configuración de una dirección IP estática.
- Integración del servidor al dominio de **Active Directory**.
- Instalación y configuración del servicio **SMB (Server Message Block)** para compartir archivos dentro de la red.
- Creación de carpetas compartidas destinadas a las diferentes áreas de la organización.
- Configuración de permisos de compartición.
- Configuración de permisos **NTFS** para controlar el acceso a los recursos.

Para mejorar la seguridad y organización de la información, se utilizaron grupos de **Active Directory** para administrar los permisos de acceso en lugar de asignarlos directamente a usuarios individuales.

Se crearon grupos correspondientes a diferentes áreas de la organización, como:

- Sistemas.
- Ventas.

Cada usuario fue asignado al grupo correspondiente según su área de trabajo. Gracias a esta configuración:

- Los usuarios únicamente podían visualizar y acceder a la carpeta perteneciente a su departamento.
- Se restringió el acceso a las carpetas de otras áreas mediante permisos NTFS.
- La administración de permisos se realizó mediante grupos, facilitando el mantenimiento y escalabilidad del servidor.

Finalmente, se realizaron pruebas iniciando sesión con diferentes usuarios del dominio para verificar que cada cuenta únicamente tuviera acceso a los recursos autorizados.

Con estas pruebas se confirmó el correcto funcionamiento del servidor de archivos y la aplicación de permisos basados en grupos dentro del entorno empresarial.

---

## 2.7 Implementación del servidor web (WEB01)

Se implementó el servidor **WEB01** utilizando un sistema operativo **Linux**, con el propósito de alojar una página web accesible desde la red interna.

Las actividades desarrolladas fueron:

- Configuración de una dirección IP estática.
- Verificación de la conectividad con los demás equipos de la infraestructura.
- Instalación del servidor web **Apache HTTP Server**.
- Configuración del servicio para iniciar automáticamente con el sistema.
- Publicación de una página web desarrollada en **HTML**.
- Implementación de un certificado SSL para habilitar el acceso mediante **HTTPS**.
- Configuración del servidor para utilizar conexiones seguras.
- Verificación del acceso desde los equipos cliente mediante un navegador web.

Como parte de la configuración de seguridad, se implementó un certificado digital para permitir la comunicación mediante HTTPS y evitar advertencias de conexión no segura al acceder al servicio web.

Como prueba de funcionamiento, se realizaron accesos al servidor utilizando los protocolos **HTTP** y **HTTPS**, comprobando que:

- La página HTML era cargada correctamente.
- El servidor Apache respondía correctamente a las solicitudes.
- La conexión HTTPS funcionaba mediante el certificado configurado.

La implementación de **WEB01** permitió disponer de un servidor dedicado para el alojamiento de contenido web dentro de la infraestructura empresarial, incorporando mecanismos básicos de seguridad para proteger la comunicación entre el cliente y el servidor.

---

## 2.8 Implementación del servidor de monitoreo (MON01)

Como última etapa del proyecto se implementó el servidor **MON01**, utilizando **Ubuntu Server** como plataforma para centralizar el monitoreo de la infraestructura mediante **Zabbix**.

El objetivo de este servidor fue supervisar el estado de los equipos de la red, recopilar métricas de rendimiento y visualizar la información mediante una interfaz web.

---

### Instalación del entorno

Se realizaron las siguientes actividades:

- Configuración de una dirección IP estática.
- Verificación de la conectividad con el resto de la infraestructura.
- Actualización del sistema operativo.
- Instalación de **PostgreSQL** como gestor de base de datos.
- Creación de la base de datos destinada a Zabbix.
- Creación del usuario de base de datos con los permisos correspondientes.
- Instalación del servidor **Zabbix Server**.
- Instalación del frontend web de Zabbix.
- Instalación y configuración de **Apache HTTP Server**.
- Instalación de **PHP** y sus módulos requeridos por Zabbix.

---

### Configuración de Zabbix

Una vez instalado el software, se realizó la configuración del servidor de monitoreo.

Las actividades realizadas fueron:

- Configuración de la conexión entre **Zabbix Server** y **PostgreSQL**.
- Configuración de la interfaz web de Zabbix.
- Ajuste de los parámetros de PHP requeridos por la aplicación.
- Configuración del nombre del servidor de monitoreo.
- Verificación del funcionamiento del servicio Zabbix Server.
- Validación de la conexión con la base de datos.

---

### Integración del agente de monitoreo

Posteriormente se instaló **Zabbix Agent 2** en el servidor **DC01** para permitir la recopilación de información del sistema operativo Windows.

Las actividades realizadas fueron:

- Instalación del agente Zabbix Agent 2.
- Configuración de la dirección del servidor Zabbix.
- Configuración del nombre del host.
- Reinicio del servicio del agente.
- Registro del equipo dentro de la interfaz web de Zabbix.
- Asociación de la plantilla **Windows by Zabbix Agent**.

---

### Pruebas de funcionamiento

Finalmente se realizaron pruebas para validar el funcionamiento del sistema de monitoreo.

Las verificaciones realizadas fueron:

- Comunicación correcta entre el servidor Zabbix y el agente instalado en DC01.
- Estado del agente en color verde dentro de la plataforma.
- Recepción de métricas del sistema operativo.
- Visualización de información de CPU, memoria, disco y disponibilidad del servidor.
- Confirmación de la recopilación automática de datos mediante la plantilla de Windows.

---

### Incidencias presentadas

Durante la implementación se presentaron diferentes inconvenientes técnicos, los cuales fueron solucionados durante el proceso.

Los principales problemas encontrados fueron:

- Error de autenticación entre Zabbix Server y PostgreSQL debido a una contraseña incorrecta del usuario de base de datos.
- Problemas en la creación automática del archivo de configuración web de Zabbix.
- Configuración manual del archivo `zabbix.conf.php`.
- Ajustes de permisos para permitir la correcta lectura del archivo de configuración.
- Configuración del agente Zabbix en Windows para establecer comunicación con el servidor.
- Validación de conectividad entre el servidor de monitoreo y los equipos supervisados.

Luego de realizar las correcciones necesarias, el servidor MON01 quedó operativo y permitió centralizar la supervisión de la infraestructura mediante la plataforma web de Zabbix.

La implementación de este servicio permitió incorporar capacidades de monitoreo similares a las utilizadas en ambientes empresariales, facilitando la detección de problemas y la supervisión del estado de los equipos.

---

# Conclusiones

Durante el desarrollo del proyecto se logró implementar una infraestructura empresarial virtual funcional utilizando máquinas virtuales con sistemas operativos **Windows Server** y **Linux**.

La integración de los diferentes servidores permitió comprender el funcionamiento conjunto de servicios fundamentales dentro de una red corporativa, tales como **Active Directory**, **DNS**, servidor de archivos, servidor web y monitoreo centralizado.

La implementación de **Active Directory** permitió centralizar la administración de usuarios y equipos, mientras que el servidor de archivos **FS01** permitió controlar el acceso a la información mediante grupos y permisos **NTFS**.

Asimismo, el servidor web **WEB01** permitió implementar un servicio de publicación de contenido mediante **Apache**, incorporando conexiones seguras mediante **HTTPS**.

Finalmente, la implementación del servidor de monitoreo **MON01** mediante **Zabbix** permitió supervisar el estado de los servidores de la infraestructura, recopilar métricas de funcionamiento y centralizar la información desde una interfaz web.

El proyecto permitió integrar los conocimientos adquiridos durante el curso de Administración de Servidores y ampliar dichos conocimientos mediante la investigación e implementación de tecnologías adicionales utilizadas en entornos empresariales reales.

---

# Lecciones aprendidas

Durante la implementación se reforzaron conocimientos relacionados con la administración de sistemas operativos Windows Server y Linux, además de la configuración de servicios empresariales.

Entre los principales aprendizajes obtenidos se encuentran:

- Configuración y administración de un controlador de dominio mediante **Active Directory**.
- Administración del servicio **DNS** dentro de un dominio.
- Aplicación de políticas de grupo (**GPO**) para la gestión centralizada de equipos.
- Implementación de un servidor de archivos mediante **SMB** y permisos **NTFS**.
- Administración de permisos mediante grupos de Active Directory.
- Instalación y configuración de un servidor web **Apache**.
- Implementación de conexiones seguras mediante **HTTPS**.
- Instalación y configuración de **PostgreSQL** como gestor de base de datos.
- Implementación de **Zabbix** como plataforma de monitoreo de infraestructura.
- Resolución de problemas relacionados con servicios, autenticación, permisos y comunicación entre servidores.
- Importancia de documentar correctamente los procesos de implementación para facilitar el mantenimiento y futuras ampliaciones del laboratorio.

Como resultado, se obtuvo una infraestructura estable y funcional que integra servicios de administración, almacenamiento, publicación web y monitoreo centralizado, simulando un entorno empresarial real.