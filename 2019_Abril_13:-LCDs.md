## Introducción

En el repo de mytest, en [este enlace](https://github.com/Obijuan/mytests/tree/master/2018-07-6-LCD) puse en marcha el LCD, pero lo dejé sin documentar y sin profundizar. [Carlos Venegas](https://github.com/charliva/icecrystal/commits?author=charliva) (Charli) ha creado la colección [icecrystal](https://github.com/charliva/icecrystal) para trabajar con los LCDs, y ¡está super bien!

Voy a hacer pruebas en la parte de bajo nivel, para documentar los tiempos e implementar la lectura del flag de busy

## LOG

### Sábado, 13 de Abril de 2019

Este es el primer ejemplo de icecrystal. Es una conexión a 8 bits. ¡A funcionado a la primera!

![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-04-13-LCD/lcd-01.jpg)

He hecho una primera medida con el saleae. La señal E está constantemente funcionando, con periodo de 1.5ms (y 50% de ciclo de trabajo)

La señal de RW está siempre a 0 (Siempre escrituras) y la de RS está a 0 en los primeros 8 comandos y luego se alterna: 1-0-1-0...

#### Pruebas

Vamos a lanzar un ciclo de lectura en el LCD. El bit de datos 7 lo vamos a introducir por una entrada para leer su valor....

Lo leemos siempre a 0. Eso cuadra. He probado a leerlo al arrancar el LCD y hay un momento en el que se pone a 1. Los datos no cuadran mucho, pero al menos parece que sí que se lee algo del LCD

Voy a repetir la medida, pero configurando el pin donde se conecta DB7 como E/S

Usando el pin como E/S parece que todo va bien. Leemos siempre busy a 0. Hay que intentar emitir un comando y lograr leer el flag de busy a 1...

Vaya, no consigo leerlo a 1. Siempre está a cero...

Vamos a probar con otro circuito de prueba: prueba 3. Al apretar sw1 se debe generar un ciclo de escritura y luego un ciclo de lectura. A ver qué se lee...

¡He conseguido leer el flag de busy!! :-)

Voy a jugar un poco con el circuito (prueba 4) para capturar el flag en su propio biestable y sacarlo por un LED para poder verlo sin el analizador

OK. Para reproducirlo hay que quitar la alimentación (desconectar por el usb, conectar otra vez) y darle al SW1. El LED se encenderá indicando que se ha leido el flag de busy

Lo siguiente será realizar varios ciclos de lectura, y no sólo uno, hasta observar que el flag de busy se pone a 0

SIIII. El fichero prueba6.ice ya funciona. Al darle a SW1 se escribe el comando y genera ciclos de espera hasta que busy se pone a 0. En ese momento termina

Mierda, falta alarma... el prueba6.ice no está bien. Continuo en el prueba7.ice. Lo que tengo implementando es que se para cuando busy se pone a uno, pero no es así. Tiene que repetirse el ciclo hasta que busy se ponga a 0...

Joder... ahora sí.. pffffff.... prueba7.ice OK! Funciona super bien!!!!!!

Se quita la alimentación del LCD y se vuelve a poner. Aparece la primera línea "en negro". Ponemos en prueba7.ice para que envíe el comando SET (0x38) que establece una conexión con el display de 8 bits y 2 líneas de funcionamiento. Apretamos SW1 y vemos cómo la primera línea deja de estar en negro

### Pruebas de espera

El controlador que hay ahora (prueba7.ice) escribe el comando y luego comprueba el flag de busy. Tal vez sería mejor al revés: primero hacer ciclos de lectura para comprobar está activo busy, y en ese caso se envía el comando. Una vez envíado no se comprobaría nada, se emitiría la señal comando terminado. ¿Tiene sentido? ¿Será compatible con el resto de máquinas? Vamos a probarlo

He empezado por hacer ejemplos simples de lectura y escritura. El último ejemplo de escritura (simple-write3.ice) envía comandos al LCD, uno a uno (manualmente). Estoy usando pines de E/S, donde la entrada de oe está a 1. ¡Funciona!

El último ejemplo de lectura es (simple-read-4.ice). Al apretar el puslador se leen los 8 datos provenientes del LCD y se muestran en los LEDs. Tengo que analizar bien los datos, pero aparentemente está funcionando

¡Ya está! Ya tengo el simple-write-read1.ice. Escribe un comando y a continuación realiza una lectura y deja el resultado en los LEDs. Podemos ver cómo la escritura funciona (porque aparecen caracteres en el LCD) y la lectura también: el flag de busy se activa (LED7) y la direccion del caracter en memoria aparece en los LEDs
 
¡Ya tengo repetición! **simple-write-read2.ice**. Funciona super bien!!!!

Ahora vamos a probarlo al revés. Queremos comprobar primero el flag de busy, y una vez que esté listo, hacer la escritura del comando. Este será el controlador definitivo que usaremos. Si lo que pides es lectura, entonces se hace sólo un ciclo. Si se pide escritura, se hacen los ciclos necesarios de lectura para que el controlador esté listo y luego se envía el comando.  Una vez que funcione, sobre este componente crearemos una máquina (por composición) que envíe varios comandos

simple-write-read3.ice Funciona. Primero comprueba si busy es cero y luego ejecuta el comando. Voy a realimentar a sí mismo para comprobar si se envía todo el rato el mismo comando

simple-write-read4.ice. Funciona! Primero hace lectura y si el LCD NO está ocupado entonces escribe. Lo siguiente es modificar ese controlador para que permita escribir comandos (siempre primero leyendo). Y que permita también la lectura. Si se pide lectura simplemente se hace un ciclo y se termina. Las entradas son los comandos de 9 bits, RW y el tic de ejecución. La salida es el bit de busy, el tic de final y los datos leidos (si era lectura). Una vez que funcione ese bloque hay que componerlo con una máquina y seguir haciendo pruebas....

OK. Ya tengo una primera versión funcionando: simple-write-read-7.ice. Me falta por probar el caso de que esté a busy... De moento congelo esa versión porque va bien!

He metido la realialimentación en simple-write-read-8.ice....y   ¡Funciona! ¡Se generan los ciclos de espera!!!! uuuuueeeeeeeeeeee :-)

### Pruebas de envío de varios comandos

Ejemplos de desarrollo a realizar y probar:

* Escritura de diferentes caracteres, usando un contador
* Escritura de la secuencia de inicialización
* Escritura a través del puerto serie

He probado a enviar diferentes caracteres (simple-write-read9.ice) y va muy rápido! He tenido que meter un retraso de 10ms enstre el stop y start de la máquina...

Estoy probando la secuencia de inicialización... pero no consigo que funcione. Indagando más (ejemplo simple-read-write-10.ice) he visto que el problema está en la escritura después de los ciclos de busy... que no se realiza (aunque en el cronograma aparece todo ok). Estoy enviando dos caracteres seguidos, y el segundo no lo imprime. Y no consigo encontrar el problema...

He encontrado errores en el cronograma. Los valores para el periodo de E no estaban bien. Me he asegurado de que se cumpla por lo alto (estoy metiendo más retraso del debido). Aún así, el efecto ocurre, un poco aleatorio. Con el nuevo cronograma, he añadio un retraso de 2.5usec antes de realizar la escritura (después del busy) y parece que funciona. Es el ejemplo simple-write-read-10.ice. Como funciona no lo toco y haré la pruebas en el simple-write-read-12.ice (El simple-write-read-11.ice lo dejo para pruebas en sucio)

SIIIIIII!! simple-write-read-12.ice envía 5 comandos: cls, y print("Hola")... funciona y es estable!!! Hay mucho margen de optimización y mejora... pero al menos ya es funcional

He heco pruebas con simple-write-read-13.ice y la conclusión es: Despues del ciclo de lectura donde se lee busy a 1, hay que esperar otro ciclo completo (1micro-seg = 12 ciclos del sistema) para poder hacer la escritura. Y así ya siempre es ESTABLE!

### LCD Low controller

Voy a empezar a hacer el controlador: lcd-low-controller-01.ice a partir del simple-write-read-13.ice. Iré poco a poco optimizando...

En este primer ejemplo se quiere asegurar la estabilidad. Enviamos 57 caracteres (para rellenar la memoria hasta que aparezcan las 2 lineas completas)

La vercion lcd-low-controller-02.ice es igual pero he añadido al comienzo los comandos de inicializacion del LCD: Set, Display ON y CLS. Luego se imprimen las dos líneas. Quitamos la alimentación del LCD. Arrancamos. Sale el LCD en estado no inicializado. Apretamos Sw1: Se inicializa y sale el texto!! Bien!!! :-)

Primera mini-optimización: He eliminado un timer en el ciclo de lectura: lcd-low-controller-03.ice

Nuevo componente: dos biestables encadendos. Documentados los módulos iniciales del controlador. Sigue funcionando con normalidad: lcd-low-controller-04.ice

Nueva version. He sustituido los dos timers del ciclo de lectura por un nuevo bloque: bus-cycle. Es lo mismo que los timers, pero en un bloque para que todo quede más compacto: lcd-low-controller-05.ice. Sigue funcionando con normalidad

Refactorización y documentaciónn: lcd-low-controller-06.ice

Preparado el cto de reloj y todo para convertirlo en bloque: lcd-low-controller-07.ice

¡Ya tengo el primer controlador! El componente está en lcd-raw.ice. Y el circuito de pruebas que envía lo que hay en una memoria: lcd-raw-test-1.ice

