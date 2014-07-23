Se lanza la instancia

Se baja el .pem

Luego en una ssh se asegura que el pem tenga permisos 400

`chmod 400 awsTierTest1.pem`

Luego se conecta por ssh

`ssh -i awsTierTest1.pem ubuntu@54.210.47.251`


Despues de lanzar por primera vez la instancia se ve este problema

WARNING! Your environment specifies an invalid locale.
This can affect your user experience significantly, including the
ability to manage packages.

Esto es un problema de MAC

que se soluciona siguiendo los pasos aca

http://thegreyblog.blogspot.com/2012/02/fixing-mac-os-x-lions-ssh-utf-8-issues.html
En el archivo 
`/etc/ssh_config` del pc con el que se va a conectar (nuestro, no de amazon)
No enviar el Lang: Comentar el SendEnv
`Host *`
`# SendEnv LANG LC_*`

