\# Guía de Instalación y Configuración de DHCP



\## 1. Instalación en Linux (Ubuntu/Debian)

1\. Actualizar repositorios: `sudo apt update`

2\. Instalar el servidor: `sudo apt install isc-dhcp-server`

3\. Configurar interfaz de escucha: Editar `/etc/default/isc-dhcp-server` y asignar `INTERFACESv4="eth0"`.

4\. Configurar el servicio: Editar `/etc/dhcp/dhcpd.conf`.

5\. Reiniciar servicio: `sudo systemctl restart isc-dhcp-server`



\## 2. Instalación en Windows Server

1\. Abrir "Administrador del Servidor" > "Añadir roles y características".

2\. Seleccionar "Servidor DHCP".

3\. Tras instalar, hacer clic en la bandera de notificaciones para "Completar configuración DHCP".

4\. Abrir la consola de DHCP, clic derecho en IPv4 y seleccionar "Ámbito nuevo".

5\. Configurar rango, exclusiones y opciones de servidor (DNS y Gateway).

