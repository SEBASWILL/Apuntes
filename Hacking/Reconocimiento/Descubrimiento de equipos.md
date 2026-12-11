

para el descubrimiento de equipos en la red local podemos usar varias alternativas entre ellas esta [[Nmap]], [arp-scan](#Arp-scan), Script en [bash](#**bash**)

--- 
## Arp-scan


> a partir de paquetes de ARP busca en la red local equipos que puedan estar conectados 

	arp-scan -I ens33  

![[Pasted image 20240104225652.png]]


> La interfaz va después  dele -I


# Nmap 

> también una de la  técnicas es usar el nmap mas rápida y mas fácil 

	`nmap -sn 192.168.233.0/24` 
 

---

# bash

>nos encontramos en situaciones en las que no disponemos de las herramientas adecuadas como nmap o arp-scan. En ciertos casos debemos de saber que equipos pueden haber después de hacer  "pivoting".  Es en estos momentos cuando resulta necesario utilizar soluciones personalizadas, como el script (sh)




> sabemos que cuando hacemos un ping a una maquina podemos saber si nos responde apatir de este concepto podemos identificar si esta activa o no 


	ping -c 1 192.168.x.x 



 código


	
	#!/bin/bash

	# podemos salir de una buena manera 
	function ctrl_c(){
		echo -e Saliendo...
		tput cnorm; exit 1 
		# recuperamos el cursor
	}

	# Ocultamos el cursor
	tput civis
		
	#Ctrl+C
	trap ctrl_c SIGINT

	# iterar en tre un rango de 1 a 254 y cambiarlo en 192.168.111.$i
	for in $(seq 1 254); do
		timeout 1 bash -c "ping -c 1 192.168.111.$i" &>/dev/null && "[+] Host 192.168.111.$t - ACTIVE" &
	done
	for i in $(seq 1 254); do 
		timeout 1 bash -c "ping -c 1 192.168.111.$i" &>/dev/null && echo "[+] Host 192.168.111.$i - ACTIVE" & 
	done
	
	wait
	tput cnorni
	

> asi lo veríamos 

![[Pasted image 20240104231226.png]]



---- 

