# Design System — Mesa de Ayuda (UI Kit)

Librería de componentes de interfaz reutilizables construida con **CSS3 puro**
(variables `:root`, modelo de cajas y selectores avanzados) para el **Sistema de
Gestión de Incidentes** de la asignatura *Desarrollo de Sistemas Informáticos*.

- **Actividad:** #5 · Unidad 3 · UTM Online — Período Abril/Agosto 2026
- **Paleta:** extraída del escudo de la Universidad Técnica de Manabí

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Página de demostración con todos los componentes |
| `style.css` | Hoja de estilos del Design System (UI Kit) |
| `README.md` | Esta guía de uso |

## Cómo usarlo

Vincula la hoja de estilos en el `<head>` de cualquier página del sistema:

```html
<link rel="stylesheet" href="style.css">
```

Luego aplica las clases del UI Kit al marcado HTML.

## Componentes

### Botones
Clase base `.btn` + una variante de color.

```html
<button class="btn btn--primary">Crear ticket</button>
<button class="btn btn--secondary">Guardar borrador</button>
<button class="btn btn--danger">Eliminar</button>
<button class="btn btn--outline">Cancelar</button>
```
Variantes: `--primary`, `--secondary`, `--danger`, `--outline`.
Estados incluidos: `:hover`, `:focus-visible` y `disabled`.

### Campos de formulario
Clase común `.form-control` para `input` y `select`.

```html
<div class="form-group">
  <label class="form-label" for="asunto">Asunto</label>
  <input class="form-control" type="text" id="asunto">
</div>
```
Añade `.is-invalid` al campo para marcar un error.

### Tarjetas de ticket
```html
<article class="card">
  <div class="card__header">
    <span class="card__id">#TK-1042</span>
    <span class="badge badge--alta">Alta</span>
  </div>
  <div class="card__body">
    <h3 class="card__title">Título del incidente</h3>
    <p class="card__text">Descripción del ticket.</p>
  </div>
  <div class="card__footer">
    <button class="btn btn--primary">Atender</button>
  </div>
</article>
```

### Etiquetas de prioridad (badges)
```html
<span class="badge badge--alta">Alta</span>
<span class="badge badge--media">Media</span>
<span class="badge badge--baja">Baja</span>
```

### Alertas de mensaje
```html
<div class="alert alert--success">Operación completada.</div>
<div class="alert alert--warning">Ticket sin actualizar.</div>
<div class="alert alert--error">No se pudo guardar.</div>
```

## Paleta de colores

| Rol | Variable | HEX |
|---|---|---|
| Primario | `--color-primary` | `#139849` |
| Secundario | `--color-secondary` | `#F9D23D` |
| Éxito | `--color-success` | `#2E9E4F` |
| Advertencia | `--color-warning` | `#E58E34` |
| Error | `--color-error` | `#D12C26` |

## Características

- Variables CSS centralizadas en `:root` para toda la línea gráfica.
- Regla general `box-sizing: border-box` (patrón del compendio, Unidad 3).
- **Responsive:** se adapta a escritorio, tablet y móvil (< 768px).
- **Accesible:** foco visible por teclado, contraste adecuado y respeto a
  `prefers-reduced-motion`.
- Código comentado y organizado; los estilos se reutilizan mediante clases comunes.
