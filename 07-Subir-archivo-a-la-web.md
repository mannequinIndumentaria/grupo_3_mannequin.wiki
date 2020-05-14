# Multer
## Instalar paquete
```
npm install --save multer
```
## Usar Multer
### Se configura dentro del archivo de rutas
```
const multer = require('multer');
let path = require('path'); // para obtener la extension del archivo

var storage = multer.diskStorage({
   destination: function(req, file, cb){
      cb(null,'tmp/my-uploads') // La carpeta donde se guarda
   },
   filename:function(req, file, cb){
      cb(null, file.fieldname + '-' + Date.now() + path.extname(file.originalname))
   }
});

var upload = multer({storage: storage});
```
### Se modifican las rutas que procesan archivos
Las que estaban asi:
```
router.post('/register',usersController.save);
```
Pasan a estar asi:
```
router.post('/register',upload.any(),usersController.save);
```
### Agregar el parametro next al controller que utiliza la ruta
```
save: function(req, res, next){
    // para obtener el path del archivo una vez guardado
    let fotoSubida = req.files[0].filename
}
```
### Modificar el FORM
Agregar al tag <form> la propiedad enctype="multipart/form-data"
```
<form enctype="multipart/form-data">
```
