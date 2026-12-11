
Samba es una implementación de software libre del protocolo de archivos compartidos de Microsoft Windows para sistemas operativos tipo Unix. Permite que sistemas operativos Unix compartan archivos e impresoras en una red de área local utilizando el protocolo SMB/CIFS.

----
## ¿Para qué sirve Samba?

Samba es útil en entornos donde hay una mezcla de sistemas operativos, incluidos Windows y sistemas basados en Unix como Linux o macOS. Con Samba, los usuarios de Windows pueden acceder a archivos y recursos compartidos en servidores Unix, y viceversa.

Además de compartir archivos, Samba también puede actuar como un controlador de dominio en redes Windows, proporcionando autenticación y servicios de directorio.

En resumen, Samba es una herramienta fundamental para la interoperabilidad entre sistemas Windows y Unix en redes empresariales y domésticas.

----- 


un cliente de SMB es  `smbmap` y nos ayuda para poder saber que tenemos en la red expuesto 

![[Pasted image 20250604180136.png]]
pero solo nos va a mostrar que no podemos acceder a nada entonces vamos a usar 

`rpcclient`  y este nos va a dar una sesión anónima 

``` bash 
rpcclient -U "" -N IP 
``` 

![[Pasted image 20250604180719.png]]
ahora vamos a enumera usuarios que existan 

``enumdomusers```
este nos ayudara para poder enumera los posibles usuarios 