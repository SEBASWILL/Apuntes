


# Sub-dominios


podemos usar varias herramientas lo podemos usar de manera pasiva y activa 

## Activa 

### Gobuster 

Usaremos gobuster  #gobuster

`gobuster vhost  -u http://192.168.1.11 -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -t 20` 

![[Pasted image 20240110091400.png]]
- AMARILLO: vhost =  es para indicar que queremos hacer reconcomiendo de subdominios http://xxx.192.168.1.11  remplazando las xxx por lo que esta en el diccionario 
- ROJO: -u http://192.168.1.11 =  indicaremos cual será el dominio a auditar 
- VERDE: -w /usr/shere/... = sera el diccionario que estemos usando 
- AGUAMARINA: -t 20 = es para decir que queremos usar 20 hilos 

### Wfuzz

 Usaremos wfuzz #wfuzz 

esta herramienta es mucho mas completa que [Gobuster](#gobuster) debido que [WFUZZ](#wfuzz) hace que se puedan dar varios paramentos como payload 


continuemos 

> para poder hacer reconocimiento de subdominios la claves es `-H "Host: FUZZ.xxx.com "`
> por que donde se indica FUZZ es donde se va a tramitar la fuerza bruta 

``` bash
wfuzz -c --hc 403 -t 200 -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -H "Host: FUZZ.tinder.com " http://tinder.com
```

explicación de flag

-c = colores 

--hc = *hidden code* no se mostra ese código de estado 

-t = la cantidad de hilos que vamos a hacer 

-w = *wordlist* 

-H =  *"header"* 

## Pasiva


### Phonebook

a partir de paginas que estén expuestas a buscadores esta herramienta nos muestra este tipo de contenido 

![[Pasted image 20240110085441.png]]


link 
https://phonebook.cz/?c=23006164-2086-45ce-80c2-7f537a2bb2bb

---

# Archivos y rutas 

a pesar de que hay varias herramientas vamos a usar WUZZ para hacerlo 

para hacer archivos y rutas vamos a cambiar cositas de lo que anteriormente habías visto 


![[Pasted image 20240112104328.png]]

``` bash
wfuzz -c --hc 403,404 -t 200 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-big.txt  http://192.168.1.11:8080/FUZZ
```


#### Descubrimiento de archivos con extensiones Gobuster

``` bash
gobuster dir -u "ip" -w /usr/share/wordlist.txt -t 30 -x .txt,.php.js
```

- -u: Este argumento indica la IP/URL a analizar.
- -w: Este argumento indica el directorio donde se encuentra el diccionario.
- -t: Este argumento indica los hilos a los que se va a hacer el descubrimiento. Mientras más hilos, más ruido creas en la red y menos preciso es el escaneo.
- -x: Este argumento indica las extensiones que se quieren analizar.




----




# wfuzz


WFUZZ es una herramienta que puede realizar varios tipos de ataques de fuerza bruta entre ellos enumeración de subdominios y de directorios a partir de un diccionario y una serie de parámetros pero primero expliquemos en que consiste cada una de las flags   




| Flags | Descripción | uso |
| ---- | ---- | ---- |
| --hc | Hidden/ocultar código | [USO](#Ocultar) |
| --hl | Hidden/ocultar lineas | [USO](#Ocultar) |
| --hw | Hidden/ocultar words | [USO](#Ocultar) |
| --hh | hidden/ocultar chars | [USO](#Ocultar) |
| --sc | show/mostrarcódigo | [USO](#Mostrar) |
| --sl | show/mostrarlineas | [USO](#Mostrar) |
| --sw | show/mostrar words | [USO](#Mostrar) |
| --sh | show/mostrar chars | [USO](#Mostrar) |
| -z  | payload  | [USO](#-Z) |
| -u | URL | xxx |
| -h | help | xxx |



---
# Ocultar

> --hc/hl/hw/hh 	

la letra --h significa que vamos a ocultar algo y va acompañada de c,h,w,l 

si vamos a quere ocultar un código vamos a indicar  la flag y el valor 

----

# Mostrar


> --sc/sl/sw/sh 	

la letra --h significa que vamos a mostrar algo y va acompañada de c,h,w,l 

si vamos a quere mostrar  un código vamos a indicar  la flag y el valor 

---
# -z 

``` bash 
wfuzz -c --hc 403,404 -t 200 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-big.txt -z list,txt-php http://10.10.135.45:80/FUZZ.FUZ2Z
```

para usar este recuerda que se va indicar con FUZ2Z 

>para indicar un rango 
	`-z range,1-10`
>para indicar caracteres específicos 
	`-z charset,abcdefghijklmnopqrstuvwxyz` 

>para indicar lista 

	`-z list,php-html-txt`