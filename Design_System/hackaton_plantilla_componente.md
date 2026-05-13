# Plantilla de documentación de componente
**Civitatis Content System · v1.0**  
Copia esta plantilla por cada componente que se documente en el hackaton.

---

## Identificación

| Campo | Valor |
|---|---|
| **Nombre del componente** | [Ej.: Modal de confirmación de cancelación] |
| **ID en librería** | [Referencia en Figma o Storybook] |
| **Categoría** | A — Texto fijo / B — Texto con variables / C — Texto con patrón |
| **Plataforma** | Web B2C / App B2C / Panel B2B / Todas |
| **Documentado por** | [Nombre] |
| **Fecha** | [dd/mm/aaaa] |
| **Revisado por** | [Nombre] |

---

## Qué es y cuándo aparece

*Una o dos frases. Contexto del flujo: qué acaba de pasar y qué va a pasar después.*

> Ejemplo: Modal que aparece cuando el usuario intenta cancelar una reserva activa. Bloquea el flujo hasta que el usuario confirma o descarta la acción.

---

## Texto aprobado

### Título del componente
```
[Texto exacto]
```

### Cuerpo / descripción (si aplica)
```
[Texto exacto o plantilla con variables entre llaves: {Nombre}, {Actividad}, {Destino}, {Fecha}]
```

### CTA principal
```
[Texto exacto]
```

### CTA secundario (si aplica)
```
[Texto exacto]
```

---

## Forma verbal y justificación

| Elemento | Forma verbal | Justificación |
|---|---|---|
| CTA principal | Infinitivo | Obligatorio en todos los CTAs según UX Writing Guide. |
| CTA secundario | Infinitivo | Ídem. |
| Título | Imperativo 2.ª persona singular | Encabezado de página / modal. |
| Cuerpo | Presente indicativo | Información estable. Segunda persona del singular. |
| Estado de carga (si aplica) | Gerundio + … | Procesos de espera. Tres puntos, sin excepción. |

*Ajusta las filas según los elementos que tenga el componente.*

---

## Variables (solo categoría B)

*Completa esta sección solo si el componente tiene texto dinámico.*

| Variable | Tipo de dato | Ejemplo | ¿Qué pasa si está vacía? |
|---|---|---|---|
| {Nombre} | Nombre propio del usuario | Raquel | Se omite el saludo personalizado. |
| {Actividad} | Nombre genérico de la actividad | Tour por el centro histórico | Se usa "tu actividad". |
| {Destino} | Nombre de ciudad o región | Roma | Se omite la referencia al destino. |
| {Fecha} | Fecha en formato dd/mm/aaaa | 15/06/2026 | Se usa "la fecha de tu reserva". |

**Longitud máxima recomendada por campo de texto:**

| Campo | Máx. caracteres |
|---|---|
| Título | 60 |
| Cuerpo | 160 |
| CTA | 32 |

---

## Patrón (solo categoría C)

*Completa esta sección solo si el componente sigue un patrón de estructura, no un texto único.*

### Estructura del patrón

1. **Qué ha pasado** — Frase corta, forma impersonal si el sistema es el responsable.
2. **Por qué** *(solo si aporta contexto útil)* — Una frase. Omitir si no ayuda al usuario.
3. **Qué puede hacer** — La acción concreta que el usuario tiene disponible.
4. **CTA o siguiente paso** — Siempre presente. Infinitivo.

### Restricciones del patrón

- No usar: "error", "problema", "mal", "fallo".
- No culpar al usuario: evitar construcciones como "has introducido" o "tu solicitud no es válida".
- Emojis: no en mensajes de error ni advertencias serias.
- Longitud máxima del cuerpo: 160 caracteres.

---

## Estados del componente

*Documenta el texto para cada estado que el componente pueda tener.*

| Estado | Texto |
|---|---|
| Por defecto | [Texto] |
| Cargando | [Gerundio + …] |
| Éxito | [Texto motivador y específico] |
| Error | [Texto empático + acción] |
| Vacío | [Texto orientador] |
| Deshabilitado | [Texto si aplica, o "—" si el componente no tiene texto en este estado] |

---

## Terminología oficial

Términos que aparecen en este componente y su forma correcta según la UX Writing Guide:

| Usar | No usar |
|---|---|
| email / correo electrónico | e-mail, mail, dirección de correo |
| reserva | bono, entrada, voucher |
| guía / conductor / operador | proveedor (en B2C) |
| móvil (ES) / celular (LATAM) | teléfono, smartphone |
| [añadir los que apliquen] | [añadir los que apliquen] |

---

## Ejemplo correcto vs. incorrecto

### Correcto
```
[Texto completo del componente en su estado por defecto]
```
**Por qué funciona:** [Una frase de explicación.]

---

### Incorrecto
```
[Texto con el error más frecuente o el que se detectó en el inventario]
```
**Por qué falla:** [Una frase de explicación. Sin juicio. Solo criterio.]

---

## Notas y excepciones

*Cualquier caso específico que no quede cubierto por las reglas anteriores. Si no hay excepciones, escribir "Sin excepciones documentadas."*

---

## Historial de cambios

| Versión | Fecha | Cambio | Autor |
|---|---|---|---|
| 1.0 | [dd/mm/aaaa] | Creación inicial · Hackaton | [Nombre] |
