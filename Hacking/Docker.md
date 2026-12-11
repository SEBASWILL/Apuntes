


¿Que es docker?

Docker es un contendor que lo que tiene por dentro es una aplicación o un servicio que va a tener todo lo necesario para poder correr solo osea no es necesario instalar nada aparte por que todo esta en el contenedor 


lo instalamos con `apt install docker.io`




---

a partir de un archivo dockerfile se puede indicar el sistema operativo que se quiere instalar 

![[Pasted image 20240112123858.png]]
ten encuenta que si vas a usar el sistema operativo viene totalmente desnudo entonces no tiene nada de nada ni `ping` 


puedes crear una imagen 

`docker build [opciones] ruta_al_Dockerfile`


>También pudes traer una imagen de docker que estén en la nube 


- **docker pull**: es el comando que se utiliza para descargar una imagen de Docker desde un registro de imágenes.

La sintaxis básica es la siguiente:

➜ `docker pull nombre_de_la_imagen:etiqueta`

Por ejemplo, si se desea descargar la imagen “ubuntu” con la etiqueta “latest”, se puede usar la siguiente sintaxis:

➜ `docker pull ubuntu:latest`