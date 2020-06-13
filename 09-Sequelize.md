Con el proyecto inicializado con ejs:
1. Ejecutar
```
npm install -g sequelize-cli sequelize
npm install --save sequelize
npm install --save mysql2
```

2. Crear el archvio ".sequelizerc"

3. Copiar el siguiente contenido dentro del archivo
```
const path = require('path')
module.exports = {
 config: path.resolve('./database/config', 'config.js'),
 'models-path': path.resolve('./database/models'),
 'seeders-path': path.resolve('./database/seeders'),
 'migrations-path': path.resolve('./database/migrations'),
}
```

4. Ejecutar 
```
sequelize init
```

5. Ingresar a database\config\config.js y agregar en el principio 
```
module.exports = 
```
Reemplazar el nombre de la base en el parámetro "database" por la correspondiente, ej: "movies_db"
