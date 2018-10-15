# ECMAScript
## ¿Qué es ECMAScript?
ECMAScript o ES, es una especificación de un lenguaje de scripting la cual define que características, sintáxis u otros
elementos un lenguaje que implemente esta especificación debe incluir. A nosotros, nos importa ES porque Javascript, el cual es practicamente el lenguaje de facto para desarrollo web, es una implementación de esta especificación.

## ¿ES2015, ES6, ES7? ¿Cuál ocupo?
En general, cada versión debiese incluir todas las características más importantes de su versión anterior más algunas nuevas. Sin embargo las versiones que incluyen los cambios más radicales e importantes son: ES2015 (también conocido como ES6) y ES8. El cambio de ES5 a ES6 agrego tantas nuevas funcionalidades que se podría considerar casi un lenguaje nuevo!

De ahora en adelante, me referiré a ECMAScript como Javascript ya que esta es su implementación más importante y la que ocuparemos más frecuentemente.
# Cosas de ES2015 (o ES6)
## let, const y var
Anteriormente en Javascript, para declarar nuevas variables utilizábamos sencillamente la keyword `var`.
Ejemplo:
```javascript
var myVar = "Soy una variable!";
console.log(myVar); //"Soy una variable!"
```
Si bien esto funciona para la mayoria de los casos, `var` tiene algunos comportamientos que pueden llevar a errores.
Analicemos el siguiente caso, ¿Qué debiese imprimirse en el ultimo `console.log`?
```javascript
var myVar = "Estoy afuera";
if(true){
  //otro scope!
  var myVar = "Estoy adentro";
  console.log(myVar); //"Estoy adentro"
}
console.log(myVar);
```
Normalmente, uno pensaría que el último `console.log` debiese imprimir `"Estoy afuera"` pues la declaración de la variable `myVar` que se realiza dentro del bloque del `if` se encuentra dentro de otro scope y por lo tanto, es distinta a la declaración que se hace fuera de esta. Sin embargo, lo que realmente se imprime es `"Estoy adentro"`.

Este ejemplo, nos demuestra un comportamiento clave para entender `var` y este es que: **las variables declaradas con `var` no se encuentran limitadas al bloque donde fueron declaradas**.

Cuando un proyecto crece lo suficiente, es altamente probable que se repitan nombres de variables en distintas partes del código, lo cual podría ocasionar bugs y dolores de cabeza.

Con el fin de evitar este tipo de problemas es que en ES6 se implementaron 2 nuevas keywords: `let` y `const`.

`let` permite declarar variables que si se encuentran limitadas por el scope donde fueron creadas.
```javascript
let myVar = "Estoy afuera";
if(true){
  let myVar = "Estoy adentro";
  console.log(myVar); //"Estoy adentro"
}
console.log(myVar); //"Estoy afuera"
```

`const` permite declarar variables que no solo se encuentran limitadas por su scope, sino que también **no pueden ser reasignadas una vez que fueron creadas**.
```javascript
const myVar = "Soy const, no me pueden cambiar";
myVar = "Me quieren cambiar"; //Error! No se puede reasignar const
```
Notese, que las variables no pueden ser reasignadas, pero esto no significa que sean inmutables. Si es posible modificar
el valor de estas variables (mediante otros mecanismos).
``` javascript
const myVar = {}; //objeto vacio
console.log(myVar) //"{}"
myVar.foo = "bar";
console.log(myVar) //"{foo: "bar"}"
```
En general, se recomienda evitar `var` (a no ser que se tenga un muy buen motivo para usarlo) y preferir las alternativas `let` para variables que se van a reasignar y `const` para aquellas que no.
