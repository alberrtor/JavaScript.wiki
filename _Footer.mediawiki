1. Introducción
-Java ayuda a las plicaciones a ser más dinámicas.

-Entornos de ejecución: Lugar a ejecutar el programa.

2. Conceptos básicos
-JavaScript es un lenguaje interpretado. Para ejecutar el código se necesita otro programa el cual se le llama interprete, este lee cada línea en el momento en que se ejecuta el programa, justo en ese momento (ejecución) inicia la lectura e interpretación.
-También es un lenguaje débilmente tipado, es decir, el compilador no ejecuta el tipado hasta que ejecute el programa.
-Distingue entre mayúsculas y minúsculas, por ejemplo, Nombre y nombre los toma como variables diferentes.
-Los números son de tipo number. Math es un librería para hacer operaciones. Ej. Math.round(6.5);  redondea el número dentro del paréntesis al número que tenga más cerca, en este caso 6.5 se redondea a 7.

-Tipos de datos (primitivos):
 1. Cadenas string() texto
 2. Números number() cualquier dígito
 3. Booleanos boolean() true/false
 4. Undefined() ausencia de valor
 5. symbol ()
 6. null() 

-Type coercion: correción implícita (se hacen en automático).
-Evalúan a falso: undefined, NaN, null, -0, 0, "", false.

-Operadores de comparación:
 1. Igual ==
 2. Estrictamente igual ===
 3. Desigualdad !=
 4. Estrictamente desigualdad !==
 5. Mayor que >
 6. Menor que <
 7. Mayor o igual que >=
 8. Menor o igual que <=

-Operadores lógicos:
 1. && AND
 2. || OR 
 3. ! NOT (negación)
 4. ?? fusión de nulos

-If(condición){
    instrucción
 } 
-For (se sabe cuántas veces se repite).

-While(si la condición es verdadera se ejecutan las instrucciones, si es falso, no se ejecuta). 

-Do-while (ejecuta la instrucción y termina hasta que se cumpla la condición).


3. Fundamentos de funciones
-Las funciones son un conjunto de instruciones que se ejecutan cuando se llama a la función.
-Declarar una función: 

function saludar(){
}

saludar-> nombre de la función
()-> declaración de parametros
Dentro de las llaves va la instrucción

-Es erroneo colocar una instrucción después de return, pues cuando se encuentra el return termina la ejecución.
-Scope o alcance es una colección de variables, funciones y objetos que están al alcance en algun lugar del código.
-Scope global: variables, funciones y objetos usadas en cualquier parte del código.
-Scope local: alcance limitado, aunque es preferible usar el local.
-Es preferible utilizar var dentro de un bloque, de otra manera marcará error.
-Let y const funciona fuera de un bloque.
-Parametro: tiene que ser llenado cuando se manda a llamar a una función y lo que se envía a esa función (el valor que llena el parametro) es el argumento.
-Un parametro no tiene un tipo definido, es decir, puede recibir un argumento de  cualquier tipo.
-Argumento enviado como referencia: el parametro apunta a la misma dirección que el argumento original. Si se modifica el valor afecta al argumento original.
-Argumento enviado como valor: se envía una copia del argumento original y si cambia el valor del parametro no afectará el valor original.
-Cambios al valor original con llamados mutaciones.
-Una función pura es aquella que no produce cambios.
-Condiciones para un objeto de primera clase (números, cadenas, booleanos, arreglos, funciones, objetos):
 1. Se puede retornar
 2. Se puede asignar a una variable
 3. Debe ser posible enviarlo como argumento.
 Ejemplo: return 3;    let number 3;      hola(2); 