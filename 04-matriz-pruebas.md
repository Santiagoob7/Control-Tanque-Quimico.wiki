# 04. Matriz de Pruebas y Validación en Simulación

[Anterior: Tarea 2 — OpenPLC Editor](03-tarea2-openplc-ladder) | [Inicio](Home) | [Siguiente: Conclusiones](05-conclusiones)

---

## 1. Matriz de Validación Experimental

La siguiente tabla resume los **8 casos de prueba** ejecutados en simulación (CODESYS V3.5 y OpenPLC Editor) para verificar el comportamiento del tanque `TK-01`:

| ID Caso | Modo de Operación | Estado Entradas (B3, B2, B1) | Salida Esperada | Salida Obtenida en Simulación | Evidencia Gráfica | Estado (PASS/FAIL) |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: |
| **Caso 1** | Reposo (Sistema desenergizado: `bStart = 0`, `bSistemaActivo = 0`) | `(0, 0, 0)` | Todas las luces apagadas ($H_1$ a $H_5 = 0$). Panel manual visible. | `bSistemaActivo = FALSE`; $H_1$ a $H_5$ en `FALSE`. | ![Caso 1](HMI.png) | **PASS** |
| **Caso 2** | Marcha y tanque vacío (`bSistemaActivo = 1`, 0 a 3 s) | `(0, 0, 0)` | **`H4 = 1`** (Tanque Vacío activo). Resto en `0`. | `H4_TanqueVacio = TRUE` (`%QX0.3 = 1`). | ![Caso 2](LadderOpenPLC.png) | **PASS** |
| **Caso 3** | Llenado a nivel bajo (`bSistemaActivo = 1`, Modo Auto 3 a 6 s) | `(0, 0, 1)` | **`H2 = 1`** (Nivel Bajo activo). Panel manual oculto en HMI. | `H2_NivelBajo = TRUE` (`%QX0.1 = 1`); fondo del tanque en cian. | ![Caso 3](HMI2.png) | **PASS** |
| **Caso 4** | Llenado a nivel nominal/óptimo (`bSistemaActivo = 1`, 6 a 9 s) | `(0, 1, 1)` | **`H1 = 1`** (Nivel Correcto activo). Resto en `0`. | `H1_NivelCorrecto = TRUE` (`%QX0.0 = 1`). | ![Caso 4](LadderOpenPLC2.png) | **PASS** |
| **Caso 5** | Condición de rebose/sobrellenado (`bSistemaActivo = 1`, Modo Auto 9 a 12 s) | `(1, 1, 1)` | **`H3 = 1`** (Nivel Alto / Rebose activo). Tanque lleno en HMI. | `H3_NivelAlto = TRUE` (`%QX0.2 = 1`); tres secciones en cian. | ![Caso 5](HMI3.png) | **PASS** |
| **Caso 6** | Inyección de Falla 1: Sensor desconectado en fondo ($B_2=1, B_1=0$) | `(0, 1, 0)` / `(1, 1, 0)` | **`H5 = 1`** (Alarma Error en Sensores activa). Resto en `0`. | `H5_ErrorSensor = TRUE` (`%QX0.4 = 1`) por rama `(B2 AND NOT B1)`. | ![Caso 6](Ladder3CS.png) | **PASS** |
| **Caso 7** | Inyección de Falla 2: Sensor superior activo sin intermedio ($B_3=1, B_2=0$) | `(1, 0, 1)` / `(1, 0, 0)` | **`H5 = 1`** (Alarma Error en Sensores activa). Panel manual visible. | `H5_ErrorSensor = TRUE` (`%QX0.4 = 1`) por rama `(B3 AND NOT B2)`. | ![Caso 7](HMI4.png) | **PASS** |
| **Caso 8** | Parada de emergencia / Pulsador STOP (`bStop = 1`) | `(X, X, X)` | **`bSistemaActivo = 0`**; apagado instantáneo de $H_1$ a $H_5$. | `bSistemaActivo = FALSE`; todas las bobinas caen a `0`. | ![Caso 8](Ladder1CS.png) | **PASS** |

---

## 2. Evidencia Gráfica por Caso de Prueba

### Caso 1: Estado de Reposo (Sistema Desenergizado)
Con `bSistemaActivo = 0` y `bModoAuto = 0`, todas las luces piloto están apagadas y el panel de inyección de fallas manual se muestra visible en la parte inferior del HMI:

![Evidencia Caso 1 - Reposo en HMI](HMI.png)

### Caso 2: Marcha y Tanque Vacío ($H_4$ Activo)
Con `bSistemaActivo = 1` y sensores en `(0, 0, 0)`, la ecuación `H4 (Vacío) = bSistemaActivo AND NOT(B3) AND NOT(B2) AND NOT(B1)` activa únicamente la salida `H4_TanqueVacio`:

![Evidencia Caso 2 - Rung de Tanque Vacío H4 en OpenPLC](LadderOpenPLC.png)

### Caso 3: Llenado a Nivel Bajo ($B_1 = 1 \rightarrow H_2$ Activo)
Con `(0, 0, 1)` en Modo Automático, se ilumina la sección inferior del tanque, se oculta el panel manual por visibilidad dinámica (`bModoAuto = TRUE`) y se enciende la luz amarilla `H2: Nivel Bajo`:

![Evidencia Caso 3 - Nivel Bajo H2 en HMI](HMI2.png)

### Caso 4: Llenado a Nivel Nominal / Óptimo ($B_1 = 1, B_2 = 1 \rightarrow H_1$ Activo)
Con `(0, 1, 1)`, la ecuación `H1 (Nivel Correcto) = bSistemaActivo AND NOT(B3) AND B2 AND B1` energiza la bobina `H1_NivelCorrecto`:

![Evidencia Caso 4 - Rung de Nivel Correcto H1 en OpenPLC](LadderOpenPLC2.png)

### Caso 5: Condición de Rebose / Sobrellenado ($B_1 = 1, B_2 = 1, B_3 = 1 \rightarrow H_3$ Activo)
Con `(1, 1, 1)`, el tanque se muestra completamente lleno en color cian y la ecuación `H3 (Nivel Alto) = bSistemaActivo AND B3 AND B2 AND B1` activa la luz `H3: Nivel Demasiado Alto`:

![Evidencia Caso 5 - Rebose H3 en HMI](HMI3.png)

### Caso 6: Inyección de Falla 1 — Sensor de Fondo en Cero ($B_2 = 1, B_1 = 0 \rightarrow H_5$ Activo)
Cuando $B_2 = 1$ y $B_1 = 0$, la primera rama paralela `(B2 AND NOT B1)` del peldaño de alarma energiza `H5_ErrorSensor` e impide el encendido de cualquier luz de nivel normal:

![Evidencia Caso 6 - Rung de Alarma H5 en CODESYS](Ladder3CS.png)

### Caso 7: Inyección de Falla 2 — Sensor Superior sin Intermedio ($B_3 = 1, B_2 = 0 \rightarrow H_5$ Activo)
En Modo Manual (`bModoAuto = FALSE`), al activar los switches `B1 Fondo` y `B3 Alto` con `B2 Medio` apagado `(1, 0, 1)`, la rama `(B3 AND NOT B2)` enciende inmediatamente la luz roja `H5: Error en Sensores`:

![Evidencia Caso 7 - Falla (1,0,1) y Alarma H5 en HMI](HMI4.png)

### Caso 8: Parada de Emergencia / Pulsador STOP
Al presionar `bStop = 1`, se abre el contacto normalmente cerrado del Rung 1, desactivando `bSistemaActivo`, apagando todas las luces ($H_1$ a $H_5$) y reiniciando los temporizadores:

![Evidencia Caso 8 - Corte por bStop en Rung 1](Ladder1CS.png)

---

[Anterior: Tarea 2 — OpenPLC Editor](03-tarea2-openplc-ladder) | [Inicio](Home) | [Siguiente: Conclusiones](05-conclusiones)
