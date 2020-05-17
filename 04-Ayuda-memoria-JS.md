# For(s)

## for in 
Util para iterar sobre propiedades de objetos y aplicarles una función.
```
for(var property in object) {/* detalle de función invocando a propiedad*/}
```

## for of
Util para recorrer elementos de arreglos y aplicarles una función.
```
for (var variable of array) {/* detalle de función invocando a variable*/}
```

## .forEach
Permite aplicar una función previamente definida a cada elemento de un arreglo.
```
array.forEach(aFunction);
function aFunction(item){/* detalle de la función a realizar sobre cada elemento*/};
```
# Métodos de Arrays
## .map()
Devuelve un nuevo array con elementos modificados acorde a una función.
```
var modifiedArray = array.map(function(element){/* detalle de la función a realizar sobre cada elemento*/})
```

## .filter()
Devuelve un nuevo array con elementos que cumplan las condiciones de una función.
```
var modArray = array.filter(function(element){/* detalle de la función a realizar sobre cada elemento*/})
```

## .find()
Devuelve en una variable el primer array que cumple con la condición que da una función
```
var variable = numbers.find(myFunction);
function myFunction(value, index, array) {/* detalle de la función que servirá como criterio de búsqueda*/}; 
```