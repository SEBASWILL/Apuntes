

 tenemos un reto grande son los flitros, entonces cuando tienemos que llegar a sacar un sqli y sabemos que existen sientos filtros debemos de hacer maniobras para saltarlas 

paso1 : mirar los filtros 


![[sqli practicas.png]] 


pero ahora tenemos el dilema que no podemos usar ni el ; ni el comentar las cosas, y debemos de hace el admin admin


gracias a que es un ctf nos dan como algunas ayudas, como saber que esta corriendo eun sqlite, entonces puedes buscar maneras de comparar cosas, esto hace que todo sea mas facil 

sabiendo que podemos usar el de concatenar podemos probar metiendo el admin pero con el de concatenar,  esto al se un ctf pues podemos probar y no importa si no equivocamos , pero en el un entorno empresarial podemos usar una que ya sea de prueba o algo que logremos obtener. 

bueno ya sabiendo que se puede concatener no hemos podido lograr pasar la contraseña entonces eso lo hacemos con el metod de el  `is` y tambien con el del `not` haciendo una comparacion o incluso lo podemos hacer con el `is` solamente no es necesario hacerlos con los dos pero cuando no funciona uno toca con el otroV 



PERO QUE PASA A  aca no estas comprando a con b aca estas diciendo que  la CONTRASEÑA es `a`   y eso va a devolver false pero al decir que is not b entonces quiero comparar el false con el b y eso va a dar true entonces password es true

````

SELECT username, password FROM users WHERE username='ad'||'min' AND password='A' IS NOT 'b' 



