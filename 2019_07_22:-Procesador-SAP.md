## Introducción

Información sobre el procesador SAP (Simple As Possible):

* [Design and implementation of the SAP-1 processor](https://es.slideshare.net/Jawad_Ahmad/sap-1-47400149)
* [Simulador del SAP-1](http://aserrano.es/portafolio/informatica-con-processing/sap1/) (URJC)
* Libro de referencia: Digital Computer Electronics. Albert Paul Malvino y Jerald A. (Editorial McGraw-Hill Education).

## Log

### Lunes, 22-Jul-2019

El procesador está pensado para implementarse con chips ttl y discretos. Yo voy a hacer una implementación usando FPGAs con lo cual no es necesario recrear todos los detalles de los chips ttls. Se puede simplificar mucho. Aunque en una primera implementación sí respetaré los nombres de las señales de control y su polaridad

#### Contador de programa PC:

Es un registro de 4 bits (con lo cual el SAP-1 sólo puede acceder a 16 posiciones de memoria). Las señales de entrada que tiene son:

* clk# : Entrada por flanco de bajada. 
* CP: Es un enable. Cuando CP=1 y llega flanco de bajada se incrementa el PC
* CLR#: Es un reset activo a nivel bajo (independiente de clk#). En cuanto se pone a 0 el PC se inicializa

Para acceder al bus W se tene que activar la señal Ep. Esto activa las tri-estado y conecta el PC con el bus. En vez de puertas tri-estado, en los sitemas on-chip se utilizan multiplexores y codificadores con prioridad


