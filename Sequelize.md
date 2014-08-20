ORM para usar con javascript

Se elige por al parecer ser el mas usado, con mas stars en git hub, y por tener una pagina con documentacion y api, a pesar de esto la documentacion podria ser mejor, pero haciendo busquedas en google se a logrado lo que se necesita.

Se sigue el ejemplo en esta pagina: 
[Sequelize con express](http://sequelizejs.com/articles/express#block-2-line-32)

Como se busca usar una base de datos ya creada,
se utiliza la herramienta [auto-sequelize](https://github.com/sequelize/sequelize-auto) que genera los archivos de los modelos tomandolos de la base de datos, pero a estos archivos hay que hacerles cambios:

*  Por defecto en sequelize las llaves primarias se llaman ID: para cambiarla por el nombre que se usa hay que 
colocar el atributo  `primaryKey:true` para que sea usado.
Por ejemplo si es un habitaculo:

` idHabitaculo: {
      type: DataTypes.INTEGER(11),
      allowNull: false,
      primaryKey:true,
    },´

* Al final se deben agregar parametros de configuracion:
` ,{

    classMethods: {

       associate: function(models) {

         Habitaculo.belongsTo(models.Barrio,{foreignKey:'idBarrio'})

       }

     },

     freezeTableName: true,

     timestamps:false

   }); `

Con esto se logra, que las tablas mantengan su nombre y no se les agreguen plurales como lo hace sequelize.
También que no use los timestamps que por defecto usa para cada registro.

Por ultimo adicionar la correspondencia para la relacion muchos a uno o uno a muchos. (has o belongsTo)

## Busqueda
PAra la busqueda

se usa find, y se debe hacer un include de las relaciones que se desean cargar.