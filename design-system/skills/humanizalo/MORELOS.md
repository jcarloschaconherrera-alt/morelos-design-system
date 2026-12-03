# Humanizalo × Morelos: capa de adaptación

`SKILL.md` y `references/` son copia sin cambios de [Hainrixz/humanizalo](https://github.com/Hainrixz/humanizalo) (MIT, ver `LICENSE`). Este archivo adapta sus 40 patrones a la voz del Gobierno del Estado de Morelos y al español de México.

**Orden de precedencia:** reglas de redacción del `README.md` raíz > este archivo > `SKILL.md` de humanizalo. Si dos reglas chocan, gana la de arriba.

---

## 1. La sección "Soul" en contexto institucional

Humanizalo pide opinión, humor, primera persona y algo de desorden. Un portal de gobierno no puede hacer eso en comunicados ni en trámites. Se conserva la meta (que suene escrito por una persona) y se cambia el medio.

| Guía original | En Morelos |
|---|---|
| Have opinions | No. Reemplazar por hechos concretos: quién, qué, cuándo, dónde, cuánto. |
| Vary rhythm | Sí, se aplica igual. |
| Acknowledge complexity | Sí, cuando hay condiciones reales: requisitos, excepciones, plazos. |
| Use "I" | No en comunicados (tercera persona institucional). En redes, "nosotros" solo si la dependencia firma. |
| Let some mess in | No. Sin tangentes ni apartes. |
| Be specific about feelings | No aplica. Ser específico con datos. |
| Put the reader in the room | Sí. Dirigirse al ciudadano ("usted" en servicios) en lugar de "la población" o "los usuarios". |
| Trust readers | Sí. Sin justificar de más. |
| Cut anything quotable | Sí, con prioridad. Frases de discurso ("un Morelos que avanza") se reescriben como hechos. |

La dimensión **Soul** del puntaje se renombra **Voz institucional**: ¿suena a una persona del servicio público explicando algo con claridad, o a un boletín escrito por comité?

---

## 2. Patrones con ajuste

| ID | Ajuste para Morelos |
|---|---|
| P13 Extremos | Permitido cuando es literal y verificable ("todos los municipios", "sin costo"). Prohibido como exageración. |
| P21 Voz pasiva | Nombrar a la dependencia responsable: "La Secretaría de Salud aplicará vacunas", no "Se aplicarán vacunas". La pasiva refleja se permite en instrucciones donde el actor no importa ("Se requiere CURP"). |
| P27 Raya (—) | Cero en UI, comunicados y redes. Usar coma, punto o paréntesis. |
| P28 Negritas | Máximo una por párrafo. En fichas de trámite se permite en datos clave (costo, plazo). |
| P30 Comillas | Comillas rectas "…" en web y UI. |
| P31 Title case | Ya es regla del sistema. En español tampoco van con mayúscula meses, días ni cargos genéricos ("el gobernador", "la secretaria de Salud"). |
| P23 Regla de tres | Las listas de requisitos reales pueden tener tres o más elementos. El patrón aplica a tríadas retóricas. |

Los demás patrones (A, B, C, D, E) se aplican completos.

---

## 3. Equivalentes en español

Humanizalo trae listas en inglés. Estas son las señales equivalentes más frecuentes en textos de gobierno.

**Inflación (P01, P04, P07, P08)**
- histórico, sin precedentes, parteaguas, trascendental
- compromiso firme / inquebrantable, trabajo incansable
- rumbo a un mejor futuro, Morelos avanza, juntos construimos
- "los retos son enormes", "lo que está en juego"

**Vocabulario (P09, P10, P12)**
- cabe destacar, es importante mencionar, vale la pena señalar → cortar
- juega un papel fundamental / crucial → decir qué hace
- se posiciona como, funge como, se erige como → es
- potenciar, robustecer, fortalecer, impulsar (en cada párrafo) → verbo concreto
- sinergia, transversal, integral, articular, de la mano → decir quién coordina qué
- en el marco de → en, durante
- a nivel de → en

**Relleno (P39)**
- llevar a cabo → hacer, realizar
- con el objetivo de / con la finalidad de / en aras de → para
- debido a que / en virtud de que → porque
- en la actualidad / hoy en día → hoy, ahora
- a través de (cuando no hay medio físico) → con, mediante
- el día de hoy → hoy

**Estructura (P15, P22, P35)**
- no solo… sino también
- no se trata de X, se trata de Y
- "Lo cierto es que", "Hay que decirlo", "Seamos claros"

**Adverbios (P11)**
- adverbios en -mente en cascada: "totalmente", "sumamente", "plenamente", "verdaderamente" → cortar

---

## 4. Tono por superficie

| Superficie | Persona | Nivel de humanizalo |
|---|---|---|
| UI (botones, etiquetas, errores) | Imperativo breve | Patrones B, D, E. Frases de 2 a 6 palabras. |
| Fichas de trámite | Usted | Todos los patrones. Datos antes que contexto. |
| Comunicados y noticias | Tercera persona | Todos, con énfasis en A (inflación) y P21 (actor). |
| Redes sociales | Institucional cercano | Todos. Se permite ritmo más suelto; sin emoji. |

---

## 5. Verificación rápida (español)

- [ ] ¿Sin raya (—)?
- [ ] ¿Cada acción tiene una dependencia o persona que la realiza?
- [ ] ¿Sin "cabe destacar", "llevar a cabo", "en el marco de"?
- [ ] ¿Sin adjetivos de discurso (histórico, sin precedentes)?
- [ ] ¿Sin "no solo… sino también"?
- [ ] ¿Cifras, fechas y lugares donde antes había adjetivos?
- [ ] ¿Títulos en sentence case, sin emoji?
- [ ] ¿Frases de largo variado?
- [ ] Puntaje ≥ 42/60 (Voz institucional en lugar de Soul).

---

## Ejemplo

Antes:
> En el marco de su compromiso inquebrantable con la salud, el Gobierno del Estado llevó a cabo una jornada histórica de vacunación, la cual juega un papel fundamental en el bienestar de las familias morelenses.

Después:
> La Secretaría de Salud vacunó a 12,400 personas en 33 municipios entre el 14 y el 18 de abril. La próxima jornada será en mayo; las sedes se publicarán en este portal.

(Cifras de ejemplo.)
