## Introducción

Objetivo: Codificar los bits de una memoria de igual modo que en el zx-spectrum (en el proceso de carga). La información de la codificación la estoy sacando de este artículo de la wikipedia:

https://en.wikipedia.org/wiki/ZX_Spectrum_software

## Codificación de los bits

* Modulación por anchura de pulso. La información va en la anchura del pulso
## Teclado

El chasquido que se escucha al apretar las teclas del espectrum es debido a que es de duración muy corta. Si se hace un beep .001,0 se obtiene el mismo sonido.

Con la variable del sistema situada en la dirección 23609 se controla la duración. Si se pone la máxim (255) se obtiene un tono de 5680Hz (muy agudo). Pero al reproducirse tan poco tiempo suena como el chasquido
