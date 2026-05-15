# Sistema Distribuido en 3 Máquinas Virtuales

## TP — Arquitectura Distribuida en 3 Capas

### Resumen del proyecto

Este trabajo práctico presenta una implementación de arquitectura distribuida usando tres máquinas virtuales Linux en VirtualBox. El sistema se divide en capas de base de datos, backend y frontend, demostrando comunicación interna, seguridad de red y despliegue de servicios.

### Objetivos principales

- Separar responsabilidades entre servidores
- Implementar comunicación segura en red interna
- Desplegar un backend API y un frontend web
- Integrar persistencia con MariaDB

## Arquitectura de la solución

- **VM1**: Servidor de Base de Datos (MariaDB)
- **VM2**: Servidor Backend / API (Node.js + Express)
- **VM3**: Servidor Frontend Web (Apache2)

Cada máquina tiene una función específica y se conecta por medio de una red interna llamada `red-alumnos`.

## Tecnologías utilizadas

- Oracle VirtualBox
- Ubuntu Server 24.04
- MariaDB
- Node.js
- Express
- mysql2
- cors
- Apache2
- HTML5
- CSS3
- JavaScript
- Fetch API

## Mapa de infraestructura

| Máquina Virtual | Función                | IP              |
| --------------- | ---------------------- | --------------- |
| VM1-DB          | Servidor Base de Datos | `192.168.50.15` |
| VM2-BACKEND     | API Backend            | `192.168.50.16` |
| VM3-FRONTEND    | Servidor Web Apache    | `192.168.50.17` |

## Configuración principal

### Red y máquinas virtuales

- Nodo base: `Ubuntu_Base`
- RAM: 4096 MB
- CPU: 2 núcleos
- Disco: 25 GB
- Adaptador 1: NAT (acceso a internet)
- Adaptador 2: Red Interna (`red-alumnos`)

### Direcciones IP fijas

Se configuró Netplan en cada VM para establecer IPs estáticas.

#### Direcciones fijas

- VM1: `192.168.50.15`
- VM2: `192.168.50.16`
- VM3: `192.168.50.17`

### SSH y acceso remoto

- Instalación: `sudo apt install openssh-server -y`
- Port forwarding en VirtualBox:
  - VM1: `2221`
  - VM2: `2222`
  - VM3: `2223`
- Conexión desde host:
  - `ssh usuario@localhost -p 2221`

## Configuración de MariaDB (VM1)

- Instalación: `sudo apt install mariadb-server -y`
- Base de datos: `escuela`
- Tabla principal: `alumnos`

### Esquema de la tabla `alumnos`

- `id` INT AUTO_INCREMENT PRIMARY KEY
- `apellidos` VARCHAR(100)
- `nombres` VARCHAR(100)
- `dni` VARCHAR(20) UNIQUE

### Usuario de acceso remoto

- `usuario_consulta`@`%`
- Contraseña: `1234`
- Privilegios: `GRANT ALL PRIVILEGES ON escuela.*`

### Conexiones externas

- Archivo: `/etc/mysql/mariadb.conf.d/50-server.cnf`
- Cambio: `bind-address = 0.0.0.0`
- Reinicio: `sudo systemctl restart mariadb`

## Backend Node.js (VM2)

- Instalación: `sudo apt install nodejs npm -y`
- Inicialización: `npm init -y`
- Dependencias: `npm install express mysql2 cors`
- Puerto: `3454`
- Inicio del servidor: `node server.js`

### Endpoints implementados

- `GET /consultarAlumnos`
- `POST /grabaAlumnos`

### Funcionalidades del backend

- Conexión con MariaDB
- Registro de alumnos
- Consulta de alumnos
- Comunicación entre frontend y base de datos

## Frontend Apache (VM3)

- Instalación: `sudo apt install apache2 -y`
- Configuración de puerto: `Listen 8080`
- Reinicio: `sudo systemctl restart apache2`

### Desarrollo del frontend

- Interfaz construida con HTML, CSS y JavaScript
- Consumo de API mediante Fetch API
- Registro y consulta de alumnos
- Presentación dinámico de datos en tabla

### URL de conexión al backend

- `const API = "http://192.168.50.16:3454"`

## Port Forwarding y accesos

| Servicio        | Host Port | Guest Port |
| --------------- | --------- | ---------- |
| Frontend Apache | 8080      | 8080       |
| Backend Node.js | 3454      | 3454       |

## Resultados alcanzados

- Registro de alumnos en la aplicación web
- Consulta de alumnos almacenados en MariaDB
- Comunicación funcional entre frontend, backend y base de datos
- Acceso remoto mediante navegador
- Persistencia de datos en entorno distribuido

## Captura del sistema

![Sistema funcionando](img/sistema-funcional2.png)

## Conclusión

Este proyecto demostró la implementación exitosa de una arquitectura distribuida real, integrando virtualización, redes internas, SSH, servidores web, API REST y una base de datos relacional. Permite comprender el ciclo completo de servicios distribuidos y su interoperabilidad en un entorno Linux virtualizado.

sudo apt install apache2 -y

Cambio de puerto:

Archivo:

/etc/apache2/ports.conf

Cambio realizado:

Listen 8080

VirtualHost:

<VirtualHost \*:8080>

Reinicio:

sudo systemctl restart apache2
Paso 9 - Desarrollo del Frontend

Se creó un sistema web utilizando:

HTML
CSS
JavaScript
Fetch API
Funcionalidades
Registrar alumnos
Consultar alumnos almacenados
Mostrar datos en tabla dinámica
Comunicación con backend mediante Fetch API
Conexión al Backend
const API = "http://192.168.50.16:3454";
Paso 10 - Port Forwarding
Frontend Apache
Host Port Guest Port
8080 8080
Backend Node.js
Host Port Guest Port
3454 3454
Resultado Final

El sistema final permite:

Registrar alumnos
Consultar alumnos desde MariaDB
Comunicación distribuida entre 3 servidores
Acceso remoto mediante navegador
Persistencia de datos
Arquitectura cliente-servidor funcional
Captura del Sistema Funcionando

La siguiente imagen muestra el sistema web funcionando correctamente con conexión al backend y base de datos:

![Sistema funcionando](img/sistema-funcional.png)

Conclusión

Durante este trabajo práctico se implementó una arquitectura distribuida real utilizando máquinas virtuales Linux.

Se trabajó con:

Virtualización
Redes
SSH
Configuración de servidores
Base de datos relacional
Backend API REST
Frontend Web
Comunicación entre servicios

El proyecto permitió comprender el funcionamiento completo de una infraestructura distribuida y la interacción entre múltiples servidores dentro de un entorno virtualizado.
