# 05. Conclusiones y Comparativa en Simulación

[Anterior: Matriz de Pruebas](04-matriz-pruebas) | [Inicio](Home)

---

## 1. Comparación Técnica entre CODESYS V3.5 y OpenPLC Editor

La implementación del sistema de control del tanque `TK-01` en ambas plataformas permitió evaluar sus diferencias prácticas durante el diseño y la simulación:

| Aspecto Evaluado | CODESYS V3.5 (Tarea 1) | OpenPLC Editor (Tarea 2) |
| :--- | :--- | :--- |
| **Enfoque de Control Implementado** | Controlado por tiempo mediante 4 bloques `TON` de 3 segundos en cascada y selector Auto/Manual. | Controlado directamente por sensores discretos ($B_1, B_2, B_3$) sin retardos de tiempo. |
| **Edición en Lenguaje Ladder (`LD`)** | Organización automática de contactos y bloques sobre cada peldaño (*network*), facilitando programas más extensos (13 rungs). | Conexión directa de contactos y bobinas entre los rieles de alimentación izquierdo y derecho (6 rungs). |
| **Direccionamiento IEC 61131-3** | Uso de variables simbólicas locales dentro de `PLC_PRG`. | Asignación explícita de entradas (`%IX0.0` a `%IX0.4`) y salidas (`%QX0.0` a `%QX0.4`) en la tabla de variables. |
| **Interfaz Gráfica (HMI)** | Editor HMI integrado en el mismo entorno con animación de color (*Toggle color*) y visibilidad condicional (`Invisible`). | Sin editor HMI integrado; la verificación se realiza directamente sobre los rungs energizados en verde y el panel de variables. |
| **Tiempo de Respuesta en Simulación** | Transiciones gobernadas por los intervalos de `T#3S` en Modo Automático e inmediatas en Modo Manual. | Respuesta inmediata en un ciclo de escaneo (`T#20ms`) al forzar cualquiera de las entradas en `OpenPLC Simulator`. |

---

## 2. Análisis de los Resultados en Simulación

1. **Exactitud de las Ecuaciones Booleanas:** Los 8 casos de la matriz de pruebas resultaron exitosos (`PASS`). La inclusión de los tres sensores ($B_3, B_2, B_1$) en cada ecuación garantiza exclusión mutua entre las cinco luces ($H_1$ a $H_5$), evitando que dos indicadores se enciendan al mismo tiempo.
2. **Detección Efectiva de Fallas en Sensores ($H_5$):** La expresión simplificada `H5 = bSistemaActivo AND ((B2 AND NOT B1) OR (B3 AND NOT B2))` cubrió los cuatro estados físicamente incoherentes (`010`, `100`, `101` y `110`) usando solo dos ramas en paralelo, distinguiéndolos correctamente del estado normal de tanque vacío (`000` -> $H_4$).
3. **Ergonomía del HMI con Visibilidad Dinámica:** Vincular la propiedad `Invisible` del panel de inyección de fallas a la variable `PLC_PRG.bModoAuto` en CODESYS V3.5 permitió ocultar los controles manuales durante el ciclo automático y mostrarlos únicamente cuando el usuario selecciona el Modo Manual.

---

## 3. Referencias Bibliográficas

[1] J. Doncel and D. S. Buendia Londoño, "Automatización de Celda de Selección y Envasado de Mandarina — Fruver 1A S.A.," Universidad de La Sabana, Chía, Colombia, 2026. [Online]. Available: https://github.com/gevengood/Fruver_1A_Buendia_Doncel/wiki  
[2] International Electrotechnical Commission, *IEC 61131-3: Programmable controllers – Part 3: Programming languages*, Geneva, Switzerland: IEC, 2025.  
[3] K. H. John and M. Tiegelkamp, *IEC 61131-3: Programming Industrial Automation Systems*, 3rd ed. Berlin, Germany: Springer, 2021.  
[4] T. R. Alves et al., "OpenPLC: An open source alternative to automation," OpenPLC Project Documentation, 2023.  

---

[Anterior: Matriz de Pruebas](04-matriz-pruebas) | [Volver al Inicio](Home)
