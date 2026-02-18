**Enunciado**



Eres el administrador de red de una empresa que está creciendo. Debes configurar un servidor DHCP en Linux (isc-dhcp-server) para la red de "Desarrollo" bajo los siguientes requisitos:



Red: 192.168.100.0/24.



Rango dinámico: Los clientes deben recibir IPs entre la .50 y la .150.



Puerta de enlace: La IP del router es la .1.



DNS: Usa los de Google (8.8.8.8, 8.8.4.4).



Tiempo de concesión: Un máximo de 24 horas (86400 segundos).



Reserva Estática: La impresora del equipo (MAC 00:11:22:33:44:55) debe tener siempre la IP 192.168.100.25.




**Solución**



\# Configuración global

option domain-name-servers 8.8.8.8, 8.8.4.4;

default-lease-time 43200;

max-lease-time 86400;



\# Definición de la subred

subnet 192.168.100.0 netmask 255.255.255.0 {

&nbsp; range 192.168.100.50 192.168.100.150;

&nbsp; option routers 192.168.100.1;

&nbsp; option subnet-mask 255.255.255.0;

&nbsp; option broadcast-address 192.168.100.255;

}



\# Reserva para la impresora

host impresora\_desarrollo {

&nbsp; hardware ethernet 00:11:22:33:44:55;

&nbsp; fixed-address 192.168.100.25;

}








**Criterios de Corrección**



*Ítem a evaluar                         Puntuación                             Detalle*

Sintaxis de Subred                         30%                                Definición correcta de red, máscara y rango.

Opciones de Red                            20%                                Configuración correcta de Gateway y DNS.

Reserva MAC                                30%                                Uso correcto de hardware ethernet y fixed-address.

Tiempos de Lease                           20%                                Ajuste de los valores en segundos según el enunciado.


