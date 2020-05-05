**Este ejemplo supone la creacion de una vista llamada detalleProducto**
1. ### Crear la vista en la carpeta _view_
* crear el archivo _detalleProducto.ejs_
* escribir dentro la estructura html:5

2. ### Crear el archivo de rutas en la carpeta _routes_
* Crear el archivo _detalleProducto.js_
* En su contenido debera tener: 
```
var express = require('express');
var router = express.Router();
const detalleProductoController = require('../controllers/detalleProductoController')
router.get('/', detalleProductoController.productos);
module.exports = router;
```

3. ### Configurar nueva ruta en app.js
* _Agrega las siguientes lineas a app.js que se encuentra en la carpeta raiz._
```
var detalleProductoRouter = require('./routes/detalleProducto');
app.use('/producto', detalleProductoRouter);
```

### Crear un Contolador para la nueva vista en la carpeta _controllers_
* Crear archivo _detalleProductoController.js_ con la siguiente estructura
```
const indexController = {
  producto: (req,res) => {
    res.render('detalleProducto');
  }
};
module.exports = indexController;
```