
---

* Son básicamente protocolos de comunicación entre maquinas 
* TCP cuando hace la conexión se haga de manera que se reciban los paquetes de información de la misma manera que se han enviado esto para que no se pierda información (verifica que los paquetes lleguen y tengan una respuesta correcta)
* UDP manda los paquetes sin sabes si fueron enviados correctamente y sin sabes la respuesta dado que solo se limita en mandar los paquetes
---
	hay 65535 puertos existentes en los cuales pueden correr servicios como el FTP, SSH, Telnet, HTTP los cuales van en distintos puertos a pesar de que se cree que tiene su propio puerto como el SSH que usualmente esta en el 22 pero realmente puede correr en el puerto que se configure.
	usual mente se suele hacer la auditorias por esta parte ya que suelen tener vulnerabilidades que pueden ser criticas para lograr tener acceso no permitido a la maquina o servidor.
	 

--- 
s4vitar
	Los protocolos **TCP** (Transmission Control Protocol) y **UDP** (User Datagram Protocol) son dos de los protocolos de red más comunes utilizados en la transferencia de datos a través de redes de ordenadores.
	El protocolo **TCP**, es un protocolo **orientado a la conexión** que proporciona una entrega de datos confiable, mientras que el protocolo **UDP**, es un protocolo **no orientado a conexión** el cual no garantiza la entrega de datos.
	Una parte crucial del protocolo **TCP** es el **Three-Way Handshake**, un procedimiento utilizado para establecer una conexión entre dos dispositivos. Este procedimiento consta de tres pasos: **SYN**, **SYN-ACK** y **ACK**, en los que se sincronizan los números de secuencia y de reconocimiento de los paquetes entre los dispositivos. El Three-Way Handshake es fundamental para establecer una conexión confiable y segura a través de TCP.
	Puertos TCP comunes:
	- 21: **FTP** (File Transfer Protocol) – permite la transferencia de archivos entre sistemas.
	- 22: **SSH** (Secure Shell) – un protocolo de red seguro que permite a los usuarios conectarse y administrar sistemas de forma remota.
	- 23: **Telnet** – un protocolo utilizado para la conexión remota a dispositivos de red.
	- 80: **HTTP** (Hypertext Transfer Protocol) – el protocolo que se utiliza para la transferencia de datos en la World Wide Web.
	- 443: **HTTPS** (Hypertext Transfer Protocol Secure) – la versión segura de HTTP, que utiliza encriptación SSL/TLS para proteger las comunicaciones web.
 Puertos UDP comunes:
	- 53: **DNS** (Domain Name System) – un sistema que traduce nombres de dominio en direcciones IP.
	- 67/68: **DHCP** (Dynamic Host Configuration Protocol) – un protocolo utilizado para asignar direcciones IP y otros parámetros de configuración a los dispositivos en una red.
	- 69: **TFTP** (Trivial File Transfer Protocol) – un protocolo simple utilizado para transferir archivos entre dispositivos en una red.
	- 123: **NTP** (Network Time Protocol) – un protocolo utilizado para sincronizar los relojes de los dispositivos en una red.
	- 161: **SNMP** (Simple Network Management Protocol) – un protocolo utilizado para administrar y supervisar dispositivos en una red.
Cabe destacar que estos son solo **algunos de los más comunes**. Existen muchos más puertos los cuales operan tanto por TCP como por UDP	
A medida que avancemos en el curso, tendremos la oportunidad de ver muchos otros puertos y protocolos utilizados en redes de ordenadores. Asimismo, veremos técnicas para analizar y explotar vulnerabilidades en su implementación.

---


procolos