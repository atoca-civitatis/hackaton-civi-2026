# Hackaton · The Conversation Layer
**Estado:** Propuesta abierta · En revisión  
**Fecha:** Finales de mayo 2026 · 2 días  
**Responsable:** Ana P. Echegoyen · UX Writing · UX Product Design

---

## De qué va esto

Cuando Civitatis implemente personalización o IA generativa en el producto, el sistema va a producir texto. Ese texto va a llegar al usuario con el nombre de Civitatis encima.

Si no hemos decidido antes cómo habla Civitatis cuando el mensaje no lo escribe un humano, el modelo decide por nosotros. Y lo hace sin conocer nuestra guía de estilo, sin saber qué términos están prohibidos, sin entender la diferencia entre un tono inspirador y uno transaccional.

Este hackaton existe para tomar esa decisión con criterio, antes de que haya presión de roadmap.

---

## Por qué ahora

Civitatis no tiene todavía ninguna funcionalidad de IA o personalización dinámica activa. Eso es una ventaja. Significa que podemos diseñar el sistema de voz con calma, sin urgencia y con todos los perfiles implicados en la misma sala.

En seis meses puede que eso no sea posible.

---

## Lo que vamos a construir

Un **Voice & Tone Ruleset**: el sistema de reglas que define cómo habla Civitatis cuando el texto es generado o personalizado dinámicamente. No es un documento de estilo. Es una especificación técnica de voz, estructurada en tres niveles:

| Nivel | Qué cubre |
|---|---|
| **Nivel 1 · Inamovible** | Reglas que nunca pueden romperse en ningún output generado. |
| **Nivel 2 · Adaptable con restricciones** | Elementos que pueden variar dentro de un rango definido. |
| **Nivel 3 · Libre dentro del patrón** | Lo que el modelo puede decidir sin restricción si respeta los niveles anteriores. |

---

## Quién participa

| Perfil | Rol en el hackaton |
|---|---|
| UX Writers | Autoridad de criterio y tono. Moderan los talleres. Validan las reglas de nivel 1. |
| Diseñadores UX/UI | Mapean los touch points existentes. Identifican dónde el texto ya es inconsistente. |
| Engineers | Evalúan la viabilidad técnica del ruleset. Co-redactan los prompts de referencia. |
| Product Managers / Owners | Priorizan los touch points piloto. Definen las métricas de auditoría. |
| Front-end developers | Identifican dónde el texto es dinámico ya en producción (aunque no sea IA). |
| QA | Diseñan la prueba de estrés del día 2. Proponen el protocolo de auditoría. |

---

## Qué vamos a hacer

### Día 1 · Definición del problema y de la voz inamovible

**09:00 – 09:30 · Apertura: la demostración**  
Empezamos con tres outputs generados por un modelo de lenguaje para el mismo caso de uso de Civitatis. Los tres son técnicamente correctos. Solo uno suena a Civitatis. El hackaton existe para poder explicar por qué.

**09:30 – 10:30 · Taller 1 — Mapa de touch points dinámicos**  
Grupos mixtos. Cada grupo mapea los touch points donde el texto podría ser generado o personalizado dinámicamente. Para cada uno: qué texto se generaría, qué riesgo tiene si el tono falla y qué regla de la UX Writing Guide ya lo cubre.

**10:45 – 12:00 · Taller 2 — Qué nunca puede variar**  
El taller más estratégico del hackaton. Construimos juntos los tres niveles del sistema. Esto es el núcleo del Voice & Tone Ruleset.

**12:00 – 13:00 · Taller 3 — Mapa de riesgos**  
Grupos por nivel de riesgo. Para cada touch point crítico: qué puede ir mal concretamente, cuál es el coste del fallo y qué regla del sistema lo previene. Si no hay regla, proponemos una.

**14:30 – 16:00 · Puesta en común y selección del piloto**  
Elegimos dos touch points para trabajar en profundidad el día 2: uno de alto riesgo, uno de impacto directo en conversión. Acordamos el formato del ruleset y cómo lo vamos a documentar.

---

### Día 2 · Construcción del ruleset y prueba de estrés

**09:15 – 11:00 · Construcción del Voice & Tone Ruleset v1**  
Dos grupos en paralelo, uno por touch point piloto. Cada grupo documenta: reglas por nivel, casos prohibidos, longitudes máximas, variables admitidas y, lo más importante, el prompt de referencia que traduce todas las reglas a instrucciones que un modelo puede seguir.

**11:15 – 12:30 · Prueba de estrés**  
Sometemos el ruleset a diez casos extremos preparados previamente: dato ausente, tono límite, ambigüedad cultural, longitud extrema, acumulación de variables. Si el sistema no los resuelve, no está listo para producción.

**13:30 – 14:30 · Protocolo de auditoría**  
Diseñamos juntos quién audita, cuándo, qué se mide y qué pasa cuando el modelo falla. Un ruleset sin protocolo de revisión no es un sistema, es un documento.

**14:30 – 16:00 · Presentación y decisiones de continuidad**  
Dónde vive el ruleset. Quién valida los prompts antes de activarlos en producción. Cuándo se activa el primer piloto real. Estas decisiones se toman antes de salir por la puerta.

---

## Qué nos llevamos al final

1. **Núcleo de voz inamovible de Civitatis** para outputs dinámicos, estructurado en tres niveles.
2. **Mapa de touch points dinámicos** con su nivel de riesgo y las reglas asociadas.
3. **Voice & Tone Ruleset v1** para dos touch points piloto, con prompts de referencia incluidos.
4. **Protocolo de auditoría** con métricas, árbol de decisión y proceso de evolución del ruleset.
5. **Decisiones de implementación** documentadas: dónde vive, quién valida, cuándo se activa.

---

## Lo que necesitamos de cada área antes del hackaton

- **UX Writing:** tres ejemplos de outputs generados por IA para casos de uso de Civitatis (preparados por Ana para la sesión de apertura).
- **Engineering:** listado de los puntos del producto donde el texto ya es dinámico, aunque no sea IA generativa.
- **PM/PO:** identificación de los touch points con mayor impacto en conversión para priorizar el piloto.
- **QA:** registro de incidencias relacionadas con comunicación inconsistente o inapropiada, si existe.
- **Diseño:** mapa de flujos de usuario donde la personalización está prevista o en discusión.

---

## Preguntas, dudas o sugerencias

Contacta con Ana P. Echegoyen antes del hackaton, preferiblemente por chat.  
También puedes abrir una tarea en JIRA: **Proyecto UX / Tipo: Writing.**
