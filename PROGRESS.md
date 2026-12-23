# PROGRESS.md — Estado del Proyecto CNC 5 Ejes

**Última actualización:** 2026-12-22  
**Fase actual:** Fase 1 — Consolidación de diseño, BOM y migración a entorno multi-agente.

---

## Decisiones cerradas
- Arquitectura de control definida: **LinuxCNC + SBC + Mesa 7i76EU**.
- Sistema mecánico base: perfiles **4040/4080**, guías **HGR15/HGH15**, husillos **SFU1605** (soportes BK/BF12).
- Actuadores: motores **NEMA 23 closed-loop** con drivers **CL57T / CL57Y**.
- Área útil objetivo: **50 × 50 cm** con cabezales intercambiables (fresado, impresión 3D, láser).
- Presupuesto meta: **~S/ 5,880 PEN**.

---

## Estado por subsistema
- [ ] **Documentación:** Migrar propuesta técnica (marzo 2026) y consolidar notas previas de Gemini, Claude y ChatGPT/Codex en `docs/`.
- [ ] **BOM y presupuesto:** Crear `bom/bom_master.csv` con precios actuales en USD/PEN, enlaces y cálculo de envío/impuestos.
- [ ] **Mecánica / CAD:** Validar longitudes exactas de perfiles 4040/4080 y husillos SFU1605 para garantizar 50×50 cm de recorrido útil real.
- [ ] **Electrónica:** Definir pinout completo de la Mesa 7i76EU (5 ejes Step/Dir, alarmas de drivers, E-Stop, relés y control de cabezales).
- [ ] **LinuxCNC:** Crear configuración base `.ini` y `.hal` para Mesa 7i76EU y perfiles por cabezal.
- [ ] **Cinemática 5 ejes:** Implementar modelo Denavit-Hartenberg y pruebas de límites articulares.

---

## Próximos pasos inmediatos
1. Crear la estructura de carpetas del repositorio e inicializar Git + GitHub (repositorio privado).
2. Volcar avances previos en `docs/importado/` y consolidar `docs/01_especificaciones.md`.
3. Poblar `bom/bom_master.csv` y auditar consumo eléctrico total y longitudes mecánicas.

---

## Registro de sesiones
- **2026-12-22:** Creación de `AGENTS.md`, `CLAUDE.md` y `PROGRESS.md` para unificar el flujo de trabajo entre Antigravity, Claude Code y Codex.