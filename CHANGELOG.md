# Registro de cambios — CIDESI_CM05

Paquete de tecnología de KLayout para el proceso CMOS CIDESI_CM05.
Las versiones corresponden a los tags `vX.Y` del repositorio.

---

## 0.9.2 — 29 de noviembre de 2026

Corrige la tarjeta que el gestor de paquetes de KLayout muestra antes de
instalar.

- **El `<screenshot>` de `grain.xml` traía los modelos preliminares** que la
  auditoría descartó, y es lo primero que ve quien abre el paquete:

  | Mostraba | Valor vigente |
  |---|---|
  | `R_SM1` Metal 1 = 0.05 Ω/□ | **0.11 Ω/□** |
  | `K'n` = 34.17 µA/V² | **82 µA/V²** |
  | `K'p` = 16.16 µA/V² | **16 µA/V²** |
  | `V_thn` = 0.58 V | **+0.95 V** |
  | `V_thp` = −0.98 V | **−1.78 V** |

  Con `K'n/K'p` = 2.11 en vez de 5.19, que es la razón imposible con un solo
  óxido de compuerta.
- Además rotulaba **dos renglones como "Metal 2"**, uno de ellos el poly, y
  daba `C_M1M2` en fF sin área.
- La tabla pasa a **las 31 especificaciones de la Tabla 1 del Manual de
  referencia CIDESI_CM05**, con la columna de procedencia de cada valor. El
  diagrama del corte transversal se conserva sin cambio.
- Las cinco capacitancias del manual se cruzaron contra lo que calcula
  `CM05_process.lym`: cuatro coinciden exactamente. `C_M1M2` no, así que se
  publica el valor del PDK, **0.023 fF/µm²** con IMD de 1.5 µm; los
  0.12 fF/µm² que el manual marca como "valor previo" implicarían un IMD de
  0.29 µm. **Queda por resolver cuál es el correcto.**
- **`grain.xml` baja de 482 a 200 KB**: la imagen estaba guardada en RGB y
  ahora va en paleta de 256 colores, que para texto y dibujo plano no pierde
  nada visible.

---

## 0.9.1 — 28 de noviembre de 2026

Primera versión que se publica en el índice de paquetes de KLayout.

Además de los cambios propios de esta versión, **libera el trabajo de proceso
de noviembre**, que se commiteó mientras `grain.xml` seguía marcando 0.9: el
tag `v0.9` es del 3 de septiembre y desde entonces entraron nueve commits de
contenido sin cambiar el número.

### Proceso y modelos

- **Modelos SPICE rev. preliminar 3**, ajustados por mínimos cuadrados a las
  curvas de Victory Device de la corrida TCAD CM05v3, con error rms de 0.6 %
  en el NMOS y 1.0 % en el PMOS. El cambio de fondo es que **los dos
  dispositivos comparten `TOX` = 29.4 nm**, como corresponde a una sola
  oxidación de compuerta; antes el NMOS declaraba 50.2 nm y el PMOS 25 nm, lo
  que hacía al PMOS casi tan fuerte como al NMOS y falseaba todo
  dimensionamiento. Con estos modelos el PMOS resulta **≈ 8 veces más débil
  por micra de ancho**.
- **Resistencias de hoja según el Manual de referencia v1**: difusión n de 25
  a **90 Ω/□**, difusión p de 30 a **208 Ω/□**, Metal 1 de 0.05 a
  **0.11 Ω/□**.
- **`gox_t` del corte transversal** de 0.02 a **0.0294 µm**.
- **Apilamiento dieléctrico según el manual**: óxido de campo de 0.40 a
  **0.66 µm** (0.80 al crecer menos 0.14 de las limpiezas posteriores), y
  `imd_cmp` de 0.80 a **0.00**, porque **el proceso no tiene planarización**.
- **Óxido de tapa integrado en el corte transversal**: 0.40 µm depositado,
  0.32 sobre el lado NMOS y 0.22 sobre el PMOS.
- **El grabado del aluminio se declara húmedo** y el corte deriva su ataque
  lateral. Queda `m1_etch = "humedo"` en el `.xs` como interruptor: si algún
  día pasa a seco, hay que revisar los filamentos en los escalones.

### Licencia

- **`grain.xml` declaraba GPLv3, que es una licencia que este paquete no puede
  otorgar.** El esqueleto de la tecnología viene de
  [MOSIS_SCMOS_for_KLayout](https://github.com/laurentc2/MOSIS_SCMOS_for_KLayout),
  que es **GPL-2.0 sin cláusula de "any later version"**. Corregido a
  **GPL-2.0**.
- `LICENSE` en la raíz del repositorio.
- **`NOTICE` nuevo** con la procedencia, por qué es la versión 2 y no la 3, y
  las tablas de qué archivos derivan del proyecto original y cuáles se
  escribieron en CIDESI.
- Encabezado de obra derivada en los 11 archivos derivados que admiten texto,
  con la fecha de modificación que exige la cláusula 2(a), y aviso de
  copyright de CIDESI en los 7 propios.

### Empaquetado

- **`api-version` = 0.28.13.** La entrega por protocolo Git desde GitHub
  requiere esa versión de KLayout como mínimo; el `README` del paquete decía
  0.27.
- **`installed-time` traía `2025-11-10T01:58:45`**, un dato que KLayout
  escribió al instalar el paquete en alguna máquina y que quedó commiteado.
  Vaciado.
- **`original-base-path` del `.lyt` apuntaba a
  `C:\Users\Equipo1\KLayout\salt\...`**, la ruta de otra máquina. Vaciado;
  KLayout resuelve `base_path` solo desde la ubicación del `.lyt`.
- `url` se documenta como campo que llena KLayout al instalar, no el autor.

### Documentación

- **La tabla de reglas de `doc/readme.html` listaba los valores de la variante
  SCMOS clásica mientras el deck corre con `SUBM = true`.** Seis de los trece
  valores publicados estaban mal, y los seis del lado permisivo:

  | Regla | Decía | Exige el deck |
  |---|---|---|
  | 1.2 Espaciado Nwell–Nwell | 22.5 µm | 45 µm |
  | 3.2 Espaciado Poly–Poly | 5.0 µm | 7.5 µm |
  | 3.2a Espaciado entre compuertas sobre Active | 5.0 µm | 7.5 µm |
  | 5.3 Espaciado contacto–contacto | 5.0 µm | 7.5 µm |
  | 5.2/6.2 Poly o Active encierra contacto | 2.5 µm | 3.75 µm |
  | 7.2 Espaciado Metal1 | 5.0 µm | 7.5 µm |

  No era hipotético: las 132 violaciones de `5.3 CT_space` de la celda `FFD`
  están todas a exactamente 5.0 µm, el valor que decía la guía.
- La tabla pasa a **las 40 reglas del Manual de referencia v1**, que ya había
  detectado la discrepancia y pedía corregir la guía.
- Sección nueva con **lo que el deck no verifica**.
- Se agrega la capa **HiRes (34/0)** a la tabla de pasivos: sin ella el LVS no
  reconoce un resistor.
- `README.md` y `CHANGELOG.md` en la raíz del repositorio.

### Pendiente conocido en esta versión

- **La biblioteca `tech/CIDESI_CM05/libraries/CM05_celdas.gds` es la de agosto de 2026 y sus
  celdas de fila no abutan.** Ver la advertencia en el `README`.
- **Defectos del deck de DRC**, documentados en la guía pero sin corregir:
  la regla 3.5 exige 1 µm y reporta 2.5; las reglas 2.3 y 2.4 del lado NMOS
  nunca se disparan porque se evalúan contra el pozo P, que CM05 no dibuja; y
  38 de las 170 constantes de regla se definen y nunca se usan.
- **Solo existe el corner `tt`** y no hay modelo de Monte Carlo.
- **Nada está medido en silicio**: los parámetros son ajuste a TCAD.

---

## 0.9 — 3 de septiembre de 2026

- Escritor SPICE compatible con LTspice para la extracción; LVS y PEX migrados
  a él.
- `CM05_process.lym` como fuente única de verdad de los parámetros de proceso.
- Reescritura de la extracción parásita del PEX.
- Corrección del techo de simulación del corte transversal.
- `poly_hires` renombrada a `poly`, y se documenta la convención de HiRes:
  hay **una sola capa de polisilicio**, y HiRes (34/0) es una capa de marcado
  que distingue los resistores intencionales.

## 0.8 — 16 de febrero de 2026

- Scripts separados en funciones **EXT, LVS y PEX**.
- Corrección de las celdas estándar en tamaños y uso del die outline.
- Se elimina del LVS el modelo de capacitor MiM que causaba conflictos.
- Cambios de visualización de Metal1, Active y contactos en el archivo de
  capas; se agregan scripts para las PCells más usadas.
- `.gitattributes`: normalización de fin de línea a LF en el repositorio.

## 0.7 — 21 de noviembre de 2025

- Actualización del script LVS.

## 0.6 — 20 de noviembre de 2025

- Corrección del script LVS.

## 0.4 — 20 de noviembre de 2025

- Carga inicial de la **biblioteca de celdas**, de los **modelos de
  simulación** y de la carpeta de **macros**.
- Actualización del archivo de capas y de la definición del script LVS.

## 0.3 — 10 de noviembre de 2025

- Corrección del archivo `.lyt` y de la configuración.

## 0.2 — 10 de noviembre de 2025

- Adaptación inicial a CIDESI_CM05: λ = 2.5 µm y dos niveles de metal.
- El deck `drc_SCMOS.lydrc` de la plantilla pasa a `drc.lydrc`.

## 0.1 — 10 de noviembre de 2025

- Carga inicial, a partir del proyecto
  [MOSIS_SCMOS_for_KLayout](https://github.com/laurentc2/MOSIS_SCMOS_for_KLayout).
  Ver `NOTICE`.
