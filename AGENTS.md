# AGENTS.md — Proyecto CNC Multifuncional de 5 Ejes

## 1. Descripción general
Diseño y construcción de una máquina CNC multifuncional de **5 ejes** con sistema de **cabezales intercambiables** (conectores rápidos) para tres procesos:
- **Fresado (Milling)**
- **Impresión 3D**
- **Grabado láser**

**Área de trabajo objetivo:** 50 × 50 cm.  
**Presupuesto objetivo:** ~S/ 5,880 PEN (optimizado mediante kits importados).

---

## 2. Especificaciones técnicas fijas (NO cambiar sin autorización explícita)
- **Estructura:** Perfiles de aluminio estructural **4040 y 4080** (rigidez de grado industrial). No sugerir perfiles 2020 para la estructura principal.
- **Movimiento lineal:** Guías lineales **HGR15 / HGH15** y husillos de bolas **SFU1605** con soportes **BK/BF12**.
- **Actuación:** Motores paso a paso **NEMA 23 de lazo cerrado (closed-loop)** con drivers **Leadshine CL57T / CL57Y**.
- **Controlador y software:** **LinuxCNC** ejecutándose en una SBC (ej. Raspberry Pi 5 con kernel Real-Time) conectado por Ethernet a una tarjeta **Mesa 7i76EU**. No sugerir GRBL, Marlin ni placas Arduino para el control principal.
- **Cinemática e integración:** Modelado cinemático de 5 ejes bajo convención **Denavit-Hartenberg (DH)** y exploración de integración con **ROS 2**.

---

## 3. Estructura del repositorio
- `docs/`: Especificaciones, propuesta técnica y arquitectura de control.
- `bom/`: Lista de materiales (`bom_master.csv`) y scripts de cálculo de presupuesto.
- `cad/`: Notas de ensamblaje, tolerancias y referencias a Fusion 360 / Inventor.
- `electronics/`: Pinout de la Mesa 7i76EU, diagrama de potencia y cableado de cabezales.
- `linuxcnc/`: Archivos `.ini`, `.hal` y módulos de cinemática de 5 ejes.
- `scripts/`: Herramientas en Python y pruebas de integración con ROS 2.

---

## 4. Reglas de trabajo multi-agente (Antigravity, Codex, Claude)
1. **Fuente única de verdad:** Antes de proponer cambios, lee `PROGRESS.md` y la documentación relevante en `docs/`.
2. **Coherencia técnica:** Todo código, cálculo o diagrama debe respetar el hardware definido en la Sección 2.
3. **Actualización obligatoria:** Al finalizar cualquier tarea relevante, actualiza `PROGRESS.md` registrando qué se completó, qué decisiones se tomaron y cuál es el siguiente paso.
4. **Cierre y sincronización automática con Git (Obligatorio):**
   - Antes de empezar a editar, ejecuta `git status` para verificar que el árbol de trabajo esté limpio y que no haya cambios sin guardar de otro agente.
   - Al terminar una tarea y verificar que los cambios son correctos (y tras actualizar `PROGRESS.md`), ejecuta automáticamente:
     1. `git add .`
     2. `git commit -m "<tipo>: <resumen breve del cambio>"` (usando prefijos como `docs:`, `feat:`, `fix:`, `bom:`, `config:`).
     3. `git push`
   - **Seguridad:** Antes de hacer `git add .`, verifica que no existan archivos con claves/credenciales (`.env`, tokens) ni binarios CAD pesados sin listar en `.gitignore`.
5. **Idioma:** Documentación y comentarios técnicos en español; nombres de archivos, variables y código en inglés o convención estándar de LinuxCNC/ROS 2.