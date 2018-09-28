# Experimentos con las tiras de LED de neopixel

* **Hoja de datos**: [WS2812B.pdf](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf)
* Experimentos realizados por: Andrés Prieto-Moreno y Juan González-Gómez

# Nivel físico

(TODO)

# Nivel de bit

Los LEDs se controlan mediante **tranmisión serie**. El **periodo** de los bits es de **1.25 us** (nominal).  Si el pulso está a 1 durante 400ns, codifica un 0. Si lo está durante 800ns, un 1.

Por tanto, el esquema básico de envío de bits es enviar tics periódicos con T=1.25us, y usar dos temporizadores de 400 y 800ns.

Los temporizadores de mayor resolución que tenemos son los que miden el **tiempo en tics**. Para conseguir **400ns** y **800ns** necesitamos:

|Bit  | Tiempo nominal  |  tics  | Tiempo real | Error | Descripción |
|-----|-----------------|--------|-------------|-------|-------------|
|Bit 0|  400ns          |   5    |   417ns     | 17ns  | Tolerancia: +-150ns |
|Bit 1|  800ns          |   10   |   833ns     | 33ns  | Tolerancia: +-150ns |

El error es de 17ns y 33ns, que está dentro de lo permitido (tiene que ser menor de 150ns)



