# Contexto Base — Avances en Gemini (Proyecto CNC 5 Ejes)

**Fecha de corte:** 2026-12-22  
**Fuente:** Historial consolidado de diseño, cotización y arquitectura técnica en Gemini.

## 1. Concepto y alcance definidos
- **Máquina:** CNC multifuncional de **5 ejes**.
- **Procesos soportados:** Fresado (*milling*), impresión 3D y grabado láser.
- **Área de trabajo objetivo:** 50 × 50 cm.
- **Arquitectura modular:** Sistema de cabezales intercambiables mediante conectores rápidos para alternar entre herramientas manteniendo repetibilidad y rigidez.
- **Estado del proyecto:** Etapa de diseño, definición de arquitectura de control y cotización/sourcing de componentes.

## 2. Selección de hardware y arquitectura
- **Estructura mecánica:** Perfiles de aluminio estructural **4040 y 4080** para alcanzar rigidez de grado industrial (se descartan perfiles livianos 2020 para el marco principal).
- **Transmisión y guiado:**
  - Guías lineales **HGR15 / HGH15**.
  - Husillos de bolas **SFU1605** con soportes de extremo **BK/BF12** (se evaluaron largos de 19.68" y 650 mm como referencia).
- **Motores y drivers:**
  - Motores paso a paso **NEMA 23 de lazo cerrado (closed-loop)**.
  - Drivers **Leadshine CL57T / CL57Y**.
- **Sistema de control:**
  - **LinuxCNC** ejecutándose en una SBC (como Raspberry Pi 5 con kernel de tiempo real).
  - Tarjeta de interfaz Ethernet **Mesa 7i76EU** para el manejo determinista de los 5 ejes, entradas de alarma y E/S.
- **Cinemática y software avanzado:**
  - Modelado cinemático de 5 ejes bajo convención **Denavit-Hartenberg (DH)**.
  - Evaluación de integración con **ROS 2**.

## 3. Presupuesto y logística
- **Presupuesto estimado:** **S/ 5,880 PEN**, optimizado mediante kits importados (AliExpress / Amazon).
- **Referencias de precios revisadas:** Sets de husillos SFU1605 de 19.68" (~USD 43.99) y 650 mm (~USD 57.99) en Amazon.
- **Soporte documental y financiero:**
  - Propuesta técnica formal redactada en marzo de 2026.
  - Base técnica de escalado con LinuxCNC + Raspberry Pi (webinar Fabricum PUCP, enero 2026).
  - Subcuenta dedicada (`cnc`) y RUC 10 habilitado para importación de componentes electrónicos.

## 4. Puntos pendientes identificados en Gemini
1. Validar longitudes exactas de perfiles 4040/4080 y husillos SFU1605 para asegurar 50 × 50 cm de recorrido útil real.
2. Definir el diseño mecánico y eléctrico del sistema de cambio rápido de cabezales (fresado, extrusor 3D, láser).
3. Completar el pinout detallado de la Mesa 7i76EU y el cálculo de fuentes de alimentación para los 5 drivers + cabezales.
4. Generar los archivos base `.ini` y `.hal` de LinuxCNC y simular la cinemática de 5 ejes.