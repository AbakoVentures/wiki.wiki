se usa este tutorial
[http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html)

junto con

[http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/](http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/)

Ademas se necesito instalar boto en python, python no tenia pip entonces

`sudo easyinstall pip`
`sudo pip install boto`

## Importante
el Servidor se inicia con
### `npm start`
Debido a que esto ccambio, como parece que amazon no ha tenido el cambio en cuenta tampoco, entonces toca
tener en cuenta [esto](http://stackoverflow.com/questions/22795357/502-bad-gateway-deploying-express-generator-template-on-elastic-beanstalk)

donde, en otras palabras dice que amazon llama a _node app.js_ que era lo que se hacia antes y luego si a _npm start_, entonces  creo que quedan los dos servidores arriba y causa problemas. Para esto se debe cambiar el nombre de  _app.js _ 
a otra cosa, y relacionar este cambio en el archivo .`/bin/www`


