**Enunciado**



Un técnico ha configurado un servidor DHCP en la Subred A (192.168.1.0/24). Sin embargo, los PCs de la Subred B (192.168.2.0/24), que están conectadas a través de un router, no reciben dirección IP y se quedan con una dirección de tipo APIPA (169.254.x.x).



Se ha comprobado que:



El servidor DHCP tiene un ámbito activo para la Subred B.



Hay conectividad física entre el router y el servidor.



Los clientes de la Subred A funcionan perfectamente.



Pregunta: ¿Cuál es el problema técnico y qué comando/configuración debe aplicarse en el router para solucionarlo?



**Solución**



Problema: Los mensajes de "DHCP Discovery" son broadcast. Por definición, los routers no reenvían paquetes de broadcast, por lo que la petición del cliente nunca llega al servidor que está en otra red.



Solución Técnica: Se debe configurar un Agente Relay (DHCP Relay) en la interfaz del router que da a la Subred B.



En Cisco:



Bash

interface GigabitEthernet0/1 (interfaz de la Subred B)

ip helper-address 192.168.1.10 (IP del servidor DHCP)

En Linux (isc-dhcp-relay):

Ejecutar el demonio indicando la interfaz de escucha y la IP del servidor destino:

sudo dhcrelay -i eth1 192.168.1.10





**Criterios de Corrección**



Ítem a evaluar                            Puntuación                       Detalle

Identificación del problema                  40%                           Explicar que el broadcast no atraviesa el router.

Concepto de Relay                            30%                           Mencionar correctamente el término "DHCP Relay" o "IP Helper".

Solución Técnica                             30%                           Proporcionar el comando correcto o la lógica de configuración.

