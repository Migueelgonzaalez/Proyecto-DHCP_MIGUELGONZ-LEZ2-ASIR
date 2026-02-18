¿Qué significan las siglas DHCP? | Dynamic Host Configuration Protocol | Direct Host Control Port | Data Home Connection | Dynamic Hyper Link

¿En qué capa del modelo OSI trabaja? | Aplicación | Red | Transporte | Enlace

Puerto UDP que usa el servidor | 67 | 68 | 53 | 80

Puerto UDP que usa el cliente | 68 | 67 | 443 | 21

¿Qué significa la 'D' de DORA? | Discover | Data | Device | Domain

¿Qué significa la 'O' de DORA? | Offer | Open | Order | Output

¿Qué significa la 'R' de DORA? | Request | Relay | Router | Read

¿Qué significa la 'A' de DORA? | Acknowledgment | Access | Address | Alert

Tipo de envío del DHCP Discover | Broadcast | Unicast | Multicast | Anycast

IP que usa un cliente sin IP de origen | 0.0.0.0 | 127.0.0.1 | 169.254.1.1 | 192.168.1.1

Mensaje para confirmar la IP al cliente | DHCP ACK | DHCP OFFER | DHCP REQUEST | DHCP DISCOVER

Mensaje si el cliente detecta IP duplicada | DHCP DECLINE | DHCP RELEASE | DHCP NAK | DHCP INFORM

Mensaje para liberar la IP manualmente | DHCP RELEASE | DHCP DECLINE | DHCP STOP | DHCP EXIT

¿Qué es el tiempo T1 de renovación? | 50% del tiempo de concesión | 87.5% del tiempo | 100% del tiempo | 25% del tiempo

¿Qué es el tiempo T2 de renovación? | 87.5% del tiempo de concesión | 50% del tiempo | 10% del tiempo | 95% del tiempo

Bloque 2: Configuración (Ámbitos, Reservas y Exclusiones)
16. ¿Qué es un Ámbito (Scope)? | Rango de IPs asignables | Un grupo de usuarios | Una contraseña de red | Un tipo de cable
17. ¿Qué es la Concesión (Lease)? | Tiempo de uso de la IP | El nombre del servidor | El permiso de admin | La velocidad de red
18. ¿Qué es una Reserva? | IP fija asociada a una MAC | Una IP para invitados | Una IP bloqueada | Una IP de respaldo
19. ¿Qué es una Exclusión? | IPs que el servidor NO asigna | Usuarios prohibidos | Webs bloqueadas | Puertos cerrados
20. Opción DHCP para la Puerta de Enlace | Option 3 | Option 6 | Option 15 | Option 44
21. Opción DHCP para Servidores DNS | Option 6 | Option 3 | Option 12 | Option 66
22. Opción DHCP para Nombre de Dominio | Option 15 | Option 3 | Option 6 | Option 46
23. IP asignada si falla el DHCP (APIPA) | 169.254.x.x | 127.0.0.1 | 10.0.0.1 | 192.168.0.1
24. Comando Windows para renovar IP | ipconfig /renew | ipconfig /all | ipconfig /release | ipconfig /flushdns
25. Comando Windows para soltar la IP | ipconfig /release | ipconfig /renew | ipconfig /showclassid | netsh dhcp
26. Archivo de configuración en Linux | /etc/dhcp/dhcpd.conf | /etc/dhcp.conf | /var/lib/dhcp.conf | /etc/network/dhcp
27. Comando para test de sintaxis en Linux | dhcpd -t | service dhcp check | systemctl status | dhcp-verify
28. Archivo de concesiones en Linux | dhcpd.leases | dhcp.log | dhcpd.conf | leases.txt
29. Interfaz de escucha en Linux (archivo) | /etc/default/isc-dhcp-server | /etc/network/interfaces | /etc/hosts | /etc/resolv.conf
30. Comando para reiniciar servicio en Linux | systemctl restart isc-dhcp-server | service dhcp start | restart-dhcp | net start dhcp

Bloque 3: Relay Agent y Redes Complejas
31. ¿Qué hace un DHCP Relay Agent? | Reenvía peticiones entre subredes | Bloquea intrusos | Acelera la red | Cambia las contraseñas
32. ¿Por qué es necesario el Relay Agent? | Los routers bloquean broadcast | El servidor es lento | Para ahorrar batería | No es necesario
33. Dirección de reenvío del Relay | Unicast al servidor | Broadcast a todos | Multicast local | Loopback
34. Comando Cisco para habilitar Relay | ip helper-address | dhcp relay enable | set dhcp server | route dhcp
35. ¿Qué es un Superscope? | Grupo de ámbitos lógicos | Un servidor muy potente | Una IP de clase A | Un switch especial
36. ¿Qué es el DHCPv6? | Versión para IPv6 | El doble de rápido | Solo para servidores | Un protocolo de correo
37. Puerto servidor en DHCPv6 | 547 | 67 | 546 | 8080
38. Puerto cliente en DHCPv6 | 546 | 68 | 547 | 22
39. Primer mensaje en DHCPv6 | SOLICIT | DISCOVER | HELLO | ADVERTISE
40. Identificador único en DHCPv6 | DUID | MAC | IP | GUID

Bloque 4: Seguridad y Resolución de Problemas
41. ¿Qué es DHCP Snooping? | Filtro de seguridad en switches | Un virus de red | Una herramienta de espionaje | Un tipo de cableado
42. ¿Qué es un Rogue DHCP Server? | Servidor no autorizado | Un servidor de juegos | Un servidor de respaldo | Un servidor cifrado
43. Ataque de agotamiento de IPs | DHCP Starvation | DHCP Flood | IP Spoofing | Mac Attack
44. ¿Qué es Conflict Detection en Windows? | Ping antes de asignar IP | Verificación de virus | Control de usuarios | Bloqueo de firewall
45. ¿Qué es DHCP Inform? | Petición de opciones extra | Un aviso de error | Un log del sistema | Un manual de ayuda
46. Tiempo de lease típico en WiFi pública | Corto (1-2 horas) | Infinito | 8 días | 1 mes
47. Tiempo de lease por defecto Windows Server | 8 días | 24 horas | 1 hora | 30 días
48. ¿Se puede tener DHCP y DNS juntos? | Sí | No | Solo en Linux | Solo en Windows
49. ¿Qué indica un mensaje DHCP NAK? | Rechazo de la solicitud | Aceptación de IP | Buscando servidor | Reinicio de PC
50. Beneficio principal de DHCP | Automatización de IPs | Mayor velocidad de internet | Cifrado de datos | Limpieza de cables