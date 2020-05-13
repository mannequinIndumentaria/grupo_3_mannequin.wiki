
# PUT y DELETE
## Instalación
Para métodos PUT y DELETE previamente se tiene que instalar method-override
`npm install method-override --save`

## Aplicación
En el app.js agregar:  
`const methodOverride = require('method-override');` 
`app.use(methodOverride('_method'));`

En el formulario correspondiente a usar agregar:
`<form action='/usuarios/__/actualizar?_method=PUT' method='POST'>`  
`...  `
`</form>  `
