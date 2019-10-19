## Introducción

En la web de [Metamath](http://us.metamath.org/) se encuentran todas las demostraciones formales de los fundamentos de las matemáticas. Está hecho de tal forma que cualquiera lo puede entender... y es una pasada

La lógica formal siempre me ha gustado muchísimo. Eso de bajar a los fundamentos de donde nace todo... ese encadenamiento de ideas simples para ir creando cosas más complejas siempre me ha fascinado

Ahora que tengo acceso a las demostraciones y axiomas fundamentales... me surge la pregunta: ¿Cómo se podría aplicar a la electrónica?

En la electrónica se usa el Álgebra de Boole y la lógica tiene mucho sentido pero se usa a nivel de operaciones, pero no como dedución. La operación lógica de implicación, por ejemplo, no se usa en electrónica.

Me gustaría investigarlo, haciendo circuitos de ejemplo. Seguramente no sirva para nada, pero me gusta esa idea de conectar ambos mundos: lógica formal y electrónica digital. Deducciones y operacionens digitales

## Log

### Miércoles, 16-oct-2019

En esta web:

http://www.sciweavers.org/free-online-latex-equation-editor

he encontrado una forma rápida de generar imágenes a partir de ecuaciones. Me puede venir bien para documentar

He hecho una primera prueba de un circuito que enciende un LED con un pulsador. El pulsador es la etiqueta p y la salida hacia el led es q.  El led se puede encender por otros mecanismos, no sólo el botón. Por ello, es muy acertado decir que ![](https://github.com/Obijuan/mynotes/raw/master/wiki/2019-10-16-Logica-formal-FPGA/p-imp-q.png)

Si se crea un bloque de implicación, nos puede servir para comprobar que en todo momento se está cumpliendo esta relación de implicación. Esta relación expresa causalidad. El LED puede estar encendido o apagado, de forma independiente. Pero en el momento en que p se activa, necesariamente q debe activarse, porque hay esa causalidad

He creado el bloque de implicación, y funciona...  Esto es interesante... tengo que seguir indagando
