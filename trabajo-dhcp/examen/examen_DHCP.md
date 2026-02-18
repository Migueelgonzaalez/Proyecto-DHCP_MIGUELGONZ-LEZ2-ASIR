**Examen Final: Servicios de Configuración Automática de Red (DHCP)**

**Nombre: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Fecha: \_\_\_\_\_\_\_\_\_\_\_**



**PARTE 1: Bloque Tipo Test (20 Preguntas)**

**Selecciona la respuesta correcta.**



¿Qué puerto utiliza el servidor DHCP para recibir peticiones?



A) 68



B) 67



C) 53



D) 80



¿Cuál es el primer mensaje del proceso DORA enviado por el cliente?



A) DHCP Request



B) DHCP Offer



C) DHCP Discover



D) DHCP Ack



El mensaje DHCP Discover se envía mediante:



A) Unicast



B) Broadcast



C) Multicast



D) Anycast



¿Qué dirección IP utiliza un cliente que aún no tiene una asignada?



A) 0.0.0.0



B) 127.0.0.1



C) 255.255.255.255



D) 169.254.0.1



¿Qué mensaje envía el servidor para ofrecer una configuración IP?



A) DHCP Request



B) DHCP Offer



C) DHCP Ack



D) DHCP Discover



¿Qué ocurre en el tiempo T1 (50% de la concesión)?



A) El cliente intenta renovar la IP con el servidor original.



B) El cliente libera la IP inmediatamente.



C) El servidor apaga la interfaz.



D) Se asigna una IP APIPA.



La dirección 169.254.x.x indica que:



A) El servidor funciona correctamente.



B) No se ha encontrado un servidor DHCP (APIPA).



C) Hay un conflicto de IP estática.



D) La red está saturada.



Para asignar siempre la misma IP a una impresora específica usamos:



A) Exclusión



B) Ámbito



C) Reserva (basada en MAC)



D) Concesión infinita



¿Qué opción de DHCP define la puerta de enlace predeterminada?



A) Option 6



B) Option 15



C) Option 3



D) Option 44



¿Qué opción de DHCP entrega los servidores DNS al cliente?



A) Option 6



B) Option 3



C) Option 12



D) Option 66



¿Qué comando en Windows libera la dirección IP actual?



A) ipconfig /renew



B) ipconfig /release



C) ipconfig /all



D) ipconfig /flushdns



¿En qué archivo se configuran las subredes en el servidor DHCP de Linux?



A) /etc/dhcp/dhcpd.conf



B) /etc/network/interfaces



C) /var/lib/dhcp.leases



D) /etc/default/isc-dhcp-server



¿Para qué sirve el DHCP Relay Agent?



A) Para dar IPs más rápido.



B) Para reenviar peticiones entre distintas subredes.



C) Para bloquear intrusos.



D) Para cambiar el nombre del equipo.



¿Qué mensaje envía el cliente si detecta que la IP ofrecida ya está en uso?



A) DHCP Nack



B) DHCP Decline



C) DHCP Release



D) DHCP Inform



En IPv6, el mensaje equivalente al Discover se llama:



A) Request



B) Hello



C) Solicit



D) Advertise



¿Qué puerto utiliza el servidor en DHCPv6?



A) UDP 547



B) UDP 67



C) TCP 80



D) UDP 546



¿Qué es una "Exclusión"?



A) Un rango de IPs que el servidor NO debe asignar.



B) Un grupo de usuarios baneados.



C) Una reserva para servidores.



D) Un fallo en el protocolo.



¿Qué comando reinicia el servicio DHCP en un sistema Linux moderno?



A) systemctl restart isc-dhcp-server



B) service dhcp start



C) reboot dhcp



D) net start dhcp



¿Qué técnica evita que servidores DHCP no autorizados den IPs?



A) DHCP Starvation



B) DHCP Snooping



C) IP Helper



D) Port Fast



¿Cuál es el beneficio principal de usar DHCP?



A) Cifra los datos de navegación.



B) Aumenta el ancho de banda.



C) Automatiza la gestión de direcciones IP.



D) Mejora el ping en juegos.



**PARTE 2: Preguntas Técnicas y Casos Prácticos (10 Preguntas)**

**Desarrolla la respuesta de forma técnica.**



Describe brevemente las 4 fases del proceso DORA.



Respuesta: Discover (cliente busca servidor), Offer (servidor ofrece IP), Request (cliente solicita esa IP) y Ack (servidor confirma y entrega parámetros).



¿Por qué un router bloquea las peticiones DHCP por defecto?



Respuesta: Porque las peticiones iniciales son Broadcast, y los routers están diseñados para no reenviar tráfico de difusión y así evitar tormentas en la red.



Explica qué es un Agente Relay y cuándo se necesita.



Respuesta: Es un software o configuración en el router que convierte el broadcast del cliente en unicast hacia el servidor. Se necesita cuando el cliente y el servidor están en subredes distintas.



¿Qué diferencia técnica hay entre una reserva y una exclusión?



Respuesta: La exclusión saca una IP del pool para que nadie la use dinámicamente. La reserva asigna una IP del pool a una MAC específica para que siempre tenga la misma.



Si un cliente tiene la IP 169.254.10.5, ¿cuál es el diagnóstico más probable?



Respuesta: El cliente no llega al servidor DHCP (cable desconectado, servicio caído o falta de Relay) y ha generado una dirección APIPA propia.



¿Qué comando de Linux usarías para verificar si el archivo de configuración tiene errores antes de arrancar?



Respuesta: dhcpd -t -cf /etc/dhcp/dhcpd.conf.



¿Qué es el "Lease Time" y qué importancia tiene en redes con muchos invitados (como un centro comercial)?



Respuesta: Es el tiempo que dura el alquiler de la IP. En redes con mucha rotación debe ser corto (1-2 horas) para no agotar el pool de IPs disponibles.



¿En qué consiste un ataque de "DHCP Starvation"?



Respuesta: Un atacante envía miles de peticiones con MACs falsas para agotar todas las IPs del servidor y dejar a los clientes legítimos sin conexión.



¿Qué es la "Option 82" en DHCP?



Respuesta: Es la información que añade un agente relay para indicarle al servidor desde qué switch y puerto físico viene la petición del cliente.



¿Cómo autorizas un servidor DHCP en Windows Server?



Respuesta: Se debe hacer a través del Directorio Activo (AD DS) para que el servidor sea considerado "legítimo" en el dominio y pueda empezar a dar IPs.

