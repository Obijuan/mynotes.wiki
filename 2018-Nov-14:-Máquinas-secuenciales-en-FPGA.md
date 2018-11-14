## Introducción

Notas sobre el desarrollo de la teroría de máquinas secuenciales en FPGA

* **Retraso** (D): Parámetro definido como el número de tics desde que una máquina arranca hasta que aparece el tic de done. Como referencia: el retraso de un biestable D del sistema es 1. El retraso de un circuito combinacional es 0. El retraso de 2 biestables D encadenados es 2. El retraso de dos circuitos combinacionales encadenados es 0

## Componentes fundamentales

* **Detectos de flancos de subida**. Produce un "tic" cuando llega un flanco de subida
