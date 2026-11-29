# CIDESI_CM05 — paquete de tecnología de KLayout

Proceso CMOS **CIDESI_CM05**: reglas escalables con **λ = 2.5 µm**, longitud
mínima de canal de 5 µm, **dos niveles de metal y un polisilicio**, pozo N y
transistores n y p.

Laboratorio Nacional de Micro y Nano Tecnologías (**LNunT**), Centro de
Ingeniería y Desarrollo Industrial (**CIDESI**), Querétaro, México.
Pensado para el esquema de oblea multiproyecto (MPW) y para capacitación en
diseño de circuitos integrados.

**Versión 0.9.2** · Licencia **GPL-2.0** (ver `LICENSE` y `NOTICE`)

---

## Requisitos

**KLayout 0.28.13 o más reciente.** El paquete se entrega por protocolo Git
desde GitHub y el gestor de paquetes de KLayout lo soporta a partir de esa
versión. Está declarado en `grain.xml` como `api-version`.

## Instalación

Desde el gestor de paquetes de KLayout: **Tools → Manage Packages**, y buscar
`CIDESI_CM05`.

A mano, clonando el repositorio en la carpeta `salt` de KLayout:

```
~/.klayout/salt/CIDESI_CM05          (Linux y macOS)
%HOMEPATH%\KLayout\salt\CIDESI_CM05  (Windows)
```

> **Ojo con las dos carpetas.** KLayout ejecuta el paquete **instalado** en su
> carpeta `salt`, que no siempre es el clon de git. En una máquina donde son
> carpetas distintas, hacer `git pull` en el clon no cambia lo que KLayout
> corre: hay que actualizar el paquete desde el gestor.

## Qué trae

| Carpeta | Contenido |
|---|---|
| `tech/CIDESI_CM05/` | `CIDESI_CM05.lyt` y `.lyp`: tecnología, conectividad y capas |
| `tech/CIDESI_CM05/drc/` | `drc.lydrc`: deck de DRC, 170 reglas, λ = 2.5 y `SUBM` |
| `tech/CIDESI_CM05/lvs/` | `EXT.lylvs`, `LVS.lylvs`, `PEX.lylvs`: extracción, comparación y parásitos |
| `tech/CIDESI_CM05/macros/` | Parámetros de proceso, PCells y utilidades |
| `tech/CIDESI_CM05/models/` | `CM05_models.lib`: modelos SPICE de MOS y pasivos |
| `tech/CIDESI_CM05/xsection/` | `CIDESI_CM05.xs`: corte transversal del proceso |
| `tech/CIDESI_CM05/d25/` | Vista 2.5D |
| `tech/CIDESI_CM05/libraries/` | `CM05_celdas.gds`: celdas estándar y pads |
| `doc/readme.html` | **Guía de proceso y de diseño físico.** Empieza por aquí |

### PCells

Dos bibliotecas se registran al cargar la tecnología:

- **`CM05_PCells`** — `Mosfet`, `ResistorHiRes`, `CapacitorMIP`,
  `CapacitorMIM`, `BulkTap`, `GuardRing`, `CutArray`.
- **`CM05_ResLib`** — `ResistorSerpentine`.

### Correr el DRC en lote

```bash
klayout -b -r tech/CIDESI_CM05/drc/drc.lydrc \
        -rd input=mi_layout.gds -rd output=reporte.lyrdb
```

La variable del reporte se llama `output`. Con `-rd topcell=` se elige la
celda: el deck **requiere una sola celda top**.

---

## Estado y limitaciones

Este paquete es **preliminar**. Lo que sigue no son defectos ocultos, es el
alcance real de lo que hay hoy.

### La biblioteca de celdas está pendiente de regenerarse

**`tech/CIDESI_CM05/libraries/CM05_celdas.gds` es de agosto de 2026**, anterior a la revisión 2
del contrato de fila. Sus celdas tienen los rieles de alimentación
retranqueados 7.5 µm por lado, así que **al colocarlas en fila la
alimentación no se conecta por abutment**: hay que rutear VDD y GND a mano.

Las celdas corregidas viven en el repositorio de desarrollo
[`RodSchz/CM05_CELLS`](https://github.com/RodSchz/CM05_CELLS), donde la
biblioteca se regenera y se verifica contra el contrato de fila antes de
traerla aquí. Hasta que eso cierre, **trata estas celdas como referencia de
estilo, no como biblioteca de producción**.

### El DRC no lo verifica todo

La guía HTML tiene la lista completa en la sección 6. Lo que más conviene
tener presente:

- La **distancia del NMOS al pozo** y el **encierro de los contactos de
  sustrato** no se revisan: esas reglas se evalúan contra el pozo P, que CM05
  no dibuja. Mantener 15 µm (6λ) y 7.5 µm (3λ) a mano.
- La **regla 3.5 exige 1 µm y reporta 2.5 µm** en el mensaje. Diseñar con
  2.5 µm.
- **No hay regla de latch-up**: se recomienda un contacto de pozo o sustrato
  cada ~50 µm en las filas de celdas, y anillos de guarda alrededor de los
  bloques analógicos.
- **No hay reglas para los pads ni la pasivación** (`Glass`, 52/0).
- El grabado de aluminio es **húmedo** y quita ~0.29 µm por lado, sin que el
  deck lo compense: una línea de Metal1 al mínimo de 7.5 µm llega a silicio
  con ~6.9 µm.

### Los modelos son ajuste a TCAD, no medición

- `CM05_models.lib` rev. preliminar 3 se ajustó a las curvas de Victory Device
  de la corrida TCAD CM05v3. **Nada está medido en silicio.**
- **Solo existe el corner `tt`.** No hay `ff` ni `ss`, así que hoy es
  imposible simular esquinas de proceso.
- **No hay modelo de Monte Carlo**, así que el error de apareamiento no se
  puede simular.
- El **PMOS no es confiable en subumbral**: su `VTO` de nivel 3 es el de
  inversión fuerte y queda ~0.25 V desplazado respecto al TCAD.
- Los **pasivos están sin medir**: las resistencias de hoja y las densidades
  de capacitancia salen del apilamiento del `.xs`, cuyo traveler termina en
  Metal 1.

### Capas que el archivo de capas declara y el proceso no tiene

El `.lyp` hereda de la plantilla original las capas de Metal3 a Metal9, Via2 a
Via8, Poly2, DeepNwell y otras. **CM05 tiene dos metales y un polisilicio**:
esas capas no existen y no hay que dibujar en ellas. El deck de DRC las tiene
desactivadas con `NBR_OF_METALS = 2`.

---

## Licencia y procedencia

**GPL versión 2.** El texto completo está en `LICENSE`.

Este paquete **no se escribió de cero**: su esqueleto se tomó del proyecto
[MOSIS_SCMOS_for_KLayout](https://github.com/laurentc2/MOSIS_SCMOS_for_KLayout),
licenciado bajo GPL-2.0. **`NOTICE` detalla** qué archivos derivan de ahí, con
sus fechas de modificación, y cuáles se escribieron en CIDESI.

La GPL-2.0 de este paquete no viene de usar la API de KLayout —su autor
sostiene que los scripts en Ruby y Python no son obra derivada— sino de la
licencia del proyecto del que se tomó el esqueleto.

## Contacto

Dr. Rodolfo Sánchez Fraga · <rodolfo.sanchez@cidesi.edu.mx>
Coordinación de Circuitos Integrados, CIDESI.

## Documentos relacionados

- `doc/readme.html` — guía de proceso y de diseño físico
- `CHANGELOG.md` — qué cambió en cada versión
- `NOTICE` — procedencia y licencia, archivo por archivo
- [`RodSchz/CM05_CELLS`](https://github.com/RodSchz/CM05_CELLS) — repositorio
  de desarrollo de las celdas
