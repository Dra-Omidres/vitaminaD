# vitaminaD
App de vitamina D — Dra. Omidres Pérez de Carvelli

## Módulo: Consulta Humana

`index.html` es una web app autocontenida (sin dependencias externas) con un
**cuestionario orientativo sobre vitamina D**. Según las respuestas, identifica
si la persona pertenece a un grupo en el que la evidencia actual respalda una
acción concreta, y deriva a **agendar una consulta humana**.

> ⚠️ Es orientación **educativa, no diagnóstica ni prescriptiva**.

### Modelo clínico: tres rutas, sin puntaje único

El instrumento **no** produce un puntaje 0–24. Un número de ese tipo sugiere una
precisión que ninguna escala validada respalda y, en la versión anterior,
invertía la ponderación: una malabsorción aislada quedaba en "moderado" (3/24)
mientras que un perfil sin patología pero con fototipo oscuro, obesidad y
protector solar salía "alto" (14/24).

En su lugar se clasifica por rutas, siguiendo la guía vigente de la Endocrine
Society (Demay 2024), que **sugiere no hacer cribado de rutina de 25-OH-D en
población general — incluidas obesidad y piel oscura — pero excluye
expresamente de esa recomendación a quienes ya tienen una indicación
establecida**:

| Ruta | Dispara con | Mensaje |
|---|---|---|
| **A · Indicación establecida** | malabsorción o cirugía bariátrica · enfermedad renal o hepática crónica · corticoides o anticonvulsivantes crónicos | Evaluar niveles sí está justificado |
| **B · Suplementación empírica sugerida** | embarazo o lactancia · 75 años o más | Hay recomendación preventiva; **no hace falta medir de rutina** |
| **C · Sin indicación de estudio** | el resto | Se trabajan hábitos; se explica por qué no procede el examen |

A tiene prioridad sobre B, y B sobre C. El resultado nombra siempre **el factor
que lo disparó**, en vez de un número.

Los **moduladores** (sol, cobertura, fototipo, IMC, dieta, suplementación) ya no
pueden por sí solos derivar a nadie a un examen: describen hábitos. Los
**síntomas** (fatiga, dolor óseo, ánimo, infecciones) **no puntúan** por ser
inespecíficos; se recogen para comentarlos en consulta.

### Privacidad

- Las respuestas se procesan **solo en el navegador**. No hay backend, no hay
  `fetch`, no se almacena nada.
- El enlace de agendamiento se abre **sin parámetros**. La versión anterior
  enviaba `?riesgo=alto&score=18`, exponiendo un dato de salud a los logs del
  destino, a la cabecera `Referer` y a la analítica de terceros (Meta Pixel,
  Google Analytics) de la página de llegada.
- El paciente puede **copiar voluntariamente** su resumen para llevarlo a
  consulta. Compartir es una decisión suya, no un envío automático.
- El texto de consentimiento describe exactamente esto. Antes prometía un
  contacto por parte del equipo que el código no podía cumplir.

### Accesibilidad

Auditado con axe-core (WCAG 2.1 A/AA): **0 violaciones** en formulario y
resultado. Cobertura automática parcial por naturaleza — conviene una prueba
manual con lector de pantalla.

- Contraste corregido. Los tres badges de resultado fallaban AA; el ámbar
  estaba en 2.05:1. Todos superan ahora 4.5:1.
- `#EA5300` se conserva como acento decorativo. Para fondos con texto blanco se
  usa `--naranja-txt: #C43F00` (5.17:1); el naranja original daba 3.66:1, que no
  alcanza para texto de 16px. **Es una decisión de marca revisable.**
- Cada pregunta es `<fieldset>` + `<legend>`; barra con `role="progressbar"`;
  errores con `role="alert"`; el foco se mueve al resultado al aparecer.
- El botón de envío ya no se deshabilita: valida al pulsar y dice **qué
  pregunta falta**, en vez de quedarse inerte sin explicación.

### Configuración — PENDIENTE

En `index.html`, sustituir `LINK_AGENDAMIENTO` por el enlace real de
agendamiento (Salud Net 360 / Google Calendar / WhatsApp) y poner
`LINK_ES_PLACEHOLDER = false`. **Mientras sea el placeholder, el botón principal
no lleva a ninguna parte útil.**

### Referencias

Verificadas contra PubMed (PMID y DOI comprobados uno a uno):

1. Demay MB, Pittas AG, Bikle DD, et al. Vitamin D for the Prevention of
   Disease: An Endocrine Society Clinical Practice Guideline. *J Clin Endocrinol
   Metab.* 2024;109(8):1907-1947. doi:10.1210/clinem/dgae290 — **guía vigente**
2. Shah VP, Nayfeh T, Alsawaf Y, et al. A Systematic Review Supporting the
   Endocrine Society Clinical Practice Guidelines on Vitamin D. *J Clin
   Endocrinol Metab.* 2024;109(8):1961-1974. doi:10.1210/clinem/dgae312
3. Amrein K, Scherkl M, Hoffmann M, et al. Vitamin D deficiency 2.0: an update
   on the current status worldwide. *Eur J Clin Nutr.* 2020;74(11):1498-1513.
   doi:10.1038/s41430-020-0558-y
4. Holick MF. Vitamin D deficiency. *N Engl J Med.* 2007;357(3):266-281.
   doi:10.1056/NEJMra070553
5. Holick MF, Binkley NC, Bischoff-Ferrari HA, et al. Endocrine Society clinical
   practice guideline. *J Clin Endocrinol Metab.* 2011;96(7):1911-1930.
   doi:10.1210/jc.2011-0385 — *histórica, reemplazada por la 1*

#HagamosViralLaSalud
