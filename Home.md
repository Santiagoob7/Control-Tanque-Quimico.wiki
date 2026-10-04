# Sistema de Monitoreo y Control de Nivel para Tanque Químico (TK-01)

**Universidad de La Sabana — Facultad de Ingeniería**  
**Asignatura:** Automatización Industrial e Internet Industrial de las Cosas (IIoT) — RA 2.3  
**Autor:** David Santiago Buendia Londoño
**Fecha:** 3 de Octubre de 2026  

---

## 1. Datos del Taller

| Campo | Detalle |
| :--- | :--- |
| **Taller** | Monitoreo y Control de Nivel para el Tanque Químico `TK-01` |
| **Software Utilizado** | CODESYS V3.5 (Tarea 1: Simulación temporizada y HMI) y OpenPLC Editor (Tarea 2: Control por sensores) |
| **Lenguaje de Programación** | Diagrama de Contactos / Lógica Escalera (*Ladder Diagram - LD*) bajo norma IEC 61131-3 |
| **Tiempo de Ciclo en OpenPLC** | `T#20ms` (Tarea cíclica `task0`, Prioridad `1`) |
| **Estado de Validación** | Pruebas en simulación completadas (`PASS`) |

---

## 2. Resumen del Taller

Este Taller se desarrolla y valida en simulación el sistema de monitoreo de nivel para el **Tanque Químico (`TK-01`)** mediante lógica Ladder. El sistema supervisa el nivel de líquido para evitar el desperdicio de producto por rebose y reducir el consumo de energía cuando el tanque se encuentra vacío o por debajo del nivel mínimo.

El tanque dispone de tres sensores discretos de nivel ($B_1, B_2, B_3$) y una baliza de cinco luces piloto ($H_1$ a $H_5$). Además de indicar los cuatro estados normales de llenado (Vacío, Nivel Bajo, Nivel Correcto y Rebose), la lógica detecta lecturas incoherentes por fallas en los sensores y activa una alarma de error ($H_5$).

El trabajo se divide en dos implementaciones:
1. **Tarea 1 (CODESYS V3.5):** Simulación controlada por tiempo mediante cuatro bloques `TON` en cascada, selector de Modo Automático / Modo Manual e interfaz HMI con visibilidad dinámica controlada por la variable `PLC_PRG.bModoAuto`.
2. **Tarea 2 (OpenPLC Editor):** Control directo por sensores discretos bajo el estándar IEC 61131-3 con direccionamiento de entradas (`%IX0.0` a `%IX0.4`) y salidas (`%QX0.0` a `%QX0.4`), validado en el simulador interno de OpenPLC.

---

## 3. Objetivos

- **Objetivo General:** Diseñar, implementar y validar en simulación el control de monitoreo de nivel y detección de fallas de sensores para el tanque `TK-01` usando lenguaje Ladder en CODESYS V3.5 y OpenPLC Editor.
- **Objetivos Específicos:**
  1. Plantear la Tabla de la Verdad de 8 combinaciones para los sensores ($B_3, B_2, B_1$) y deducir las ecuaciones booleanas de las cinco luces piloto ($H_1$ a $H_5$).
  2. Implementar en CODESYS V3.5 la simulación temporizada con bloques `TON` y un HMI interactivo con visibilidad dinámica para la inyección de fallas.
  3. Implementar en OpenPLC Editor el control directo por sensores con direccionamiento IEC 61131-3 (`%IX` y `%QX`).
  4. Comprobar mediante una matriz de 8 pruebas el funcionamiento en reposo, llenado normal, fallas de sensores y parada de emergencia (`STOP`).

---

## 4. Navegación de la Wiki

| Módulo | Página de la Wiki | Contenido |
| :---: | :--- | :--- |
| **00** | **[Inicio](Home)** | Resumen general, objetivos, referencias y declaración de uso de IA. |
| **01** | **[01. Planteamiento Teórico](01-planteamiento-teorico)** | Sensores ($B_1$ a $B_3$), luces ($H_1$ a $H_5$), Tabla de la Verdad y ecuaciones booleanas. |
| **02** | **[02. Tarea 1: CODESYS y HMI](02-tarea1-codesys-hmi)** | Cascada de temporizadores `TON`, lógica Ladder (Rungs 1 a 13), diseño HMI y visibilidad dinámica. |
| **03** | **[03. Tarea 2: OpenPLC Editor](03-tarea2-openplc-ladder)** | Control por sensores, direccionamiento IEC 61131-3 (`%IX` / `%QX`) y explicación de los 6 rungs. |
| **04** | **[04. Matriz de Pruebas](04-matriz-pruebas)** | Validación de los 8 casos de prueba en simulación con sus capturas de pantalla. |
| **05** | **[05. Conclusiones](05-conclusiones)** | Comparación entre CODESYS V3.5 y OpenPLC Editor y análisis de resultados en simulación. |

---

## 5. Referencias Bibliográficas

[1] J. Doncel and D. S. Buendia Londoño, "Automatización de Celda de Selección y Envasado de Mandarina — Fruver 1A S.A.," Universidad de La Sabana, Chía, Colombia, 2026. [Online]. Available: https://github.com/gevengood/Fruver_1A_Buendia_Doncel/wiki  
[2] International Electrotechnical Commission, *IEC 61131-3: Programmable controllers – Part 3: Programming languages*, Geneva, Switzerland: IEC, 2025.  
[3] K. H. John and M. Tiegelkamp, *IEC 61131-3: Programming Industrial Automation Systems*, 3rd ed. Berlin, Germany: Springer, 2021.  
[4] T. R. Alves et al., "OpenPLC: An open source alternative to automation," OpenPLC Project Documentation, 2023.  

---

### Declaración de Uso de Inteligencia Artificial (IA Generativa)

Para la elaboración de esta Wiki se utilizaron herramientas de Inteligencia Artificial Generativa como apoyo en la estructuración de la documentación en formato Markdown y revisión de estilo. El diseño de la lógica Ladder, la parametrización de variables, la construcción del HMI y las pruebas en simulación en CODESYS V3.5 y OpenPLC Editor fueron realizados y validados directamente por el autor.
