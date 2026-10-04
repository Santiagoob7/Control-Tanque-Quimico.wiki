# 03. Tarea 2: Implementación en OpenPLC Editor (IEC 61131-3)

[Anterior: Tarea 1 — CODESYS y HMI](02-tarea1-codesys-hmi) | [Inicio](Home) | [Siguiente: Matriz de Pruebas](04-matriz-pruebas)

---

## 1. Control Directo por Sensores Discretos

En la Tarea 2 se implementó el control del tanque `TK-01` en **OpenPLC Editor** cambiando el enfoque temporizado por un **control reactivo directo por sensores**. Se eliminaron los bloques `TON` para que el PLC evalúe directamente el estado de las entradas discretas en cada ciclo de escaneo (`T#20ms`, configurado en `task0` dentro de `project.json`).

---

## 2. Tabla de Direccionamiento IEC 61131-3

De acuerdo con el archivo `Proyecto_OpenPLC_Tanque/pous/programs/main.ld`, las variables del programa `main` utilizan el siguiente direccionamiento bajo la norma **IEC 61131-3**:

| # | Nombre de Variable | Tipo | Dirección IEC | Descripción |
| :-: | :--- | :---: | :---: | :--- |
| `0` | `bStart` | `BOOL` | **`%IX0.0`** | Pulsador de arranque (Marcha) |
| `1` | `bStop` | `BOOL` | **`%IX0.1`** | Pulsador de parada |
| `2` | `B1_TanqueVacio` | `BOOL` | **`%IX0.2`** | Sensor inferior B1 |
| `3` | `B2_NivelMinimo` | `BOOL` | **`%IX0.3`** | Sensor intermedio B2 |
| `4` | `B3_Rebose` | `BOOL` | **`%IX0.4`** | Sensor superior B3 (Rebose) |
| `5` | `H1_NivelCorrecto` | `BOOL` | **`%QX0.0`** | Luz Verde (Nivel óptimo) |
| `6` | `H2_NivelBajo` | `BOOL` | **`%QX0.1`** | Luz Amarilla (Nivel bajo) |
| `7` | `H3_NivelAlto` | `BOOL` | **`%QX0.2`** | Luz Amarilla/Naranja (Rebose) |
| `8` | `H4_TanqueVacio` | `BOOL` | **`%QX0.3`** | Luz Roja (Tanque vacío) |
| `9` | `H5_ErrorSensor` | `BOOL` | **`%QX0.4`** | Luz Roja (Alarma de sensor) |
| `10` | `bSistemaActivo` | `BOOL` | *(Memoria interna)* | Memoria interna de marcha |

![Declaración de variables en OpenPLC Editor](VaribalesOpenPLC.png)

---

## 3. Desglose de los 6 Rungs en OpenPLC Editor

### 3.1 Rungs 1, 2 y 3 (`LadderOpenPLC.png`)

![Rungs 1, 2 y 3 en OpenPLC Editor](LadderOpenPLC.png)

- **Rung 1 — Enclavamiento de Marcha / Paro (`bSistemaActivo`):**  
  Contacto `NO` de `bStart` (`%IX0.0`) en paralelo con contacto `NO` de retención `bSistemaActivo`, y en serie con el contacto `NC` de `bStop` (`%IX0.1`). Activa y retiene la memoria `bSistemaActivo`.
  - `bSistemaActivo = (bStart OR bSistemaActivo) AND NOT(bStop)`

- **Rung 2 — Tanque Vacío (`H4_TanqueVacio` - `%QX0.3`):**  
  Contacto `NO` de `bSistemaActivo` en serie con tres contactos `NC` (`B3_Rebose`, `B2_NivelMinimo` y `B1_TanqueVacio`). Enciende $H_4$ cuando ningún sensor detecta líquido (`0, 0, 0`).
  - `H4 (Vacío) = bSistemaActivo AND NOT(B3) AND NOT(B2) AND NOT(B1)`

- **Rung 3 — Nivel Bajo (`H2_NivelBajo` - `%QX0.1`):**  
  Contacto `NO` de `bSistemaActivo` en serie con `B3_Rebose` (`NC`), `B2_NivelMinimo` (`NC`) y `B1_TanqueVacio` (`NO`). Enciende $H_2$ cuando solo el sensor inferior detecta líquido (`0, 0, 1`).
  - `H2 (Nivel Bajo) = bSistemaActivo AND NOT(B3) AND NOT(B2) AND B1`

---

### 3.2 Rungs 4, 5 y 6 (`LadderOpenPLC2.png`)

![Rungs 4, 5 y 6 en OpenPLC Editor](LadderOpenPLC2.png)

- **Rung 4 — Nivel Correcto (`H1_NivelCorrecto` - `%QX0.0`):**  
  Contacto `NO` de `bSistemaActivo` en serie con `B3_Rebose` (`NC`), `B2_NivelMinimo` (`NO`) y `B1_TanqueVacio` (`NO`). Enciende la luz verde $H_1$ en el nivel nominal (`0, 1, 1`).
  - `H1 (Nivel Correcto) = bSistemaActivo AND NOT(B3) AND B2 AND B1`

- **Rung 5 — Nivel Alto / Rebose (`H3_NivelAlto` - `%QX0.2`):**  
  Cuatro contactos `NO` en serie (`bSistemaActivo`, `B3_Rebose`, `B2_NivelMinimo` y `B1_TanqueVacio`). Enciende $H_3$ cuando los tres sensores están activos (`1, 1, 1`).
  - `H3 (Nivel Alto/Rebose) = bSistemaActivo AND B3 AND B2 AND B1`

- **Rung 6 — Alarma de Error en Sensores (`H5_ErrorSensor` - `%QX0.4`):**  
  Contacto `NO` de `bSistemaActivo` seguido de dos ramas en paralelo: la rama superior con `B2_NivelMinimo` (`NO`) y `B1_TanqueVacio` (`NC`), y la rama inferior con `B3_Rebose` (`NO`) y `B2_NivelMinimo` (`NC`). Enciende la alarma roja $H_5$ ante cualquier incoherencia en los sensores.
  - `H5 (Error de Sensores) = bSistemaActivo AND ((B2 AND NOT B1) OR (B3 AND NOT B2))`

---

[Anterior: Tarea 1 — CODESYS y HMI](02-tarea1-codesys-hmi) | [Inicio](Home) | [Siguiente: Matriz de Pruebas](04-matriz-pruebas)
