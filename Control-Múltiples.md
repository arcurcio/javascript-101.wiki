# Switch

Está pensado para funcionar como un `despachador` en una manera más directa, ya que nos permite resolver de forma simple y práctica una condición múltiple.

```
switch (condición) {
  case opción1:
    //código que se ejecutará si la condición es `true / verdadera`
    break;
  case opción2:
    //código que se ejecutará si la condición es `true / verdadera`
  case opción3:
    //código que se ejecutará si la condición es `true / verdadera`
    break;
  default:
    //código que se ejecutará por `defecto`
}
``` 
**Un ejemplo:**

```
switch (prompt("¿Cómo está el clima?")) {
  case "lluvioso":
    console.log("¡Recordá llevar un paraguas!.");
    break;
  case "soleado":
    console.log("Salí, y disfrutá del día.");
  case "nublado":
    console.log("Un abrigo ligero debería ser suficiente.");
    break;
  default:
    console.log("Clima loco, cualquier cosa podría pasar");
break; }
``` 

# Aplicable en

[Ejercicio #16](https://github.com/arcurcio/javascript-101/blob/master/ejercicios/ej16.md)