# Búcles con "for"

Son usados para repetir un bloque de código hasta que la condición se evalúe como `falsa`.

```
for(inicializarVariable; condición; incremento){
 //ejecutar éste código en tanto que la condición siga siendo verdadera
}
```
**Un ejemplo:**

```
for(var indice = 0; indice < 10; indice++){
  console.log(indice);
} 
```

Descompongamos el bucle, la **primera parte**, que está antes del primer punto y coma, es con la que nos encontramos cuando `inicializamos el bucle`, por lo general, definiendo la variable. 
La **segunda parte** es la `condición`, es decir, la expresión que se evaluará para comprobar si el bucle debe continuar. 
La **parte final** actualiza el estado del contador del bucle después de cada repetición, de esa manera, se le dá seguimiento al progreso de la evaluación de la condición.

# Aplicable en:

[Ejercicio #17](https://github.com/arcurcio/javascript-101/blob/master/ejercicios/ej17.md)


# Bucles con "while"

Puede ejecutarse o no, dependiendo si se cumple la condición. 
