# Contexto consolidado: CNC multifuncional (fuente: ChatGPT)

> Compilado desde las conversaciones del proyecto ChatGPT “CNC” y páginas relacionadas de Notion. Trata las decisiones como propuestas históricas hasta que el usuario las confirme. Las conversaciones incluyen recomendaciones contradictorias y medidas tentativas; no las tomes como planos finales.

## Objetivo
Diseñar y construir una máquina multifuncional que integre impresión 3D multimaterial, fresado CNC, grabado y corte láser. Empezar con 3 ejes y dejar abierta una ampliación futura a 5 ejes (dos ejes rotacionales en la base). Se considera cambio de herramienta para extrusor, láser y fresadora.

## Diseño inicial conversado
- Estructura modular con perfiles de aluminio T-slot/V-slot, principalmente 2040 y 4040.
- Volumen de trabajo objetivo aproximado: 500 × 500 × 500 mm.
- Diseño paramétrico en Fusion 360; se mencionó importar perfiles de McMaster-Carr.
- Concepto de doble nivel con espacios para electrónica.
- Arquitectura mecánica híbrida propuesta: CoreXY para impresión; pórtico fijo/base móvil para CNC y láser. También se mencionó estudiar movimiento de Z sobre cuatro pilares. Esto requiere validación técnica antes de fijarse.
- Acoplamiento de herramientas: se consideró ISO20, todavía sin decisión final.
- Posibles futuras expansiones: nivelación automática, filtración, cámaras térmicas y módulos de herramienta.

## Electrónica y control propuestos
- Klipper para impresión 3D y LinuxCNC para fresado; se exploró Machinekit Workbench y una interfaz Qt/PyVCP para control local/remoto.
- Se mencionó ESP32/BLE.
- Motores propuestos para evaluar: NEMA 23 bipolar, 1.1 Nm, 400 pasos (0,9°); comparar lazo abierto y cerrado.
- Componentes recordados: GY-BNO08X/BNO085, Wemos D1 Mini (ESP8266), Li-Po 1800 mAh 804040, TP4056 y SS22F32. No se confirmó que todos formen parte del diseño final.

## Presupuesto y planificación
- Presupuesto inicial conversado: aproximadamente S/ 1000, flexible.
- Sin fecha límite definida.
- Se pidió un plan estructurado con fases, objetivos, cronograma/Gantt y presupuesto; no consta aquí que esté completado.

## Avance en Fusion 360
Conversaciones de julio–septiembre de 2025:
- Se empezó con un perfil de aluminio ajustado a 700 mm y se planteó construir un marco base aproximadamente de 700 × 700 mm.
- Se habló de dos perfiles largos y dos transversales, además de cuatro columnas 4040 de unos 700 mm.
- Se discutió si las traviesas deben ir entre los perfiles largos o por fuera. En distintos mensajes se dieron medidas de 600, 620, 660 y 680 mm según el supuesto de montaje y el ancho de perfil. Son ejemplos contradictorios/tentativos, no dimensiones aprobadas. Verificar la sección real del perfil y definir primero dimensiones exteriores/interiores y uniones.
- Guía de Fusion: mostrar origen/cuadrícula, usar parámetros (por ejemplo largo/ancho/altura), duplicar componentes, desanclar perfiles importados y aplicar uniones rígidas.
- Una respuesta recomendó perfiles de 700 mm por fuera y columnas en esquinas; otra discusión de medida asumió perfiles de 20 mm. No fusionar ambas recomendaciones sin revisar el modelo CAD.
- Próximas subtareas indicadas: investigar marco, modelarlo y acoplarlo a la máquina.

## Ideas modulares guardadas en Notion
- Rieles intercambiables y base ampliable.
- Acoplamiento rápido para fresado, láser, impresión y grabado.
- Controlador y conectores modulares; panel de control intercambiable; posible Wi‑Fi/Bluetooth.
- Reconocimiento de módulos, perfiles de materiales, calibración automática y compatibilidad con G-code, SVG y STL.
- Posible expansión a 4/5 ejes, cámara de supervisión, gestión de virutas/polvo y secuenciación de varios procesos.

## Estado visible en Notion (instantánea consultada)
- Proyecto CNC: “En curso”, prioridad alta.
- Tarea “Diseñar marco estructural”: “En curso”, prioridad alta. Subtareas: investigar, modelar y acoplar el marco.
- La página “Integración de Software” está en “Falta más información” y adjunta un PDF de arquitectura LinuxCNC/Machinekit/Klipper/Qt/PyVCP.
- Hay documentos y archivos vinculados en Notion que no están incluidos en este resumen. La fecha que aparece para la tarea era 2025-12-31; confirmar si sigue vigente.

## Decisiones pendientes / datos que faltan
1. Dimensiones exteriores, volumen útil real y perfiles exactos (sección, ranura, material).
2. Cinemática final por modo de trabajo y cómo se evita comprometer rigidez/seguridad al cambiar entre impresión, fresado y láser.
3. Componentes confirmados, cargas, husillo, guías, transmisiones, drivers y fuente.
4. Si el cambio de herramienta será manual o automático y estándar de acople.
5. Requisitos de seguridad para láser, fresado, polvo/viruta y parada de emergencia.
6. Presupuesto actualizado y disponibilidad de piezas.
7. Estado actual del diseño CAD y sus dimensiones reales.

## Fuentes
- Proyecto CNC (Notion): https://app.notion.com/p/2699ae06f5e980b1ab0ad2f5a54d681b
- Diseñar marco estructural (Notion): https://app.notion.com/p/2699ae06f5e980e4ac1ef4b6d2df679f
- Ideas para una máquina CNC modular (Notion): https://app.notion.com/p/2699ae06f5e98073b26df1b8364b9da4
- Integración de Software (Notion): https://app.notion.com/p/2719ae06f5e980bc92e3d67e58787f03
- Conversaciones ChatGPT dentro del proyecto CNC revisadas: “Resumen proyecto CNC 3D”, “Diseño marco Fusion 360”, “Verificación chat activo”.

## Nota para Antigravity
Usa este documento como contexto inicial, no como especificación cerrada. Antes de producir planos, listas de compra o instrucciones de fabricación, identifica las incertidumbres y solicita confirmación de dimensiones/decisiones. Mantén separadas las ideas futuras de los requisitos confirmados.
