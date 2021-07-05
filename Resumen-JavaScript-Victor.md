**# 1. Introducción:**

JavaScript revolucionó el desarrollo de páginas web.

JavaScript ayuda a las aplicaciones a ser más dinámicas. 

**# 2. Conceptos básicos:**

JavaScript es un lenguaje interpretado.

JavaScript es un lenguaje débilmente y dinámicamente tipado.

JavaScript distingue entre mayúsculas y minúsculas.

Las variables son nombres que apuntan a un lugar de la memoria virtual y su valor puede cambiar. 

Las variables son nombres que apuntan a un lugar de la memoria virtual y su valor nunca puede cambiar. 

Operaciones aritméticas: +, -, *, /, %, librería "Math".

Los tipos de datos son anotaciones que se agregan a la información de un programa para que el interprete o compilador use dicha información. 

Datos primitivos: string (texto), number (números), boolean (true o false), undefined (ausencia de valor), symbol, null. 

Cuando en un código interactúan dos tipos de datos distintos en una misma operación, JavaScript hace una conversión implícita llamada "Type coercion"

Los operadores de comparación permiten formular expresiones booleanas que retornar true o false. 

Operadores de comparación: == (igual), === (estrictamente igual), != (desigualdad), !== (desigualdad estricta), > (mayor que), < (menor que), >= (mayor o igual que), <= (menor o igual que).

Los operadores lógicos permiten evaluar múltiples valores por su representación booleana.

Operadores lógicos: && (AND), || (OR), ! (NOT), ?? (fusión de nulos).  

Las condiciones se refiere a que un bloque de código se ejecute únicamente si un criterio se cumple. Una condición se declara usando la palabra reservada "if". Si la condición no se cumple se usa la palabra reservada "else if" o "else". 

Los ciclos ayudan a ejecutar un mismo bloque de código muchas veces. Tipos de ciclo: for, while, do while. 

Partes del ciclo for: instrucción inicial, condición, instrucción después de cada iteración.

Undefined: asigna una variable cuando no tiene valor. 

Null: inidca la ausencia de valor. 

NaN: representa lo que algo no es un número. 

**# 3. Fundamentos de funciones:**

Las funciones reciben argumentos como entrada de datos y retornan un resultado como salida. (function).

El scope o alcance es una colección de funciones, variables y objetos que están al alcance en un punto del código. 

Tipos de scope o alcance: Scope global, Scope local. 

Scope loca: función y bloque. 

Un parámetro tiene que ser llenado cuando se manda a llamar una función.

Los argumentos llenan los parámetros. 

Los parámetros no tienen un tipo definido. Al llamar la función no se revisa la cantidad de parámetros enviados.

Un argumento puede ser enviado como valor o como referencia. Como referencia cuando el parámetro apunta a la misma dirección que el argumento original. 

Como valor cuando se envía una copia del argumento original.  

Una función pura es aquella que no produce efectos secundarios. 

First class objects: cuando un tipo de dato puede ser asignado a una variable, retornado o enviado como argumento. Debe ser posible retornarlo, asignar a una variable, enviarlo como argumento. 

Hoisting: cuando las funciones y las variables pueden ser usadas antes de ser declaradas.

**# 4. Arreglos:**

Un arreglo es una colección de datos almacenados en una misma estructura. 

Un arreglo puede almacenar cualquier tipo de dato.

ForEach: método para recorrer un arreglo. 

Map: genera un nuevo arreglo después de aplicar una operación de modificación para cada elemento de la colección original. 

Filter: sirve para quitar elementos aplicando una condición. 

Reduce: permite aplicar una operación de reducción a un arreglo, y poder reducirlo a un solo valor. 

Spread sintax: iterable de manera individual.

**# 5. Objetos y JSON:**

Declarar un objeto JSON: nombre de la propiedad, valor de la propiedad. No existe limite para la cantidad de propiedades. Para leer el valor se utiliza el nombre del objeto, seguido de un punto y luego el nombre de la propiedad. 

Shorthand syntax: declarar propiedades y métodos en los objetos JSON. 

Objetc.assing: duplicar objeto. 

Destructuring assignment: asignar propiedades de un objeto a variables independientes. 

Funciones constructoras: cuando se usa una función para crear objetos. 

**# 6. El contexto:**

Valor que tiene la palabra reservada "this". 

Arrow functions: el nombre de la función se adapta a la variable a la que fue asignada, las llaves pueden omitirse cuando la función es de una sola línea. 

call y apply: asignan un valor para this y además ejecutan la función. 

bind: permite asignar el valor de this sin que la función se ejecute. 

**# 7. Clases: **

En JavaScrpit las clases no existen, sino los prototipos. 

Las propiedades son asociaciones entre un nombre y un valor. 

Un método es una función la cual es propiedad de un objeto. 

Las propiedades y los métodos de una clase son públicos por defecto. 

EL método constructor se ejecuta de manera automática cuando se instancia un nuevo objeto de una clase. 

La herencia de clases permite que un objeto herede las propiedades de otro objeto. Se organiza como jerarquía. 

La encapsulación consiste en hacer objetos eficiente y seguros ocultando los detalles que no son relevantes. 

**# 8. Prototipos: **

Un prototipo es otro objeto que se utiliza como una fuente de propiedades alternativa.

**# 9. Programación asíncrona:**

Callback: función que se pasa como argumento a una operación asíncrona, con la expectativa de que dicha función sea ejecutada una vez que la operación termine. 

Promesas: alternativa a la sintaxis de callbacks. Objeto que probablemente produzca un error en el futuro. 

**# 10. Funciones asíncronas (async | await):**

Async: la declaración de función async define una función asíncrona, la cual devuelve un objeto AsyncFunction . Es posible definir también funciones asíncronas a través de una expresión de función async.

Await: la expresión await provoca que la ejecución de una función async sea pausada hasta que una Promise sea terminada o rechazada, y regresa a la ejecución de la función async después del término. Al regreso de la ejecución, el valor de la expresión await es la regresada por una promesa terminada.

**# 11. Módulos:** 

Los módulos son archivos que permiten compartir elementos de código con otros módulos. Son una estrategia para dividir el código que se desarrolla. Un módulo puede contener una clase o una biblioteca de funciones para un propósito específico.

ReadOnly imports: el modificador readonly indica que la asignación del valor se puede realizar en la propia declaración del campo, o bien, en un constructor de la misma clase. Una vez que el constructor de la clase finaliza, no se puede cambiar.

**# 12. Generadores e iteradores:**

Iteradores: un iterador se refiere al objeto que permite al programador recorrer un contenedor, particularmente listas, .​​​Varios tipos de iteradores se suministran frecuentemente a través de una interfaz del contenedor. La interfaz y la semántica de un determinado iterador suelen ser fijas.

Generadores: un generador es una función especial en JavaScript que puede pausar su ejecución y retomarla en un punto arbitrario.

Se suele usar el “return vacío” dentro de una “función Generadora” para evitar escribir condicionales extra para terminar el código (y que el código quede más legible); por ejemplo, escribir un “return” dentro de un bucle que esté dentro de la función para que termine a la vez el bucle (hace de “break”) y a la función.

Los símbolos son un nuevo primitivo del lenguaje. Los símbolos son únicos. 

**# 13. Cadenas a fondo: **

En términos técnicos, las cadenas según la definición del lenguaje, son secuencias ordenadas de 0 más valores unsigned int de 16bits, usados principalmente para representar texto.

En JavaScript, a diferencia de otros lenguajes, no existe un tipo de dato para los caracteres que conforman una cadena, por lo que, sin importar si tu cadena está compuesta de 1 o varios elementos siempre serán una cadena.

Unicode es una codificación de caracteres de 16 bits que soporta la mayoría de los idiomas del mundo.

**# 14. Expresiones regulares: **

Las expresiones regulares son patrones que se utilizan para hacer coincidir combinaciones de caracteres en cadenas. En JavaScript, las expresiones regulares también son objetos.

