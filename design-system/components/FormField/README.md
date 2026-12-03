# FormField

Campo de formulario con etiqueta, control y texto de ayuda o error: un contenedor `field` con `<label>`, el control (`input`, `select` o `textarea`) y, opcional, `helper` o `error-msg`.

- **Lo que pones tú:** la etiqueta, el control con su `placeholder` de ejemplo ("Ej. Juan Pérez García") y el texto de ayuda o el mensaje de error.
- Control: fondo `sem-bg-base`, borde `sem-border-md` de 1.5px, radio `border-radius-sm`; en foco el borde pasa a `sem-accent-primary`.
- Error: añade la clase `error` al control y un `error-msg` que diga qué corregir ("CURP inválida. Revisa los datos."). El asterisco de obligatorio usa `sem-error`.
- Radio y checkbox: `check-row` dentro del `field`, con `accent-color` Mora.
- Desactivado: el atributo `disabled` (`sem-disabled-fill`); no lo uses para datos que la persona deba leer.
