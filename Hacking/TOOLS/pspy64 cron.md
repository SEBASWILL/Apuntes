---
tags:
  - "#cron"
  - "#Privilege_Escalation"
---
----
# Cron 

una tarea cron es aquella que se ejecuta cada cierto tiempo de manera automatica lo cual crea un gran vector de ataque si no esta bien seguisado 


con el pspy64 nos muestra las tareas cron que se estan ejecuntado entonces lo descargamos y le damos permisos para que se pueda ejecutar  luego lo mandamos a la maquina sea por ssh o por un servidor en python3 para lograr pasar el archivo al pc que queremos comprometer 

```
wget https://github.com/DominicBreuker/pspy/releases/download/v1.2.0/pspy64
```