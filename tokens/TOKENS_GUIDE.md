# 📖 Guía de Uso de Design Tokens

Cómo usar los design tokens del Gobierno del Estado de Morelos en tus proyectos y con Cloud Design.

---

## 🎯 Tokens Principales

### 1. **Colores** 🎨

**Categorías:**
- **Primarios:** Color principal del gobierno
- **Secundarios:** Colores de apoyo
- **Neutrales:** Grises y tonos neutros
- **Feedback:** Éxito, error, advertencia, información

**Dónde encontrarlos:**
→ [Supernova - Colores](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

**Cómo usarlos:**
```css
/* En CSS */
color: var(--color-primary);
background-color: var(--color-neutral-light);

/* En SCSS */
$color-primary: #...;
$color-secondary: #...;
```

---

### 2. **Tipografía** ✍️

**Incluye:**
- Familias tipográficas
- Tamaños (h1, h2, h3, body, small)
- Pesos (regular, semibold, bold)
- Line-heights y letter-spacing

**Dónde encontrarlos:**
→ [Supernova - Tipografía](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

**Cómo usarlos:**
```css
/* Heading 1 */
.h1 {
  font-family: var(--font-family-primary);
  font-size: var(--font-size-h1);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
}

/* Body */
.body {
  font-size: var(--font-size-body);
  line-height: var(--line-height-normal);
}
```

---

### 3. **Espaciado (Spacing)** 📏

**Sistema:**
- Base: 4px
- Escala: xs (4px), sm (8px), md (16px), lg (24px), xl (32px)

**Dónde encontrarlos:**
→ [Supernova - Espaciado](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

**Cómo usarlos:**
```css
/* Padding */
.card {
  padding: var(--spacing-lg);  /* 24px */
  margin-bottom: var(--spacing-md);  /* 16px */
  border-radius: var(--border-radius-md);
}

/* Grid spacing */
.grid {
  gap: var(--spacing-md);
  margin: var(--spacing-xl);
}
```

---

### 4. **Componentes** 🧩

**Incluye:**
- Botones (primary, secondary, tertiary)
- Inputs (text, email, password, etc.)
- Cards
- Navigation
- Formularios
- Modals

**Dónde encontrarlos:**
→ [Supernova - Componentes](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

**Cómo usarlos:**
```html
<!-- Botón primario -->
<button class="btn btn-primary">
  Etiqueta del botón
</button>

<!-- Input -->
<input type="text" class="input input-text" placeholder="Escribe aquí...">

<!-- Card -->
<div class="card">
  <h3>Título</h3>
  <p>Contenido</p>
</div>
```

```css
.btn-primary {
  background-color: var(--color-primary);
  color: var(--color-white);
  padding: var(--spacing-md) var(--spacing-lg);
  border-radius: var(--border-radius-md);
  font-size: var(--font-size-body);
  font-weight: var(--font-weight-semibold);
}

.btn-primary:hover {
  background-color: var(--color-primary-dark);
}
```

---

## 🔗 Acceder a los Tokens

### Opción 1: Desde Supernova (Recomendado)
```
https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja
```
✅ Siempre actualizado  
✅ Fuente oficial  
✅ Valores exactos

### Opción 2: Desde GitHub
```
https://github.com/jcarloschaconherrera-alt/morelos-design-system
```
✅ Referencia local  
✅ Fácil de clonar  
✅ Backup

### Opción 3: Cloud Design (Automatizado)
```
https://raw.githubusercontent.com/jcarloschaconherrera-alt/morelos-design-system/main/design-system-config.json
```
✅ Sincronización automática  
✅ Cloud Design consume directamente  
✅ Actualización continua

---

## 💻 Integración en Proyectos

### Para Web (CSS/SCSS)

**1. Importa las variables:**
```scss
// variables.scss — importa desde Supernova o define localmente
$primary-color: #...;  // valor exacto en Supernova
$spacing-unit: 4px;
```

**2. Usa en componentes:**
```scss
.button {
  background: $primary-color;
  padding: $spacing-unit * 3;
  border-radius: 4px;
}
```

### Para Figma

1. **Abre Supernova**
2. **Exporta los tokens a Figma**
3. **Sincroniza en tus archivos de diseño**

### Para Cloud Design

1. **Copia la URL de config:**
   ```
   https://raw.githubusercontent.com/jcarloschaconherrera-alt/morelos-design-system/main/design-system-config.json
   ```

2. **En Cloud Design:**
   - Settings → Design Systems
   - Importa la URL
   - Sincroniza tokens

3. **Los componentes usan los tokens automáticamente**

---

## ✅ Buenas Prácticas

### ✅ Haz esto

```css
/* Usa tokens */
.button {
  background-color: var(--color-primary);
  padding: var(--spacing-md);
  font-size: var(--font-size-body);
}
```

```html
<!-- Usa clases estandarizadas -->
<button class="btn btn-primary">Guardar</button>
```

### ❌ Evita esto

```css
/* Colores hardcodeados — MAL */
.button {
  background-color: #FF5733;
  padding: 16px;
  font-size: 14px;
}
```

---

## 🔄 Mantener Consistencia

**Antes de implementar:**

1. ✅ **Consulta Supernova** para el token exacto
2. ✅ **Valida contra especificaciones** del design system
3. ✅ **Usa nombres de variables consistentes**
4. ✅ **Documenta cambios** si los hay

**Si encuentras una inconsistencia:**

1. 🐛 [Reporta en GitHub](https://github.com/jcarloschaconherrera-alt/morelos-design-system/issues)
2. 📋 Describe el problema
3. 🔗 Incluye links a Supernova y al código
4. ✅ El equipo revisará y sincronizará

---

## 📚 Recursos Adicionales

- **Supernova Oficial:** https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja
- **GitHub Repository:** https://github.com/jcarloschaconherrera-alt/morelos-design-system
- **Issues/Soporte:** https://github.com/jcarloschaconherrera-alt/morelos-design-system/issues

---

## ❓ Preguntas Frecuentes

### ¿Qué token uso para...?
→ Consulta [Supernova](https://morelosdesign.supernova-docs.io/latest/foundations/design-tokens-y3wBmCja)

### ¿Debo crear tokens nuevos?
→ No, propón al equipo en GitHub y evalúen en Supernova

### ¿Cómo sincronizo con Cloud Design?
→ Importa la URL de config en Cloud Design Settings

### ¿Qué pasa si un token cambia?
→ GitHub y Cloud Design se actualizan automáticamente

### ¿Puedo usar colores diferentes?
→ No, mantén consistencia con la paleta oficial

---

**¡Gracias por mantener la consistencia del design system!** 🎨
