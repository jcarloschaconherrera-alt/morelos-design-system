# Morelos Design System

Design system oficial del **Gobierno del Estado de Morelos**, México. Esta carpeta es la exportación del design system publicado en Claude (https://claude.ai/artifact/562LpCSYuoCVC8EPr6ZqUu) y la fuente de verdad para diseños, prototipos y activos de marca — con referencia directa a la documentación oficial en Supernova.

---

## Fuentes

| Recurso | URL |
|---|---|
| Supernova (tokens oficiales) | https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja |
| GitHub del design system | https://github.com/jcarloschaconherrera-alt/morelos-design-system |
| Config JSON (Cloud Design) | https://raw.githubusercontent.com/jcarloschaconherrera-alt/morelos-design-system/main/design-system-config.json |

---

## Contexto del Producto

El **Gobierno del Estado de Morelos** es una entidad de gobierno estatal en México. Sus plataformas digitales sirven a ciudadanos, servidores públicos y visitantes del estado. El design system cubre:

- **Portal ciudadano web**: Noticias, servicios, trámites y contenido institucional
- **Aplicaciones internas**: Herramientas para servidores públicos
- **Comunicaciones digitales**: Presentaciones, materiales gráficos y activos de marca

---

## CONTENT FUNDAMENTALS

### Idioma y tono
- **Idioma principal**: Español (México)
- **Tono**: Institucional pero cercano: claro, directo, accesible para todos los ciudadanos
- **Voz**: Tercera persona institucional para comunicados oficiales; segunda persona formal (usted) para servicios al ciudadano
- **Casing**: Mayúscula inicial en títulos y encabezados (no title case); botones en minúscula o mayúscula inicial
- **Emoji**: No se usan en interfaces. Tampoco caracteres Unicode decorativos como iconos.
- **Numeración**: Se sigue la convención española (punto para miles, coma para decimales cuando aplica)

### Ejemplos de copy
- ✅ "Consulta tus trámites disponibles"
- ✅ "El gobernador encabezó la reunión de trabajo"
- ✅ "Conoce los programas sociales del estado"
- ❌ "¡Descubre increíbles servicios! 🎉"
- ❌ "Check out our amazing programs"

### Reglas de redacción (humanizalo)
Todo texto del sistema (UI, trámites, comunicados, redes) pasa por el skill **humanizalo** antes de publicarse:

- `skills/humanizalo/SKILL.md`: 40 patrones de texto generado por IA, rúbrica de 6 dimensiones y ciclo de auditoría (umbral 42/60). Copia sin cambios de [Hainrixz/humanizalo](https://github.com/Hainrixz/humanizalo), licencia MIT.
- `skills/humanizalo/references/`: listas completas por categoría (vocabulario, estructuras, formato, comunicación, ejemplos).
- `skills/humanizalo/MORELOS.md`: adaptación al gobierno y al español de México. Sustituye la sección "Soul" por voz institucional, ajusta P13, P21, P23 y P27–P31, y agrega equivalentes en español ("cabe destacar", "llevar a cabo", "en el marco de", "no solo… sino también").

Precedencia: este README > `MORELOS.md` > `SKILL.md` de humanizalo.

Reglas que se vuelven obligatorias por esta integración:
- Sin raya (—) en UI, comunicados ni redes.
- Cada acción nombra a la dependencia que la realiza.
- Cifras, fechas y lugares en lugar de adjetivos de discurso.

---

## VISUAL FOUNDATIONS

### Paleta de colores
El sistema utiliza una paleta **terrosa y natural**, inspirada en el paisaje de Morelos — volcanes, bosques, milpas y flora local.

| Familia | Descripción | Uso principal |
|---|---|---|
| **Mora** | Berry/magenta (#773357) | Acento primario, botones, CTAs |
| **Verde Tierra** | Olivo apagado (#71785b) | Acento secundario, iconos, bordes |
| **Arena** | Beige cálido (#8f724d) | Énfasis de contenido, texto decorativo |
| **Bosque** | Verde oscuro (#2e3b2b) | Texto principal, headers |
| **Piedra** | Gris cálido (#f5f4f2 → #e4e3d6) | Fondos de superficie |
| **Tierra** | Marrones (#7c4a36) | Acentos texturales |
| **Global** | Neutros (#ffffff → #000000) | Texto, fondos base |

**Temas disponibles**: Claro, Oscuro, Alto contraste, Monocromático.

### Tipografía
Cinco categorías de tipo: Display, Heading, Title, Body, Label.
> ⚠️ **Nota**: Los nombres exactos de las familias tipográficas no están disponibles en texto en la documentación de Supernova (están en imágenes). Se usa **Nunito** (headings) y **Source Sans 3** (body) como sustitutos en Google Fonts hasta que se confirmen los originales.

### Espaciado
Base: 4px. Escala semántica:
- `gap-2xs`: 4px
- `gap-xs`: 8px
- `gap-s`: 12px
- `gap-m`: 16px
- `gap-l`: 24px
- `gap-xl`: 48px

### Bordes / Radio
| Token | Valor |
|---|---|
| border-radius-min | 4px |
| border-radius-sm | 8px |
| border-radius-md | 16px |
| border-radius-lg | 24px |
| border-radius-xl | 36px |
| border-radius-round | 999px |

Los bordes aportan **suavidad y modernidad** — radios generosos (16–24px) en cards y componentes principales; 8px en inputs y badges.

### Sombras y elevación
Sistema de elevación para representar profundidad: sombras suaves, sin efectos dramáticos. Los niveles indican jerarquía (modales > cards > base). Valores exactos pendientes de confirmar en Supernova.

### Fondos e imágenes
- Fondos preferentemente planos en tonos Piedra/Arena
- Imágenes de personas, naturaleza y paisaje de Morelos — colores cálidos, luminosos
- No se usan gradientes agresivos ni fondos con textura repetida
- El material "Glass" (vidrio con blur) se usa sobre imágenes para paneles en primer plano

### Animaciones y transiciones
- Transiciones suaves y funcionales; sin animaciones decorativas exageradas
- Énfasis en la claridad de estados (hover, pressed, focus, disabled)
- Estados hover: superposición semitransparente (`rgba(113,120,91,0.1)`)
- Estados pressed: superposición más densa (`rgba(113,120,91,0.25)`)
- Estados de acento hover: `rgba(60,1,38,0.25)`

### Cards
- Fondo `bg-base` (#ffffff) o `surface-low` (#f5f4f2)
- Radio `border-radius-md` (16px)
- Sin borde; elevación suave
- Hover con superposición transparente sobre el fondo

---

## ICONOGRAFÍA

No existe un sistema de iconos en el repositorio GitHub ni en la documentación disponible. **No se han copiado iconos** — se recomienda usar [Material Symbols](https://fonts.google.com/icons) o [Heroicons](https://heroicons.com/) en estilo `outlined` de peso regular, que coincide con la estética del sistema.

> ⚠️ Sin fuente de iconos confirmada. Se recomienda preguntar al equipo de Morelos qué biblioteca usan.

---

## Archivos disponibles

| Archivo / Carpeta | Descripción |
|---|---|
| `README.md` | Este archivo — contexto y guías |
| `skills/humanizalo/` | Skill de redacción (humanizalo + adaptación Morelos) |
| `tokens.json` | Tokens core + semánticos + tipo, espaciado, radios y sombras |
| `colors_and_type.css` | Google Fonts y mayúsculas de las etiquetas |
| `assets/logo-morelos.svg` | Logo oficial del Gobierno de Morelos |
| `components/` | Tarjetas HTML de los componentes |
| `preview/` | Tarjetas HTML del Design System (colores, tipo, espaciado) |
| `ui_kits/portal/` | Kit de UI para el portal web ciudadano |

---

**Última actualización:** 2026-04-22  
**Versión del design system:** 1.0.0
