# Hackaton · Words as Components
**Estado:** Propuesta abierta · En revisión  
**Fecha:** Finales de mayo 2026 · 2 días  
**Responsable:** Ana P. Echegoyen · UX Writing · UX Product Design

---

## De qué va esto

Cada vez que se implementa un botón, un modal o un mensaje de error en Civitatis, alguien decide qué texto lleva. Sin criterio documentado. Sin patrón. Sin revisión.

El resultado es lo que ya conocemos: inconsistencias entre plataformas, retrabajo en revisiones y fricción en los flujos de compra.

Este hackaton propone construir juntos un **Content System**: una capa de texto integrada en nuestra librería de componentes, al mismo nivel que el color, el tamaño o el comportamiento en hover.

No es un documento más. Es infraestructura de producto.

---

## Por qué ahora

Tenemos los componentes. Los fronts trabajan con una librería sin documentación formal de texto. Tenemos las reglas: la UX Writing Guide 2026 define formas verbales, tono, ortotipografía y terminología oficial.

Lo que no tenemos es el sistema que conecta ambas cosas. Este hackaton lo construye.

---

## Quién participa

| Perfil | Rol en el hackaton |
|---|---|
| UX Writers | Autoridad de criterio y tono. Moderan los talleres. |
| Diseñadores UX/UI | Mapean los componentes existentes. Sincronizan con Figma. |
| Front-end developers | Evalúan viabilidad técnica. Integran el piloto en la herramienta real. |
| Product Managers / Owners | Validan contra procesos actuales. Priorizan el piloto. |
| QA | Identifican variantes no cubiertas. Diseñan cómo se testea el sistema. |
| Engineers (opcional) | Evalúan implicaciones técnicas de los componentes con texto variable. |

---

## Qué vamos a hacer

### Día 1 · Diagnóstico y sistema

**09:00 – 09:30 · Apertura**  
El problema real. Pantallas actuales de Civitatis con inconsistencias visibles.

**09:30 – 10:30 · Taller 1 — Inventario de componentes**  
Grupos mixtos. Cada uno mapea qué texto lleva cada componente hoy, quién lo decide y dónde genera fricción.

**10:45 – 12:00 · Taller 2 — Taxonomía A/B/C**  
Clasificamos todos los componentes en tres categorías:
- **A — Texto fijo:** siempre el mismo texto, sin excepciones.
- **B — Texto con variables:** estructura fija, contenido dinámico.
- **C — Texto con patrón:** no hay texto único, pero sí hay una estructura documentable.

**12:00 – 13:00 · Taller 3 — Arquitectura del Content System**  
Grupos por categoría. Cada uno documenta su bloque en borrador.

**14:30 – 16:00 · Puesta en común y selección del piloto**  
Elegimos 5–8 componentes prioritarios. Decidimos dónde vive el sistema. El equipo lo nombra.

---

### Día 2 · Construcción y piloto

**09:15 – 11:00 · Construcción del bloque piloto**  
Documentación completa de cada componente seleccionado: texto, forma verbal, variantes, restricciones, ejemplos.

**11:15 – 12:30 · Revisión cruzada**  
Cada grupo evalúa la documentación de otro. Pregunta clave: ¿puedo implementar esto sin preguntar nada más?

**13:30 – 14:30 · Implementación simbólica**  
Fronts y diseñadores integran al menos un componente en la herramienta real del equipo.

**14:30 – 16:00 · Presentación y decisiones de continuidad**  
Dónde vive el sistema. Quién lo mantiene. Cómo crece: el texto entra en el *definition of done*.

---

## Qué nos llevamos al final

1. **Inventario completo** de componentes con texto, clasificados en A, B y C.
2. **Content System piloto** con 5–8 componentes completamente documentados.
3. **Implementación simbólica** de al menos un componente en la herramienta real.
4. **Hoja de ruta de 6 semanas** con componentes pendientes y responsables.
5. **Decisiones de gobernanza:** dónde vive, quién lo mantiene, cómo crece.

---

## Lo que necesitamos de cada área antes del hackaton

- **Diseño:** acceso a la librería de componentes actualizada en Figma.
- **Front-end:** listado de los componentes en uso con texto activo.
- **PM/PO:** identificación de los flujos con mayor fricción actual (para priorizar el piloto).
- **QA:** listado de incidencias relacionadas con texto inconsistente (si existe).

---

## Preguntas, dudas o sugerencias

Contacta con Ana P. Echegoyen antes del hackaton, preferiblemente por chat.  
También puedes abrir una tarea en JIRA: **Proyecto UX / Tipo: Writing.**
