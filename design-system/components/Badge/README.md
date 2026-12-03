# Badge

Etiqueta compacta en píldora que marca el estado de un trámite o registro: un `<span>` con `badge` y una variante.

- **Lo que pones tú:** una palabra de estado ("Aprobado", "Pendiente").
- **Variantes:** `badge-success`, `badge-error`, `badge-warning` y `badge-info` para estados; `badge-primary` y `badge-secondary` para marcas de categoría.
- El estado siempre va escrito: el color no basta para distinguir éxito de error.
- `badge-warning` usa `sem-on-warning-low` sobre `sem-warning-low` (4.29:1); en texto de 11px queda por debajo de 4.5:1, así que acompáñalo de un contexto legible.
