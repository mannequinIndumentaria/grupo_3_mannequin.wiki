
# PUT y DELETE
## Instalación
Para métodos PUT y DELETE previamente se tiene que instalar method-override
`npm install method-override --save`

## Aplicación
`const methodOverride = require('method-override');`
`app.use(methodOverride('_method'));`