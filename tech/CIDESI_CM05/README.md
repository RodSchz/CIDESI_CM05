<!--
  CIDESI_CM05 - paquete de tecnologia de KLayout para el proceso CMOS
  CIDESI_CM05 (lambda = 2.5 um, dos metales, un polisilicio).
  Laboratorio Nacional de Micro y Nano Tecnologias (LNunT), CIDESI.

  ESTE ARCHIVO DERIVA del proyecto MOSIS_SCMOS_for_KLayout,
    https://github.com/laurentc2/MOSIS_SCMOS_for_KLayout
  licenciado bajo GPL-2.0.
  Modificado en CIDESI para el proceso CIDESI_CM05: 2025-11-10 a 2025-11-20.

  Copyright (C) 2025-2026 CIDESI - Centro de Ingenieria y Desarrollo
  Industrial.

  Programa libre: puede redistribuirse y modificarse bajo los terminos de
  la GNU General Public License VERSION 2, publicada por la Free Software
  Foundation. Se distribuye SIN NINGUNA GARANTIA, ni siquiera la garantia
  implicita de COMERCIABILIDAD o APTITUD PARA UN PROPOSITO PARTICULAR.
  Vease el archivo LICENSE; la procedencia esta detallada en NOTICE.
-->

# CIDESI_CM05 para KLayout

## Requisitos

 * **KLayout 0.28.13 o más reciente.** El paquete se entrega por protocolo
   Git desde GitHub, y el gestor de paquetes de KLayout lo soporta a partir
   de esa versión. Está declarado en `grain.xml` como `api-version`.

## Parámetros del proceso

 * LAMBDA = 2.5um
 * NUMERO DE METALES = 2

## Estado

**Versión 0.9.2, preliminar.** Antes de usar el paquete conviene leer el
`README.md` y el `CHANGELOG.md` de la raíz del repositorio, y la guía
`doc/readme.html`.

> **La biblioteca `tech/CIDESI_CM05/libraries/CM05_celdas.gds` está pendiente de regenerarse.**
> Es de agosto de 2026, anterior a la revisión 2 del contrato de fila: sus
> celdas tienen los rieles retranqueados 7.5 µm por lado, así que al colocarlas
> en fila **la alimentación no se conecta por abutment**. Trátalas como
> referencia de estilo, no como biblioteca de producción.

Otras limitaciones conocidas: solo existe el corner `tt`, no hay modelo de
Monte Carlo, y ningún parámetro está medido en silicio. La lista completa está
en el `README.md` de la raíz.
