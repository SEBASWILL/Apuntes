
Recuerda que todo eso va a estar subido en GITHUB

https://github.com/SEBASWILL/PYTHON-OFENSIVO.githttps://github.com/SEBASWILL/PYTHON-OFENSIVO.git

Todo va a estar con el paquete de `request` 

```
pip install request
pip install argparse
```

----
# argparse 

para poder recibir parámetros necesitamos la librería de `argparse` esta nos va a ayudar a recoger los parámetros que nos va a pasar el usuarios un ejemplo de esto seria 

![[Pasted image 20240605123213.png]]
esto hace que le pasemos el parámetro -x y sea la cadena hola 

todo esto se hace a partir de el siguiente codigo 
``` python
import argparse

  
# creacion de un objeto de argparse (son los argumentos)

p = argparse.ArgumentParser(

    description="Guia de Comandos "

)  # ES LO QUE SE VA MOSTRAR EN CASO DE USAR EL HELP

p.add_argument(

    "-t", "--target", help=" URL target 'http://www.google.com' "

)  # el primero va a ser el acortado el segundo va  ser el largo y el tercero va ser la guia

p.add_argument(

    "-x", "--export", help="exported file name  "

) 

p = p.parse_args()  # los "guarda" y los pone dispobles
```

ósea que en este caso se van a ver 2 argumentos tanto el  `-x`  y el `-t` que cada uno va  tener una manera larga y otra corta  `--target ` y `--export`


![[Pasted image 20240605123717.png]]

> nota pero que pasa si usamos los 2 osea tanto el largo como el corto, siempre va a tomar el ultimo osea en este caso seria el ` hhtp://google.com ` 