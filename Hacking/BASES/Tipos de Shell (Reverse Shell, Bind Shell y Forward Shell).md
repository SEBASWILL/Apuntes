---
tags:
  - shell
  - red
---
# Reverse Shell 

>  El atacante esta en escucha por un puerto y la victima manda una coneccion a nuestra IP por un puerto ofreciendo una shell

![[Pasted image 20240116141557.png]]
# Bind Shell 

> La victima va  ponerse en escucha por el un puerto y ofreciendo un shell, lo cual hace que cualquier persona pueda conectarse a la Shell apuntando a el puerto que la victima esta ofreciendo 

![[Pasted image 20240116141910.png]]

# Forward Shell 
 
> - **Forward Shell**: Esta técnica se utiliza cuando no se pueden establecer conexiones Reverse o Bind debido a reglas de Firewall implementadas en la red. Se logra mediante el uso de **mkfifo**, que crea un archivo **FIFO** (**named pipe**), que se utiliza como una especie de “**consola simulada**” interactiva a través de la cual el atacante puede operar en la máquina remota. En lugar de establecer una conexión directa, el atacante redirige el tráfico a través del archivo **FIFO**, lo que permite la comunicación bidireccional con la máquina remota.

casi no tengo info sobre esta queda #pendiente


