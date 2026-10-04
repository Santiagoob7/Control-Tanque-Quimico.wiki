# 01. Planteamiento Teórico y Modelamiento Booleano

[Volver al Inicio](Home) | [Siguiente: Tarea 1 — CODESYS y HMI](02-tarea1-codesys-hmi)

---

## 1. Descripción del Proceso (`TK-01`)

El tanque químico `TK-01` se supervisa mediante tres sensores discretos de nivel ubicados a diferentes alturas ($B_1, B_2, B_3$) y una baliza de cinco luces piloto ($H_1$ a $H_5$), junto con dos pulsadores de mando (`bStart` y `bStop`) que controlan la memoria de marcha `bSistemaActivo`:

- **Entradas de Mando y Sensores:**
  - `bStart`: Pulsador de arranque del sistema.
  - `bStop`: Pulsador de parada general.
  - `B1` (`B1_TanqueVacio`): Sensor en el fondo del tanque (`1` = con líquido, `0` = vacío).
  - `B2` (`B2_NivelMinimo`): Sensor en el nivel medio/mínimo operativo (`1` = con líquido, `0` = sin líquido).
  - `B3` (`B3_Rebose`): Sensor en la parte superior para alerta de rebose (`1` = con líquido, `0` = sin líquido).

- **Salidas (Baliza Luminosa):**
  - `H1` (`H1_NivelCorrecto` - Verde): Nivel correcto ($B_1 = 1, B_2 = 1, B_3 = 0$).
  - `H2` (`H2_NivelBajo` - Amarillo): Nivel demasiado bajo ($B_1 = 1, B_2 = 0, B_3 = 0$).
  - `H3` (`H3_NivelAlto` - Amarillo): Nivel demasiado alto / rebose ($B_1 = 1, B_2 = 1, B_3 = 1$).
  - `H4` (`H4_TanqueVacio` - Rojo): Tanque vacío ($B_1 = 0, B_2 = 0, B_3 = 0$).
  - `H5` (`H5_ErrorSensor` - Rojo): Alarma de error por fallo o incoherencia en los sensores.

---

## 2. Tabla de la Verdad ($2^3 = 8$ Combinaciones)

Con el sistema en marcha (`bSistemaActivo = 1`), los tres sensores forman 8 combinaciones posibles:

| Caso | $B_3$ (Rebose) | $B_2$ (Medio) | $B_1$ (Fondo) | $H_4$ (Vacío) | $H_2$ (Bajo) | $H_1$ (Correcto) | $H_3$ (Rebose) | $H_5$ (Error) | Estado del Tanque |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | `0` | `0` | `0` | **`1`** | `0` | `0` | `0` | `0` | Tanque vacío |
| **1** | `0` | `0` | `1` | `0` | **`1`** | `0` | `0` | `0` | Nivel bajo |
| **2** | `0` | `1` | `0` | `0` | `0` | `0` | `0` | **`1`** | Error: $B_2$ activo con fondo $B_1$ en cero |
| **3** | `0` | `1` | `1` | `0` | `0` | **`1`** | `0` | `0` | Nivel correcto / óptimo |
| **4** | `1` | `0` | `0` | `0` | `0` | `0` | `0` | **`1`** | Error: $B_3$ activo con $B_2$ y $B_1$ en cero |
| **5** | `1` | `0` | `1` | `0` | `0` | `0` | `0` | **`1`** | Error: $B_3$ y $B_1$ activos con $B_2$ en cero |
| **6** | `1` | `1` | `0` | `0` | `0` | `0` | `0` | **`1`** | Error: $B_3$ y $B_2$ activos con $B_1$ en cero |
| **7** | `1` | `1` | `1` | `0` | `0` | `0` | **`1`** | `0` | Nivel alto / rebose |

---

## 3. Ecuaciones Booleanas del Sistema

A partir de las filas de la Tabla de la Verdad y considerando el enclavamiento de marcha `bSistemaActivo = (bStart OR bSistemaActivo) AND NOT(bStop)`, se obtienen directamente las ecuaciones de control:

- **Tanque Vacío ($H_4$ — Caso 0):**
  ```text
  H4 (Vacío) = bSistemaActivo AND NOT(B3) AND NOT(B2) AND NOT(B1)
  ```
  $$H_4 = \text{Activo} \cdot \overline{B_3} \cdot \overline{B_2} \cdot \overline{B_1}$$

- **Nivel Bajo ($H_2$ — Caso 1):**
  ```text
  H2 (Nivel Bajo) = bSistemaActivo AND NOT(B3) AND NOT(B2) AND B1
  ```
  $$H_2 = \text{Activo} \cdot \overline{B_3} \cdot \overline{B_2} \cdot B_1$$

- **Nivel Correcto ($H_1$ — Caso 3):**
  ```text
  H1 (Nivel Correcto) = bSistemaActivo AND NOT(B3) AND B2 AND B1
  ```
  $$H_1 = \text{Activo} \cdot \overline{B_3} \cdot B_2 \cdot B_1$$

- **Nivel Alto / Rebose ($H_3$ — Caso 7):**
  ```text
  H3 (Nivel Alto/Rebose) = bSistemaActivo AND B3 AND B2 AND B1
  ```
  $$H_3 = \text{Activo} \cdot B_3 \cdot B_2 \cdot B_1$$

- **Alarma de Error de Sensores ($H_5$ — Casos 2, 4, 5 y 6):**  
  Sumando y factorizando los cuatro casos inválidos ($\overline{B_3}B_2\overline{B_1} + B_3\overline{B_2}\overline{B_1} + B_3\overline{B_2}B_1 + B_3B_2\overline{B_1}$), se reduce a dos condiciones:
  ```text
  H5 (Error de Sensores) = bSistemaActivo AND ((B2 AND NOT B1) OR (B3 AND NOT B2))
  ```
  $$H_5 = \text{Activo} \cdot \left[ \left(B_2 \cdot \overline{B_1}\right) + \left(B_3 \cdot \overline{B_2}\right) \right]$$

---

## 4. Justificación de la Condición `(0, 0, 0)` frente a las Fallas de Sensores

La combinación $B_1 = B_2 = B_3 = 0$ no representa un error porque, cuando el tanque se descarga por completo, el líquido queda por debajo del sensor inferior $B_1$ y es físicamente normal que ninguno de los tres sensores entregue señal, activando únicamente el indicador de tanque vacío ($H_4$). En cambio, como el líquido llena el tanque de abajo hacia arriba, es imposible que un sensor superior detecte líquido mientras un sensor ubicado por debajo de él marque vacío; por ello, cualquier combinación donde $B_2 = 1$ con $B_1 = 0$, o donde $B_3 = 1$ con $B_2 = 0$, evidencia inmediatamente un sensor dañado o desconectado y dispara la alarma $H_5$.

---

[Volver al Inicio](Home) | [Siguiente: Tarea 1 — CODESYS y HMI](02-tarea1-codesys-hmi)
