# Mino-Santy-Sistema-Distribuido-en-3-Capas-
TP - Arquitectura Distribuida con 3 Máquinas Virtuales Linux
Descripción del Proyecto

Este trabajo práctico consistió en la implementación de una arquitectura distribuida utilizando 3 máquinas virtuales Linux configuradas en VirtualBox.

El objetivo principal fue separar las responsabilidades del sistema en distintos servidores:

VM1 → Servidor de Base de Datos
VM2 → Servidor Backend/API
VM3 → Servidor Frontend Web

Cada máquina cumple una función específica y se comunica mediante una red interna configurada manualmente.

Tecnologías Utilizadas
Virtualización
Oracle VirtualBox
Ubuntu Server 24.04
Base de Datos
MariaDB
Backend
Node.js
Express
mysql2
cors
Frontend
Apache2
HTML5
CSS3
JavaScript
Fetch API
Infraestructura Implementada
Máquina Virtual	Función	IP
VM1-DB	Servidor Base de Datos	192.168.50.15
VM2-BACKEND	API Backend	192.168.50.16
VM3-FRONTEND	Servidor Web Apache	192.168.50.17
Paso 1 - Instalación de Ubuntu Server

Se descargó e instaló Ubuntu Server 24.04 en una máquina virtual base.

Durante la instalación:

Se configuró usuario y contraseña
Se habilitó OpenSSH Server
No se instalaron paquetes adicionales
Paso 2 - Creación de Máquinas Virtuales

Se creó una máquina virtual base denominada:

Ubuntu_Base

Configuración utilizada:

Recurso	Configuración
RAM	4096 MB
CPU	2 Núcleos
Disco	25 GB
Red Adaptador 1	NAT
Red Adaptador 2	Red Interna

Posteriormente se clonó la máquina para obtener:

VM1-DB
VM2-BACKEND
VM3-FRONTEND
Paso 3 - Configuración de Red

Se utilizaron dos adaptadores de red:

Adaptador 1 → NAT

Permite acceso a internet.

Adaptador 2 → Red Interna

Nombre:

red-alumnos

Esto permitió la comunicación entre las tres máquinas virtuales.

Paso 4 - Configuración de IPs Fijas

Se configuró Netplan manualmente en cada servidor.

Ejemplo:

network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true

    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.15/24

IPs configuradas:

VM	IP
VM1	192.168.50.15
VM2	192.168.50.16
VM3	192.168.50.17

Aplicación:

sudo netplan apply
Paso 5 - Configuración de SSH

Se instaló OpenSSH Server:

sudo apt install openssh-server -y

Se configuró Port Forwarding en VirtualBox.

VM	Puerto SSH
VM1	2221
VM2	2222
VM3	2223

Conexión desde PowerShell:

ssh usuario@localhost -p 2221
Paso 6 - Configuración de MariaDB (VM1)

Instalación:

sudo apt install mariadb-server -y

Creación de base de datos:

CREATE DATABASE escuela;

Creación de tabla:

CREATE TABLE alumnos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    apellidos VARCHAR(100),
    nombres VARCHAR(100),
    dni VARCHAR(20) UNIQUE
);

Creación de usuario remoto:

CREATE USER 'usuario_consulta'@'%' IDENTIFIED BY '1234';

Permisos:

GRANT ALL PRIVILEGES ON escuela.* TO 'usuario_consulta'@'%';
FLUSH PRIVILEGES;

Habilitación de conexiones externas:

Archivo:

/etc/mysql/mariadb.conf.d/50-server.cnf

Cambio:

bind-address = 0.0.0.0

Reinicio:

sudo systemctl restart mariadb
Paso 7 - Configuración Backend Node.js (VM2)

Instalación:

sudo apt install nodejs npm -y

Inicialización:

npm init -y

Dependencias instaladas:

npm install express mysql2 cors
Funciones del Backend

El servidor backend permite:

Conexión con MariaDB
Registro de alumnos
Consulta de alumnos
Comunicación entre frontend y base de datos
Endpoints Implementados
Método	Endpoint
GET	/consultarAlumnos
POST	/grabaAlumnos
Puerto utilizado
3454

Inicio del servidor:

node server.js
Paso 8 - Configuración Frontend Apache (VM3)

Instalación:

sudo apt install apache2 -y

Cambio de puerto:

Archivo:

/etc/apache2/ports.conf

Cambio realizado:

Listen 8080

VirtualHost:

<VirtualHost *:8080>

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
Host Port	Guest Port
8080	8080
Backend Node.js
Host Port	Guest Port
3454	3454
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