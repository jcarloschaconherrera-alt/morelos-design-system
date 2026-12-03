# 🎨 Gobierno del Estado de Morelos - Design System

**Punto de entrada único para Cloud Design y herramientas de diseño**

---

## 📍 Documentación Oficial del Design System

### 🔗 **[Design Tokens en Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)** ← **VER AQUÍ**

Esta es la **fuente única de verdad** para todos los tokens, componentes y especificaciones del design system.

---

## 🧩 Design system completo (tokens CSS, previews y UI kit)

La carpeta [`design-system/`](design-system/) contiene la versión completa del design system:

- [`tokens.json`](design-system/tokens.json) y [`tokens.css`](design-system/tokens.css): tokens de color (tema claro y oscuro), tipografía, espaciado, radios y sombras
- [`components/`](design-system/components/): componentes (Button, Badge, Tag, NewsCard, FormField, Navigation, Logo) con preview y guía de uso; estilos en `components/bundle.css`
- [`colors_and_type.css`](design-system/colors_and_type.css): carga de Google Fonts y mayúsculas de etiquetas
- [`preview/`](design-system/preview/): tarjetas HTML de colores, tipo y espaciado
- [`ui_kits/portal/`](design-system/ui_kits/portal/): kit de UI del portal ciudadano
- [`assets/logo-morelos.svg`](design-system/assets/logo-morelos.svg): logotipo institucional
- [`skills/humanizalo/`](design-system/skills/humanizalo/): reglas de redacción (humanizalo, MIT, con adaptación Morelos)

Vista interactiva: https://claude.ai/artifact/562LpCSYuoCVC8EPr6ZqUu

---

## 📦 Para Cloud Design

### Configuración rápida

```json
{
  "designSystemName": "Gobierno del Estado de Morelos",
  "supernova": "https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja",
  "configUrl": "https://raw.githubusercontent.com/jcarloschaconherrera-alt/morelos-design-system/main/design-system-config.json"
}
```

### Pasos para integrar

1. **Copiar la URL de configuración:**
   ```
   https://raw.githubusercontent.com/jcarloschaconherrera-alt/morelos-design-system/main/design-system-config.json
   ```

2. **Usar en Cloud Design:**
   - Pega la URL en Cloud Design
   - Selecciona "Morelos Design System"
   - Sincroniza los tokens

3. **Obtener valores actualizados:**
   - [Ir a Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

---

## 🎨 Componentes del Design System

### Colores
- Paleta oficial del Gobierno de Morelos
- Colores primarios, secundarios y neutrales
- Estados (hover, active, disabled)
- **[Ver en Supernova →](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)**

### Tipografía
- Familias tipográficas oficiales
- Escalas de tamaño
- Pesos y espaciados
- **[Ver en Supernova →](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)**

### Espaciado (Spacing)
- Sistema consistente basado en 4px
- Escalas responsive
- Breakpoints
- **[Ver en Supernova →](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)**

### Componentes
- Botones, inputs, cards, navs, etc.
- Patrones reutilizables
- Guías de implementación
- **[Ver en Supernova →](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)**

---

## 📁 Estructura del Repositorio

```
├── README.md                      ← Estás aquí
├── design-system-config.json      ← Config para Cloud Design
├── tokens/
│   ├── TOKENS_GUIDE.md            ← Cómo usarlos
│   └── supernova-reference.json   ← Referencia de estructura
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── bug-report.md          ← Reportar inconsistencias
├── CONTRIBUTING.md                ← Cómo contribuir
└── LICENSE
```

---

## 🚀 Cómo Usar Este Design System

### Para Desarrolladores
1. Consulta [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja) para valores exactos
2. Implementa los tokens en tu proyecto
3. Valida que tu código siga las especificaciones

### Para Cloud Design
1. Copia la URL de configuración
2. Sincroniza los tokens automáticamente
3. Los componentes usan los tokens oficiales

### Para Diseñadores
1. Abre [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)
2. Consulta la paleta, tipografía y componentes
3. Asegúrate de que los diseños sigan el system

---

## 📊 Información del Design System

| Campo | Valor |
|-------|-------|
| **Nombre** | Gobierno del Estado de Morelos |
| **Tipo** | Design System |
| **Versión** | 1.0.0 |
| **Estado** | Activo |
| **Acceso** | Público (documentación compartida) |
| **Fuente** | Supernova |
| **Última actualización** | 2026-04-22 |

---

## 🔄 Sincronización Automática

Este repositorio actúa como **punto de entrada y referencia** para:

- ✅ Cloud Design (obtiene config JSON)
- ✅ Desarrolladores (referencia rápida)
- ✅ Herramientas externas (consume design-system-config.json)
- ✅ Documentación centralizada (apunta a Supernova)

**La fuente oficial siempre es [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)**

---

## ❓ Preguntas Frecuentes

### ¿Dónde están los tokens reales?
→ En [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

### ¿Cloud Design puede sincronizarse automáticamente?
→ Sí, usando `design-system-config.json`

### ¿Qué hago si encuentro un error?
→ [Abre un issue](https://github.com/jcarloschaconherrera-alt/morelos-design-system/issues/new?template=bug-report.md) en GitHub

### ¿Puedo modificar los tokens?
→ No, están en Supernova (acceso público/compartido). Contacta al equipo de Morelos para cambios.

### ¿Hay control de versiones?
→ Sí, en GitHub. La versión actual es 1.0.0

---

## 📞 Contacto

- **Design System Official:** [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)
- **Repository Issues:** [GitHub Issues](https://github.com/jcarloschaconherrera-alt/morelos-design-system/issues)
- **Team Morelos:** Contacta al equipo oficial del Gobierno

---

## 📄 Licencia

Documentación pública del Gobierno del Estado de Morelos.

---

**Última actualización:** 2026-04-22  
**Mantenido por:** Equipo de Design System Morelos
