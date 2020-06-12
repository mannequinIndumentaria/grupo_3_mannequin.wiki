Con el proyecto inicializado ejecutar
```
npm install -g sequelize-cli sequelize
npm install --save sequelize
npm install --save mysql2
```

Crear el archvio ".sequelizerc"

Copiar el siguiente contenido dentro del archivo
```
const path = require('path')
module.exports = {
 config: path.resolve('./database/config', 'config.js'),
 'models-path': path.resolve('./database/models'),
 'seeders-path': path.resolve('./database/seeders'),
 'migrations-path': path.resolve('./database/migrations'),
}
```

Ejecutar 
```
sequelize init
```

Ingresar a database\config\config.js y agregar en el principio 
```
module.exports =
```
Reemplazar el nombre de la base 
