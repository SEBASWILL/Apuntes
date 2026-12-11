---
tags:
  - "#LFI"
  - "#file"
  - "#web"
  - owasp
---

un local file inclusión no es mas que poder ver contenido de archivos que generalmente tu como usuario no debes de poder ver como el `/etc/passwd/` y archivos sensibles de la maquina o incluso el mismo código fuente real de la pagina [^1]  hay varias maneras de poder hacerlo todas son por culpa de los desarrolladores que no saben hacer las cosas bien  

vamos a verlo desde varios puntos y varias validaciones de `input` como lo puede ser el conteo de letras, archivos disponibles entre otras maneras de poder sanitización el código además veremos un [laboratorio](#lab) de [try hackme ](https://tryhackme.com/) en el que vamos a poder ver un caso no tan real pero posible 

# local 

1. la primera que veremos es la que no hay ningún tipo de sanitización  ósea que en la url podemos cambiar el nombre del archivo y listo 
	esto se acontese por que no hay nada que lo impida  veamos el código 
	
	![[Pasted image 20240211132320.png]]
	
	> el vector de ataque es fácil solo el nombre del archivo que queremos acceder  
	
	![[Pasted image 20240211132159.png]]

2.  la segunda es con poner una ruta definida previamente esto hace que se busque el archivo en un carpeta ya definida 
	el código seria de esta manera 
	
	![[Pasted image 20240211132503.png]]
	> y el vector de ataque queda en el introducir  `../../../../ `

	 
	![[Pasted image 20240211132548.png]]


3. el tercero seria poder evitar que pongan `../../../../` por medio de expresiones regulares 
	esto hace que cada ver que encuentre un `../` lo cambie a  ` `  
	![[Pasted image 20240211132943.png]]
	> el vector de ataque quedaría de la siguiente manera 
	
	> esto sucede por que cuando metemos `....//....//....//` al quitar quedaría `../../` debido a que no es recursivo 
	
	![[Pasted image 20240211133115.png]]
	
---
# lab 

para este laboratorio vamos a conectarnos a tryhackme https://tryhackme.com/r/room/watcher







----
#  Reseñas

[^1]:  a pesar de que tu puedes ver el condigo fuente de una pagina web desde el navegador no es código real en bruto sino ya procesado no puedes ver por detrás todo lo que esta pasando 
