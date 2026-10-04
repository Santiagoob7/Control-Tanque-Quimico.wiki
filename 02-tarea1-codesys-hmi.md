# 02. Tarea 1: Implementación en CODESYS V3.5 y HMI

[Anterior: Planteamiento Teórico](01-planteamiento-teorico) | [Inicio](Home) | [Siguiente: Tarea 2 — OpenPLC Editor](03-tarea2-openplc-ladder)

---

## 1. Arquitectura Temporizada en CODESYS (`PLC_PRG`)

En la Tarea 1 se implementó en **CODESYS V3.5** un programa en lenguaje Ladder de **13 rungs** que permite operar el tanque `TK-01` en dos modos mediante el selector `bModoAuto`:

- **Modo Automático (`bModoAuto = TRUE`):** Cuatro temporizadores `TON` de 3 segundos en cascada (`tonNivelBajo`, `tonNivelMedio`, `tonNivelAlto` y `tonReinicio`) simulan el llenado progresivo del tanque en un ciclo continuo de 12 segundos:
  - **0 a 3 s:** Sensores en `(0, 0, 0)` -> Activa `H4_TanqueVacio`.
  - **3 a 6 s:** `tonNivelBajo.Q = 1` activa $B_1$ `(0, 0, 1)` -> Activa `H2_NivelBajo`.
  - **6 a 9 s:** `tonNivelMedio.Q = 1` activa $B_2$ `(0, 1, 1)` -> Activa `H1_NivelCorrecto`.
  - **9 a 12 s:** `tonNivelAlto.Q = 1` activa $B_3$ `(1, 1, 1)` -> Activa `H3_NivelAlto`.
  - **12 s:** `tonReinicio.Q = 1` abre el contacto NC del Rung 2 y reinicia la cascada a cero.
- **Modo Manual (`bModoAuto = FALSE`):** Deshabilita los temporizadores y permite activar cada sensor manualmente con los interruptores `bManual_B1`, `bManual_B2` y `bManual_B3` para inyectar fallas y probar la alarma `H5_ErrorSensor`.

---

## 2. Segmentos del Diagrama Ladder en CODESYS

### 2.1 Rungs 1 al 5: Marcha/Paro y Cascada de Bloques `TON` (`Ladder1CS.png`)
- **Rung 1:** Circuito de marcha/paro con enclavamiento para la bobina `bSistemaActivo`.
- **Rungs 2 al 5:** Cascada de los cuatro temporizadores `TON` (`PT = T#3S`) habilitada cuando `bSistemaActivo` y `bModoAuto` están en `TRUE`.

![Rungs 1 al 5 en CODESYS](Ladder1CS.png)

### 2.2 Rungs 6 al 10: Selector Auto/Manual y Salidas $H_4$, $H_2$ (`Ladder2CS.png`)
- **Rungs 6 al 8:** Conmutan el control de `B1_TanqueVacio`, `B2_NivelMinimo` y `B3_Rebose` entre las salidas `.Q` de los temporizadores (cuando `bModoAuto = TRUE`) y los switches manuales (cuando `bModoAuto = FALSE`).
- **Rungs 9 y 10:** Evalúan las ecuaciones de `H4_TanqueVacio` (`0, 0, 0`) y `H2_NivelBajo` (`0, 0, 1`).

![Rungs 6 al 10 en CODESYS](Ladder2CS.png)

### 2.3 Rungs 10 al 13: Salidas $H_1$, $H_3$ y Alarma $H_5$ (`Ladder3CS.png`)
- **Rungs 11 y 12:** Evalúan las condiciones de `H1_NivelCorrecto` (`0, 1, 1`) y `H3_NivelAlto` (`1, 1, 1`).
- **Rung 13:** Activa la alarma `H5_ErrorSensor` mediante las dos ramas paralelas `(B2 AND NOT B1)` y `(B3 AND NOT B2)`.

![Rungs 10 al 13 en CODESYS](Ladder3CS.png)

---

## 3. Diseño del HMI y Visibilidad Dinámica

El HMI representa a la izquierda el tanque `TK-01` dividido en tres bloques que cambian de gris a color cian (*Toggle color*) según se activan `B1`, `B2` y `B3`. A la derecha se ubican las cinco luces piloto ($H_1$ a $H_5$), los botones `START` y `STOP`, el selector `MODO: MANUAL / AUTO` y el panel inferior de pruebas manuales.

### Criterio de Nivel Experto: Visibilidad Dinámica (`PLC_PRG.bModoAuto`)
El panel inferior **`INYECCIÓN DE FALLAS (MODO MANUAL)`** tiene vinculada su propiedad **`State Variables -> Invisible`** a la variable **`PLC_PRG.bModoAuto`**:
- En **Modo Manual (`bModoAuto = FALSE`)**, el panel de interruptores aparece en pantalla para permitir forzar combinaciones de sensores.
- En **Modo Automático (`bModoAuto = TRUE`)**, el panel se oculta automáticamente para evitar manipulaciones accidentales durante el ciclo temporizado.

---

## 4. Estados del HMI en Simulación

### 4.1 Reposo y Modo Manual con Panel Visible (`HMI.png`)
Sistema apagado (`bSistemaActivo = FALSE`) en Modo Manual (`bModoAuto = FALSE`). Todas las luces están apagadas y el panel de inyección de fallas es visible:

![HMI en reposo y modo manual](HMI.png)

### 4.2 Modo Automático: Nivel Bajo y Panel Manual Oculto (`HMI2.png`)
Sistema en Modo Automático (`bModoAuto = TRUE`). El panel inferior desaparece automáticamente, el fondo del tanque (`B1`) se ilumina en cian y se enciende la luz amarilla **`H2: Nivel Bajo`**:

![HMI en modo automático con Nivel Bajo H2](HMI2.png)

### 4.3 Modo Automático: Rebose / Nivel Alto (`HMI3.png`)
Al completarse los 9 segundos en Modo Automático, los tres niveles del tanque están en cian (`B1`, `B2` y `B3` activos) y se enciende la luz amarilla **`H3: Nivel Demasiado Alto`**:

![HMI en modo automático con Rebose H3](HMI3.png)

### 4.4 Modo Manual: Inyección de Falla y Alarma $H_5$ (`HMI4.png`)
En Modo Manual (`bModoAuto = FALSE`) reaparece el panel de interruptores. Al activar `B1 Fondo` y `B3 Alto` dejando `B2 Medio` apagado (`1, 0, 1`), se enciende la luz roja **`H5: Error en Sensores`**:

![HMI en modo manual con falla de sensores H5](HMI4.png)

---

[Anterior: Planteamiento Teórico](01-planteamiento-teorico) | [Inicio](Home) | [Siguiente: Tarea 2 — OpenPLC Editor](03-tarea2-openplc-ladder)
