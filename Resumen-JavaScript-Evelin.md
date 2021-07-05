**1. Introducción**

-JavaScript ayuda a las aplicaciones va ser más dinámicas.

-Un entorno de ejecución es el lugar donde podemos ejecutar el código.


**2. Conceptos básicos**

**3. Fundamentos de funciones**


**4. Arreglos**

-Un arreglo es una colección de datos agrupados en una sola estructura.

-{} contiene bloques, cada uno de ellos es un dato que forma parte del arreglo.

-Principalmente se usan los arreglos para leer cada dato que se coloca de manera ordenada.

-Características: 

-Almacenan cualquier dato de primera clase.

-Una de sus propiedades es su longitud (cantidad de elementos dentro del arreglo).

-La posición de de los elementos inician a contar desde cero (el primer elemento del arreglo tiene como valor 0).

-Definir un arreglo: let arreglo =[];

**5. Objetos y JSON**

-La programación orientada a objetos se basa en objetos que contienen datos y funciones.

-Un objeto es una combinación propiedades que describen a ese objeto, junto con una serie de instrucciones que puede ejecutar el objeto, cada objeto almacena y modifica información.

-Se trata de que cada objeto realice tareas pequeñas y así todo el trabajo de cada objeto cumplan con solucionar un problema grande.

-Cada propiedad se separa con una coma.

**6. El contexto**

-This es un objeto global (Window).

-Un el momento de la ejecución se le asigna el valor a this.

-Solo si es una sola línea de código se pueden omitir las llaves y se crea un retorno implícito.

**7. Clases**

-Las clases no existen, son bases que no cambian la estructura del lenguaje, se usa para definir objetos: class nombre de la clase {}

-Las propiedades se pueden asignar a this.

-El método constructor ejecuta instrucciones de inicialización. Este método de ejecuta de manera inmediata.

-Se hace una copia del padre y pasa al hijo y así sucesivamente, así como pasa con nosotros.

**8. Prototipos**

-Cuando se crea un objeto de una función se usa new.

-El prototipo chain o cadena, hace referencia al enlace que se crea entre prototipos que tienen su propio prototipo.

-Cuando buscamos un método o una propiedad en un objeto, se buscará inicialmente en el objeto y luego en la cadena de prototipos.


**9.  Programación asíncrona**

-Se puede indicar que algunas tareas pasen a segundo plano y esperen a su turno para ser reanudadas y ejecutadas.

-En JavaScript solo puede ejecutar una tarea a la vez.

-Cuando una tarea tarda demasiado se dice que bloquea las demás instrucciones.

-Callbacks: es una función que pasa como argumento a una operación asíncrona, esta operación se ejecuta cuando la operación termina.

-Callback Hell: funciones dentro de una función.

-Catch permite saber si algo salió mal en la operación asíncrona.
 
-Una promesa es un objeto que probablemente produzca un valor a futuro.

-Estados de las promesas:

Fullfiled: la promesa se completó con éxito.

Rejected: la promesa no se completó con éxito.

Pending: la operación no ha terminado.

Settled: la promesa terminó, ya sea con éxito o error.

**10. Funciones asíncronas (async | await)**

-En las operaciones asíncronas no se sabe cuándo van a terminar, por lo que debe existir un mecanismo que nos informe sobre si una tarea vha sido completada o no.

-Async -> hace modificaciones adecuadas para que una función síncrona retorne una promesa.

-Await -> se escribe antes de la promesa. Evita tener que utilizar then o funciones asíncronas.

-Manejar errores en promesas -> se pasa una función Val método catch para manejar el error.

**11. Módulos**

-Los módulos son archivos que nos permiten compartir elementos de código con otros módulos, podemos compartir clases, elementos, variables, funciones, etc.

-Readonly: es una característica de los elementos que no pueden modificar su valor, solo se puede leer la información que llevan.

**12. Generadores e iteradores**

-Iterar sobre un rango se datos. Es cualquier objeto que implementa el protocolo de iterador.

-Done: es un booleano que indica si el iterador ha terminado de producir valores, cuando es verdadero significa que el iterado se ha completado, producirá más información si es falso y podemos continuar con la iteración.

**13. Cadenas a fondo**

-Son representadas en forma de texto.

-En JavaScript no existe un tipo de dato para los caracteres que conforman una cadena, sin importar si la cadena es de 1 o varios elementos siempre será una cadena.

-Las cadenas son inmutables: todas las operaciones que se hagan sobre una cadena generarán nuevas cadenas en lugar de modificar la original.

**14. Expresiones regulares**

-Las expresiones regulares nos permiten trabajar con patrones regulares de búsqueda sobre texto, esto nos permite validar que una cadena cumpla con el formato específico para hacer búsquedas más avanzadas basadas en patrones.

-Puede crearse encerrando en los delimitadores // o utilizando el constructor recuerdo para insaciar una nueva expresión regular.

-Una expresión regular básica se ve como cualquier cadena encerrada entre dos diagonales.
