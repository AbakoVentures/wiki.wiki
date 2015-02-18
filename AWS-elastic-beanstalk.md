se usa este tutorial
[http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html)

junto con

[http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/)

Ademas se necesito instalar boto en python, python no tenia pip entonces

`sudo easyinstall pip`
`sudo pip install boto`

## Importante
el Servidor se inicia con
>   npm start 

Debido a que este cambio, como parece que amazon no ha tenido el cambio en cuenta tampoco, entonces toca
tener en cuenta [esto](http://stackoverflow.com/questions/22795357/502-bad-gateway-deploying-express-generator-template-on-elastic-beanstalk)

donde, en otras palabras dice que amazon llama a _node app.js_ que era lo que se hacia antes y luego si a _npm start_, entonces  creo que quedan los dos servidores arriba y causa problemas. Para esto se debe cambiar el nombre de  _app.js _ 
a otra cosa, y relacionar este cambio en el archivo .`/bin/www`
#Subir la app
La app se puede subir como un zip por medio de la interfaz grafica de amazon (sip de los contenidos de la carpeta principal)

O por medio de la consola, para esto se necesita tener Eb en el path: [Eb comandline tools](http://aws.amazon.com/code/6752709412171743)
y en general seguir los pasos de la sección 3 en adelante [aqui](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html)

Para subir, se debe hacer un comit con git

`git add .`

 `git commit -m "Comentario del commit"`

 `git aws.push`


***

# Acceso al servidor por ssh
Para poder accesar al servidor que se inicia con elastic, se debe en la pagina de configuración del ambiente ir a la configuración de las instancias.
Alli se puede elegir un keypair previamente creado para el ambiente. Luego de esto, el sistema se recargara y ya se podrá conectar a la instancia de la forma normal.

`ssh -i <.pem>  ec2-user@<ip>`

La instancia no tiene nada en home,
La aplicación corriendo se encuentra en:

`/var/app/current`

con los procesos `npm` y node `./bin/www` iniciados.

logs en:

`/var/log/nodejs/nodejs.log`

Ejecutable de node en 

`/opt/elasticbeanstalk/node-install/node-v0.10.26-linux-x86/`

# Base de datos

Se usa una base de datos RDS
El servidor de aplicaciones luego tiene en sus variables de entorno los valores del la base de datos.
 `` RDS_HOSTNAME``
  ``RDS_USERNAME``
  ``RDS_PASSWORD``
  ``RDS_PORT``

Por lo tanto para realizar pruebas locales sobre uno de estos servidores, se deben configurar estos valores en el entorno (export)

## Variables de Entorno
Se suelen usar variables de entorno para configuracion
amazon permite por la configuracion agreguar variables de entorno, entre ellas una llave y una clave por defecto, las cuales se pueden usar para que el elastic accese los servicios de amazon.