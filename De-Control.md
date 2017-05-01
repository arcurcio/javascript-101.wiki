# Flujo de Ejecución Lineal

Cuando un programa contiene más de una sentencia, las sentencias son ejecutadas desde arriba hacia abajo. Podemos decir que la ejecución es esquemática y se comporta como un flujo de ejecución lineal o recto, lo podemos representar con la siguiente imagen:

[[https://github.com/arcurcio/javascript-101/blob/wiki/im%C3%A1genes/ejecuci%C3%B3nLineal.png]]

# Flujo de Ejecución Condicional

Éste tipo de ejecución se escribe con la palabra `if`, y, ejecutará o saltará a una sentencia dependiendo del valor de una expresión Booleana.

## if 

```
if (condición){
 /*
  * Código que se ejecutará si la condición es true / verdadera
 */
}
```
Se basa en escoger entre dos rutas diferentes basados en un valor, lo podemos representar con ésta imagen:

[[https://github.com/arcurcio/javascript-101/blob/wiki/im%C3%A1genes/ejecuci%C3%B3nCondicional.png]]


## if ... else

A diferencia del anterior, éste tipo de estructura de control maneja tanto el caso `true / verdadero`, como también, el `false / falso`. La palabra clave `else` puede ser usada junto con `if`, para crear dos rutas de ejecución separadas y alternativas.

```
if (condición){
 /*
  * Código que se ejecutará si la condición es true / verdadera
 */
}else{
 /*
  * Código que se ejecutará si la condición es false / falsa
 */
}
``` 

[[https://github.com/arcurcio/javascript-101/blob/wiki/im%C3%A1genes/ejecuci%C3%B3nCondicionalIfElse.png]]


## if ... else if... else

A diferencia del anterior, éste tipo de estructura de control maneja tanto el caso `true / verdadero`, como también, el `false / falso`. La palabra clave `else` puede ser usada junto con `if`, para crear dos rutas de ejecución separadas y alternativas.

```
if (condición){
 /*
  * Código que se ejecutará si la condición es true / verdadera
 */
}else if(condición){
 /*
  * Código que se ejecutará si la condición es true / verdadera
 */
}else{
 /*
  * Código que se ejecutará si la condición es false / falsa
 */
}
``` 

[[https://github.com/arcurcio/javascript-101/blob/wiki/im%C3%A1genes/ejecuci%C3%B3nCondicionalIf_ElseIf_Else.png]]

