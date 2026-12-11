---
tags:
  - tcp
  - nmap
  - scritps
  - ports
  - ip
---

Por medio de la herramienta #nmap vamos cuales de los 65535 #ports  hay disponibles en una maquina victima y lograr ver que servicios y que esta corriendo por hay. 


Nmap #nmap  

Tiene muchos parámetros los cuales nos van a ayudar en saber customizar el escaneo, estos parámetros se pueden combinar entre ellos para que sea mas lento pero menos intrusivo o mas rápido.

recuerda que si quieres todo el manual puedes usar 

	man nmap

![[Pasted image 20231226194036.png]]

Además gracias a los #scritps que tiene la propia herramienta vamos a lograr ver que vulnerabilidades encontramos por hay. 


Flash 

| Flash | Descripcion |
| ---- | ---- |
| ✓ | RAPIDO |
| 👀 | Vista |
| 🔥 | Firewall |
| 🛤️ | Método |
| 🗡️ | Intrusivo |
| 🐌 | Lento |
| 🎯 | Daño |
| 🔍 | Detención  |

| Flag            | Descripción                           | uso                       | Flash |
| --------------- | ------------------------------------- | ------------------------- | ----- |
| **-p**          | Indicar que puerto/s quiero escanear  | [Uso](#**-p**)            | ✓     |
| **--top-ports** | Indicar en el top de puertos comunes  | [Uso](#**--top-ports**)   | ✓ ✓   |
| **--open**      | Solo muestra los puerto/s abiertos    | [Uso](#**--open**)        | 👀    |
| **-v / -vvv**   | verbose                               | [Uso](#**-v/-vvv**)       | 👀 /✓ |
| **-T**          | Plantilla de temporizado              | [Uso](#**-T**)            | ✓🗡️  |
| **-n**          | Evitamos la resolución DNS            | [Uso](#**-n**)            | ✓     |
| **-Pn**         | Reconocimiento PING                   | [Uso](#**-Pn**)           | ✓     |
| **-O**          | Detectar sistemas operativo           | [Uso](#**-O**)            | 🗡️🐌 |
| **-sV**         | Versión y servicio                    | [Uso](#**-sV**)           | ✓     |
| **-sU**         | Escaneo por UDP                       | [Uso](#**-sU**)           | 🛤️   |
| **-sS**         | Modifica el SYN > SYN ACK > ACK / RST | [Uso](#**-sS**)           | 🔥✓   |
| -f              | Fragmentación de paquetes             | [Uso](#**-f**)            | 🔥    |
| -D              | Múltiples IP's                        | [Uso](#**-D**)            | 🔥    |
| --source-port   | Cambio de puerto abierto              | [Uso](#**--source-port**) | 🔥    |
| --data-length   | Cambio de tamaño de paquetes          | [Uso](#**--data-length**) | 🔥    |
| **--min-rate**  | Velocidad de paquete                  | [Uso](#**--min-rate**)    | ✓🗡️  |
| **-sC**         | Scripts de detección de información   | [Uso](#**-sC**)           | 🎯    |
| -sn             | Descubrimiento de dispositivos        | [Uso](#**-sn**)           | 🔍    |



Una explicación breve de cada uno de y se usa 

---
## **-p**  
	Indicaremos el puerto/s  
	Nota: Escaneo solo para saber el estado del puerto (Open, Filter, Close) 
	
> Si queremos solo escanear el puerto 22  

![[Pasted image 20231226172830.png]]  

> En caso de querer escanear todos los puertos puedes usar **-p-**  

![[Pasted image 20231226172757.png]]



-------------

## **--top-ports**

	se van a escanear el top xxx de puertos,  
	Nota: El escaneo sera mas rapido 

> esto va mucho mas rápido debido a que evitamos escanear la totalidad de puertos 65535 y solo escanearemos los top mas comunes (no los primeros)

![[Pasted image 20231226175758.png]]



---
## --open 

	se mostraran los puertos que se encuenten en el estado de open
	Nota: esto no significa que no hara el escaneo de un puerto close ó filter 

> a pesar de que encuentre mas puertos solo podremos observar los de estado Open

![[Pasted image 20231226180515.png]]

---
## **-v/-vvv**

	verbose osea que muestra ala par de que va encontrando los puertos 
	Nota: Puede ser util para ajilizar proseso 


![[Pasted image 20231226181839.png]]

---
## -n

	Evita la resolucion DNS, debido que hay veces que en ves de que sea un dispsitivo puede llegar a ser un servidor y nos puede dar el nombre del dominio
	Nota:El escaneo sera mucho mas rapido 

>  puedes ver a las diferencias entre de tiempos
>  que tan solo de como poner el parámetro -n hace que se disminuya 3 veces el tiempo 

![[Pasted image 20231226200928.png]]

---
## **-Pn**
	evitar realizar un ping para evitar que se ponga mal la ip 
	Nota: al evitar realizar un proceso, va un poco mas rapido (aveces)


> evita hacer el reconcomiendo de ping a la ip, esto lo hace para que dado el caso que el ping no tenga una respuesta no haga el escaneo debió a que lo da como inactivo en la red 

> podemos ver la diferencia de tiempos al usar ping y evitar usarlo 
> además gracias a el uso de [-v](#**-v/-vvv**) como lo muestran las imágenes
 
![[Pasted image 20231226215306.png]]

---
## **-T**

	plantilla de temporizado no usar con el [--min-rate] 
	-T
    seguido de un número o su nombre. Los nombre de las plantillas son: paranoico (0), sigiloso (1), amable (2), normal (3), agresivo (4) y loco (5) (respectivamente "paranoid", "sneaky", "polite", "normal", "aggressive" e "insane", N. de. T.).
	Nota: usar dependiendo si estamos con o sin autorizacion puede que nos pillen por estar con un T muy insane 


> podemos ver la velocidad tan grande que logramos con un T5 
> en combinación con mas parámetros hace que valla mucho mas rápido 

![[Pasted image 20231226195620.png]]


---
## **-sU**

	escaneo por UDP, en ves de TCP
	Nota: va un poco lento el escaneo debido a que no esta optimisado al no ser tan comun este escaneo 

>El escaneo que se hizo fue a los [--top-ports](#**--top-ports**)  para evitar un tiempo descomunal, como podemos ver no hay puertos #udp  abiertos.

![[Pasted image 20231227100134.png]]


---
## **-sS**

	cambiaremos el SYN > SYN ACK > ACK  por un RST 
	Nota: esto ara que no se queden logs en el sistema de firewall 

> los firewall hacen que se quede un registro de las conexiones establecidas
> una conexión es establecida por SYN > SYN ACK > ACK  pero si cambiamos el ultimo paquete por un SYN > SYN ACK > RST aremos que no se concluya la conexión asciendo que no quede en el log  

![[Pasted image 20231227104858.png]]

---
## **-O**

	descubrimiento del sistema operativo
	Nota: suele ser rapido si el escaneo es unicamente para eso 

> No es del todo preciso puede llegar a tener muchas fallas hay otros metodos mas efectivos  

![[Pasted image 20231227101101.png]]



---
## **-f**
	fracmentaccion de paquetes 
	nota: va un poco mas lento pero no es notable

> al aplicar el -f aremos que el paquete se divida en 2 para que un firewall no lo mire de manera extraña ya que no lo va a poder interpretar del todo bien, 

![[Pasted image 20231227103019.png]]

>  El firewall espera un paquete en concreto que va a ser el que manda Nmap pero al estar fragmentado no lo va a detectar 

![[Pasted image 20231227102746.png]]

---
## **-D**

	decoy, va a mandar escaneos con nuestra ip y con las IP que nosotros indiquemos
	Nota: va un poco mas lento 


> Después de el -D vas a poner la ip que quieres que tambien se vea en la escucha de la red 

![[Pasted image 20231227103547.png]]

> Podemos ver que aparece mi IP en verde y la 192.168.1.215 que no existe  las dos hicieron petición a 192.168.1.1

![[Pasted image 20231227103756.png]]


	 

> Aca vamos a ver que podemos poner la cantidad que nosotros queramos 

![[Pasted image 20231227103305.png]]

> Mira todo el ruido que hicimos

![[Pasted image 20231227104638.png]]

>Es demasiado grande por lo que el firewall lo podemos llegar a burlar debido a que no se sabe quien hizo las peticiones 


---
## **--source-port

	cambio de puerto abierto en la maquina para realizar peticiones 
	Nota: podemos saltar el firwall debido a listas blancas


> normalmente se abre un puerto aleatorio del pc y por hay manda las peticiones 

![[Pasted image 20231227104858.png]]

>pero si el firewall tiene una lista blanca de los puertos que pueden acceder pues lo podemos 
cambiar el puerto que se abre 

 ![[Pasted image 20231227105028.png]]

> esto hace que el puerto 53 sea el que se abra para realizar la petición 


![[Pasted image 20231227105113.png]]

---
## --data-length

	
	cambio de tamaño de paquete


> normalmente un paquete de reconocimiento tiene por tamaño 58 lo cual hace que se suela configurar el tamaño 58 y no se deje pasar por el firewall 

![[Pasted image 20231227105704.png]]

> Podemos aumentar en la cantidad que nosotros queramos mas no podemos disminuir

![[Pasted image 20231227105852.png]]
> ahora veremos la diferencia de longitudes 

![[Pasted image 20231227110157.png]]



---
## **--min-rate**

	tramitar paquetes no mas lentos que y el valor que se indique

> esto va muy bien por que hace que el escaneo valla muy rapido pero a la ves valla muy ruidoso 

![[Pasted image 20231227112841.png]]
> entre mayo el numero mejor aunque si vamos a usar el min rate que es para entornos controlados es mejor usarlos con 5000 debido a el ruido que hace 

---

## **-sC**

	Lansa un par de script de reconocimiento esto hace que pueda sacar un poco mas de informacion como usuarios o rutas 
	Nota: es un pocoo brusco 

![[Pasted image 20231227155347.png]]

---
## **-sn**

> Descubrimiento de dispositivos en la red podemos hacer de varias maneras una de estas es a partir de -sn 


![[Pasted image 20240104225153.png]]

> Nota: también puedes usar [[Descubrimiento de equipos]]

---

## Resumen 

> Nmap es una muy buena herramienta para hacer reconocimiento hacia una #ip pudiendo ver posibles puntos de accesos, además gracias a los #scritps nos pueden ayudar con posibles vulnerabilidades lo cual nos puedes llevar o guiar a una instrucción exitosa además dependiendo de las flag's puedes modificar el escaneo que puede hacer sea mas rápido o mas sigiloso dependiendo de cada caso. 
> 
> además la evasión de firewall  y sus maneras de lograr bypass en ellos, detectar firewall es algo que puede llegar a costar pero una ves logrado podemos usar spoof-mac y spoof-ip 


> ENTORNOS CONTROLADOS 

	sudo nmap -p-  -sSV -vvv -sC -n -Pn --min-rate 5000 10.10.11.233 -oN target    

> si son varios equipos y quermeos hacer una para todas entonces agregamos todo a la misma 

	`sudo nmap -p- -sSV -vvv -sC -n -Pn --min-rate 5000 10.10.11.233,234,154 -oN Maquinas_tcp` 
	
> ENTORNOS NO PERMITIDOS
	sudo nmap -p- --open -sSV -D  192.168.1.0,192.168.1.2,192.168.1.3,192.168.1.4,192.168.1.5,192.168.1.6,192.168.1.7,192.168.1.8,192.168.1.10,192.168.1.11,192.168.1.12 -vvv -sC -n -Pn  -f -T1 --data-length 30 --source-port 80 192.168.1.1  -oN target    
---




## S4vitar 

> **Nmap** es una herramienta de **escaneo de red** gratuita y de código abierto que se utiliza en pruebas de penetración (pentesting) para explorar y auditar redes y sistemas informáticos.

>Con Nmap, los profesionales de seguridad pueden identificar los **hosts** conectados a una red, los **servicios** que se están ejecutando en ellos y las **vulnerabilidades** que podrían ser explotadas por un atacante. La herramienta es capaz de detectar una amplia gama de dispositivos, incluyendo enrutadores, servidores web, impresoras, cámaras IP, sistemas operativos y otros dispositivos conectados a una red.

>Asimismo, esta herramienta posee una variedad de funciones y características avanzadas que permiten a los profesionales de seguridad adaptar la misma a sus necesidades específicas. Estas incluyen técnicas de escaneo agresivas, capacidades de scripting personalizadas, y un conjunto de herramientas auxiliares que pueden ser utilizadas para obtener información adicional sobre los hosts objetivo.

> Cuando se realizan pruebas de penetración, uno de los mayores desafíos es evadir la detección de los **Firewalls**, que son diseñados para proteger las redes y sistemas de posibles amenazas. Para superar este obstáculo, Nmap ofrece una variedad de técnicas de evasión que permiten a los profesionales de seguridad realizar escaneos sigilosos y evitar así la detección de los mismos.

> Algunos de los parámetros vistos en esta clase son los siguientes:

>- **MTU (–mtu)**: La técnica de evasión de **MTU** o “**Maximum Transmission Unit**” implica ajustar el tamaño de los paquetes que se envían para evitar la detección por parte del Firewall. Nmap permite configurar manualmente el tamaño máximo de los paquetes para garantizar que sean lo suficientemente pequeños para pasar por el Firewall sin ser detectados.
>- **Data Length (–data-length)**: Esta técnica se basa en ajustar la **longitud de los datos** enviados para que sean lo suficientemente cortos como para pasar por el Firewall sin ser detectados. Nmap permite a los usuarios configurar manualmente la longitud de los datos enviados para que sean lo suficientemente pequeños para evadir la detección del Firewall.
>- **Source Port (–source-port)**: Esta técnica consiste en configurar manualmente el número de **puerto de origen** de los paquetes enviados para evitar la detección por parte del Firewall. Nmap permite a los usuarios especificar manualmente un puerto de origen aleatorio o un puerto específico para evadir la detección del Firewall.
>- **Decoy (-D)**: Esta técnica de evasión en Nmap permite al usuario enviar **paquetes falsos** a la red para confundir a los sistemas de detección de intrusos y evitar la detección del Firewall. El comando **-D** permite al usuario enviar paquetes falsos junto con los paquetes reales de escaneo para ocultar su actividad.
    
>- **Fragmented (-f)**: Esta técnica se basa en **fragmentar los paquetes** enviados para que el Firewall no pueda reconocer el tráfico como un escaneo. La opción **-f** en Nmap permite fragmentar los paquetes y enviarlos por separado para evitar la detección del Firewall.
>- **Spoof-Mac (–spoof-mac)**: Esta técnica de evasión se basa en **cambiar la dirección MAC** del paquete para evitar la detección del Firewall. Nmap permite al usuario configurar manualmente la dirección MAC para evitar ser detectado por el Firewall.
>- **Stealth Scan (-sS)**: Esta técnica es una de las más utilizadas para realizar escaneos sigilosos y evitar la detección del Firewall. El comando **-sS** permite a los usuarios realizar un escaneo de tipo **SYN** **sin establecer una conexión completa**, lo que permite evitar la detección del Firewall.
>- **min-rate (–min-rate)**: Esta técnica permite al usuario **controlar la velocidad de los paquetes** enviados para evitar la detección del Firewall. El comando **–min-rate** permite al usuario reducir la velocidad de los paquetes enviados para evitar ser detectado por el Firewall.

> Es importante destacar que, además de las técnicas de evasión mencionadas anteriormente, existen muchas otras opciones en Nmap que pueden ser utilizadas para realizar pruebas de penetración efectivas y evadir la detección del Firewall. Sin embargo, las técnicas que hemos mencionado son algunas de las más populares y ampliamente utilizadas por los profesionales de seguridad para superar los obstáculos que presentan los Firewalls en la realización de pruebas de penetración.

> Nmap permite a los profesionales de seguridad personalizar y extender sus capacidades mediante la creación de scripts personalizados en el lenguaje de programación **Lua**. Lua es un lenguaje de scripting simple, flexible y poderoso que es fácil de aprender y de usar para cualquier persona interesada en crear scripts personalizados para Nmap.

>Para utilizar Lua como un script personalizado en Nmap, es necesario tener conocimientos básicos del lenguaje de programación Lua y comprender la estructura básica que debe tener el script. La estructura básica de un script de Lua en Nmap incluye la definición de una tabla, que contiene diferentes campos y valores que describen la funcionalidad del script.

>Los campos más comunes que se definen en la tabla de un script de Lua en Nmap incluyen:

- **description**: Este campo se utiliza para proporcionar una descripción corta del script y su funcionalidad.
- **categories**: Este campo se utiliza para especificar las categorías a las que pertenece el script, como descubrimiento, explotación, enumeración, etc.
- **author**: Este campo se utiliza para identificar al autor del script.
- **license**: Este campo se utiliza para especificar los términos de la licencia bajo la cual se distribuye el script.
- **dependencies**: Este campo se utiliza para especificar cualquier dependencia de biblioteca o software que requiera el script para funcionar correctamente.
- **actions**: Este campo se utiliza para definir la funcionalidad específica del script, como la realización de un escaneo de puertos, la detección de vulnerabilidades, etc.

>Una vez que se ha creado un script de Lua personalizado en Nmap, se puede invocar utilizando el parámetro **–script** y el nombre del archivo del script. Con la creación de scripts personalizados en Lua, es posible personalizar aún más las capacidades de Nmap y obtener información valiosa sobre los sistemas y servicios en la red.


nmap