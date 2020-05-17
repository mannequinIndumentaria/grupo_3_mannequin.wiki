# Incialización de Middleware
```
middleware = require ('dirección de archivo de middleware)'
```
En la ruta se deberá pasar como segundo parámetro la variable definida como middleware.

# Instalacion Express Validator
```
nmp install express-validator --save
```

Inicialización Express Validator
En app.js agregar:
```
let {check, validationResult, body } = require ('express-validator')
```
Luego al invocar la ruta se deberá expresar:
```
router.get('/ruta', middleware,[`
check('campo1'),
check('campo2')
], controlador.metodo);
```