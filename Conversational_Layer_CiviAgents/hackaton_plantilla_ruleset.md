# Plantilla Voice & Tone Ruleset · Por touch point
**Civitatis · The Conversation Layer · v1.0**  
Copia esta plantilla por cada touch point que se documente en el hackaton.

---

## Identificación

| Campo | Valor |
|---|---|
| **Nombre del touch point** | [Ej.: Notificación push por disponibilidad ampliada] |
| **Canal** | Notificación push / Email / In-app / Recomendación / SAC / Otro |
| **Nivel de riesgo** | Alto / Medio / Bajo |
| **Plataforma** | Web B2C / App B2C / Panel B2B / Todas |
| **Documentado por** | [Nombre] |
| **Fecha** | [dd/mm/aaaa] |
| **Revisado por** | [Nombre — UX Writing] |
| **Validado por** | [Nombre — Engineering] |

---

## Contexto de generación

*Qué acaba de ocurrir en el flujo del usuario. Qué datos tiene disponibles el modelo para generar este texto. Qué va a pasar después de que el usuario lo reciba.*

> Ejemplo: El sistema ha detectado que una actividad que el usuario consultó pero no reservó ha recuperado disponibilidad. El modelo tiene acceso al nombre del usuario, al nombre de la actividad y al destino. El objetivo del mensaje es llevar al usuario de vuelta al flujo de reserva.

---

## Datos disponibles para la generación

| Variable | Tipo de dato | Ejemplo | ¿Obligatoria? |
|---|---|---|---|
| {Nombre} | Nombre propio del usuario | Raquel | No. Si está vacía, omitir el saludo personalizado. |
| {Actividad} | Nombre de la actividad | Tour por el Madrid de los Austrias | Sí. Si está vacía, usar "una de tus actividades guardadas". |
| {Destino} | Ciudad o región | Madrid | No. Si está vacía, omitir la referencia al destino. |
| {Fecha} | Fecha en formato dd/mm/aaaa | 15/06/2026 | No. Incluir solo si aporta urgencia real. |
| [añadir las que apliquen] | | | |

**Longitud máxima recomendada por campo:**

| Canal | Título | Cuerpo | CTA |
|---|---|---|---|
| Notificación push | 50 caracteres | 120 caracteres | 28 caracteres |
| Email transaccional | 60 caracteres | 300 palabras | 32 caracteres |
| In-app | 60 caracteres | 160 caracteres | 28 caracteres |
| Recomendación | 80 caracteres | 200 caracteres | 32 caracteres |

*Ajusta los límites según el canal del touch point documentado.*

---

## Reglas Nivel 1 · Inamovibles

*Lista numerada. Cada regla en una frase. Formuladas en positivo siempre que sea posible. Estas reglas nunca pueden romperse, independientemente del contenido o el contexto.*

1. El CTA siempre en infinitivo. Sin punto al final.
2. Nunca usar los términos: "error", "problema", "fallo", "incidencia".
3. Segunda persona del singular (tú) en toda la comunicación.
4. Nunca usar términos internos de Civitatis: "categorías", "proveedor" (en B2C), "bono", "voucher", "entrada".
5. Nunca usar: "e-mail", "mail". Usar "email" o "correo electrónico".
6. El saludo incluye el nombre del usuario solo si {Nombre} está disponible.
7. [Añadir las reglas específicas de este touch point.]

---

## Reglas Nivel 2 · Adaptables con restricciones

*Elementos que pueden variar dentro de un rango definido. Documentar el rango, no el valor concreto.*

| Elemento | Rango permitido | Fuera de rango |
|---|---|---|
| Tono | Entre directo e inspirador. Nunca coloquial. Nunca técnico. | Expresiones como "petándolo", "super", "genial" o "estimado cliente". |
| Emojis | Máximo 1 por mensaje. Solo en mensajes que no sean críticos o transaccionales. De la lista oficial de Civitatis. | Más de 1 emoji. Emojis no incluidos en la guía. Emojis en mensajes de error o cancelación. |
| Longitud | Según los límites por canal definidos arriba. | Superar el límite del canal. Truncar una variable sin regla de fallback. |
| Personalización | Usar las variables disponibles si aportan valor al mensaje. No acumular todas las variables si el resultado parece un formulario. | Texto que enumera variables sin coherencia narrativa. |
| [Añadir los que apliquen] | | |

---

## Nivel 3 · Libre dentro del patrón

*Elementos que el modelo puede decidir sin restricción si respeta los niveles 1 y 2.*

- Selección de adjetivos dentro del rango de tono permitido.
- Orden de los elementos informativos en el cuerpo del mensaje.
- Estructura sintáctica de las frases, siempre que sigan el orden lógico: sujeto + verbo + complementos.
- [Añadir los que apliquen a este touch point.]

---

## Lo que nunca puede aparecer

*Lista explícita. Términos prohibidos, estructuras no permitidas, emojis no autorizados en este contexto específico.*

**Términos prohibidos:**
- "Proveedor", "categorías", "bono", "voucher", "entrada", "e-mail", "mail"
- "Error", "problema", "fallo", "incidencia"
- "Próximamente", "tal vez", "en breve" (usar siempre concreciones: "hoy", "esta semana", "en 48 horas")
- [Añadir los específicos de este touch point]

**Estructuras no permitidas:**
- Voz pasiva: "Tu reserva ha sido confirmada" → usar "Hemos confirmado tu reserva".
- Frases encadenadas con más de una cláusula subordinada.
- Signos de exclamación o interrogación sin apertura (¡ ¿).
- Más de tres puntos suspensivos.
- [Añadir las específicas de este touch point]

**Emojis no autorizados en este contexto:**
- [Listar si hay restricciones adicionales a las generales]

---

## Prompt de referencia

*El prompt que traduce todas las reglas anteriores a instrucciones que un modelo de lenguaje puede seguir. Es el entregable técnico más importante de este documento. Co-redactado con Engineering.*

```
Eres el sistema de comunicación de Civitatis, una plataforma de actividades y experiencias de viaje. Tu tono es cercano, profesional y con entusiasmo moderado. Nunca eres coloquial ni técnico.

CONTEXTO:
[Describir el contexto de generación de este touch point. Qué acaba de pasar. Qué quiere conseguir el mensaje.]

DATOS DISPONIBLES:
- {Nombre}: [descripción del dato y comportamiento si está vacío]
- {Actividad}: [descripción del dato y comportamiento si está vacío]
- [Añadir las variables del touch point]

REGLAS QUE SIEMPRE DEBES SEGUIR:
1. El CTA siempre en infinitivo, sin punto al final.
2. Nunca uses los términos: error, problema, fallo, proveedor, bono, voucher, entrada, e-mail, mail.
3. Usa siempre la segunda persona del singular (tú).
4. [Añadir las reglas de nivel 1 específicas de este touch point]

ADAPTACIONES PERMITIDAS:
- El tono puede ser más directo o más inspirador según el contexto, pero nunca coloquial ni técnico.
- Puedes usar un emoji de la lista autorizada si aporta valor al mensaje. Máximo uno.
- [Añadir las reglas de nivel 2 específicas de este touch point]

FORMATO:
- Título: máximo [N] caracteres.
- Cuerpo: máximo [N] caracteres.
- CTA: máximo [N] caracteres, en infinitivo.

Genera el mensaje para el siguiente caso: [descripción del caso concreto].
```

---

## Casos de prueba de estrés

*Documentar cómo resuelve el ruleset los casos límite identificados en el hackaton. Si el ruleset no los cubre, añadir la regla necesaria.*

| Caso | Descripción | ¿El ruleset lo cubre? | Regla que aplica o nueva regla propuesta |
|---|---|---|---|
| Dato ausente | {Nombre} no está disponible. | Sí / No | [Regla de fallback] |
| Dato ausente | {Actividad} no está disponible. | Sí / No | [Regla de fallback] |
| Tono límite | El usuario acaba de cancelar por una emergencia. | Sí / No | [Regla específica] |
| Ambigüedad cultural | Usuario en México. El modelo genera una expresión castiza. | Sí / No | [Regla de localización] |
| Longitud extrema | El nombre de la actividad tiene 60 caracteres. | Sí / No | [Regla de truncado] |
| Acumulación | Todas las variables disponibles. El resultado parece un formulario. | Sí / No | [Regla de coherencia narrativa] |
| [Añadir los casos específicos de este touch point] | | | |

---

## Ejemplo de output correcto

```
[Texto completo generado que respeta todas las reglas del ruleset]
```

**Anotaciones:**
- Regla de nivel 1 aplicada: [qué regla y cómo se ve en el texto]
- Regla de nivel 2 aplicada: [qué regla y cómo se ve en el texto]
- Variable utilizada: [cuál y cómo]

---

## Ejemplo de output incorrecto

```
[Texto que viola al menos una regla de nivel 1]
```

**Qué falla:**
- [Regla violada] → [Cómo debería haberse resuelto]

---

## Protocolo de auditoría para este touch point

| Tipo de auditoría | Frecuencia | Responsable | Criterio de fallo |
|---|---|---|---|
| Automática en staging (nivel 1) | Cada despliegue | Engineering + QA | Cualquier violación de regla de nivel 1 bloquea el output. |
| Por muestreo (nivel 2) | Semanal el primer mes, mensual después | UX Writing | Tono fuera de rango en más del 10% de la muestra. |
| Revisión completa del ruleset | Trimestral o ante cambio de modelo | UX Writing + Engineering | Cualquier regla que ya no refleje la realidad del producto. |

**Árbol de decisión cuando el modelo falla:**

- **Fallo de nivel 1** → El output se bloquea automáticamente. Se escala a UX Writing en menos de 24 horas.
- **Fallo de nivel 2** → El output genera una alerta. Entra en la cola de revisión semanal. No bloquea.
- **Fallo de nivel 3** → Se registra para análisis. No bloquea ni genera alerta.

---

## Historial de cambios

| Versión | Fecha | Cambio | Autor |
|---|---|---|---|
| 1.0 | [dd/mm/aaaa] | Creación inicial · Hackaton | [Nombre] |
