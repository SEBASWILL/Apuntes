 -c


----

El tratamiento de la TTY es lograr poder usar un CTR +  C  y  el CTR + L 

Requisitos:
	Tener una consola (conexión) establecida sea por ssh o por una reverse_Shell
![[Pasted image 20240103104952.png]]

Paso 1:  

primero mandamos una bash por medio de un script 

	script /dev/null -c bash
	
![[Pasted image 20240103105340.png]]

paso 2:

manamos el proceso a 2 plano  CRL + Z 

![[Pasted image 20240103105558.png]]

Paso 3: 

volvemos a traer el proceso a primer plano  y reseteamos la terminal

	stty raw -echo;  fg

	reset

paso 4:

Exportación de SHELL y te TERM


		export TERM=xterm
		export SHELL=bash

arp-scan