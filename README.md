# vitaminaD
App de vitamina D — Dra. Omidres Pérez de Carvelli

## Módulo: Consulta Humana

`index.html` es una web app autocontenida (sin dependencias externas) con un
**cuestionario orientativo de riesgo de déficit de vitamina D**. Según el
puntaje, deriva al paciente a **agendar una consulta humana** con la Dra.
Omidres.

- 12 ítems basados en factores de riesgo establecidos (exposición solar,
  fototipo, edad, IMC, suplementación, dieta, malabsorción, enfermedad
  renal/hepática, fármacos, síntomas, embarazo/lactancia/menopausia).
- Puntaje 0–24 → 3 niveles: bajo, moderado, alto (con red-flag por
  malabsorción/cirugía bariátrica).
- Mensajes no alarmistas + CTA de agendamiento + cláusula de consentimiento.
- Colores de marca (#EA5300 / #181F4D) y referencias científicas (Vancouver).

> ⚠️ Es un tamizaje **orientativo, no diagnóstico**. El déficit solo se
> confirma con 25-OH-vitamina D en sangre — por eso el cierre es la consulta
> humana.

### Configuración

Editar en `index.html` la constante `LINK_AGENDAMIENTO` con el enlace real de
agendamiento (Salud Net 360 / Google Calendar / WhatsApp). El nivel de riesgo
y el puntaje se anexan al link como parámetros (`?riesgo=&score=`).

#HagamosViralLaSalud
