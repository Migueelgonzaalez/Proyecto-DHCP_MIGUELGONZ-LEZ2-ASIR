\# 🌐 Guía de Estudio Previo: Protocolo DHCP



\## 1. ¿Qué es DHCP?

El protocolo \*\*DHCP\*\* (Dynamic Host Configuration Protocol) es el encargado de asignar de forma automática parámetros de red (IP, máscara, puerta de enlace, DNS) a los dispositivos de una red.



\### ¿Por qué lo usamos?

\* \*\*Automatización:\*\* Evita configurar cada PC a mano.

\* \*\*Control:\*\* El administrador decide qué IPs se usan.

\* \*\*Movilidad:\*\* Un portátil puede conectarse a diferentes redes y recibir configuración al instante.



---



\## 2. El Proceso DORA (¡Pregunta para Examen!)

Cuando un cliente se conecta, ocurren 4 pasos clave:



1\.  \*\*D\*\*iscover: El cliente grita: \*"¿Hay algún servidor DHCP?"\* (Broadcast).

2\.  \*\*O\*\*ffer: El servidor responde: \*"Tengo esta IP disponible para ti"\*.

3\.  \*\*R\*\*equest: El cliente dice: \*"Vale, acepto esa IP"\*.

4\.  \*\*A\*\*cknowledgement (ACK): El servidor confirma: \*"Perfecto, la IP es tuya por un tiempo determinado"\*.



---



\## 3. Conceptos Clave para la Práctica

Para configurar nuestro servidor en \*\*Ubuntu\*\*, manejaremos estos términos:



\* \*\*Ámbito (Scope):\*\* El rango de IPs (ej: de la .100 a la .200).

\* \*\*Concesión (Lease):\*\* El "alquiler" de la IP. No es para siempre.

\* \*\*Reserva:\*\* Asignar una IP fija a una dirección MAC específica (útil para impresoras o servidores).

\* \*\*Exclusión:\*\* IPs dentro del rango que NO queremos que el servidor entregue.



---



\## 4. Archivos de Configuración en Ubuntu

En la sesión práctica trabajaremos sobre:

1\.  `/etc/default/isc-dhcp-server`: Para elegir la tarjeta de red.

2\.  `/etc/dhcp/dhcpd.conf`: Para configurar el rango y las opciones.



