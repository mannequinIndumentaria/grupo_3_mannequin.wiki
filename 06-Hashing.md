# Hashing
### Instalar
```
npm install --save bcrypt
```

### Usar
```
let bcrypt = require('bcrypt');
// Encriptar
let resultado = bcrypt.hashSync('mejorClave', 10);
```

### Comparar claves
```
// bcrypt.compareSync(clave,claveEncriptada)
let validacion = bcrypt.compareSync('mejorClave',resultado);
```



