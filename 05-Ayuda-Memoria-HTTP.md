
# PUT y DELETE
## Instalación
Para métodos PUT y DELETE previamente se tiene que instalar method-override
```
npm install method-override --save
```

## Aplicación
### En el app.js agregar:(en el video utiliza var en vez de const)  
```
const methodOverride = require('method-override');
app.use(methodOverride('_method'));
```

### En el formulario correspondiente a usar agregar:
```
<form action='/usuarios/__/actualizar?_method=PUT' method='POST'>
...
</form>
```

### Ruta tipo PUT
```
router.put('/edit',function(req,res){
	res.send("Fui por PUT");
})
```

# CONFIGURAR POST
### en app.js
```
app.use(express.urlencoded({extended: false}))
app.use(express.json())
```


# PARA DELETE
### un FORM por cada BOTON
```
?_method=DELETE
```

### Ruta tipo DELETE
```
router.delete('/delete/:idUser',function(req,res){
res.send("SOY DELETE");
})
```


# NOT FOUND
```
app.use((req,res,next)=>{
 res.status(404).render('not-found');
})
```
