# 📋 ORDINARIA — Notas de Variables y Configuración

> Documento de referencia para modificar los valores y adaptar la calculadora a otras versiones o servicios.

---

## ⚙️ Variables principales

Estas son las horas asignadas a cada tipo de turno. Se definen en el array `campos` del `<script>` en `index.html`.

| Campo                     | ID input           | Horas fijas | Notas                                         |
|---------------------------|--------------------|-------------|-----------------------------------------------|
| Refuerzo (entre semana)   | `n_refuerzo`       | **12 h**    | Turno de refuerzo ordinario                   |
| Extra (entre semana)      | `n_extra`          | **14 h**    | Turno extra                                   |
| Guardia (entre semana)    | `n_guardia`        | **21 h**    | 14 h guardia + 7 h libranza post-guardia       |
| Turno mañana              | `n_maniana`        | **7 h**     | Jornada ordinaria mañana                      |
| Libranza sábado           | `n_sabado`         | **7 h**     | Fin de semana                                 |
| Libranza domingo          | `n_domingo`        | **7 h**     | Fin de semana                                 |
| Vacaciones                | `n_vacaciones`     | **7 h/día** | Cada día de vacaciones cuenta 7 h             |
| Asuntos propios (moscosos)| `n_moscosos`       | **7 h/día** | Días de libre disposición                     |
| Canosos                   | `n_canosos`        | **7 h/día** | Días por antigüedad                           |

---

## 🔧 Campos personalizados (X horas)

Hay dos campos libres donde el usuario introduce nombre, horas y número de veces:

| Campo                    | ID nombre         | ID horas       | ID veces        |
|--------------------------|-------------------|----------------|-----------------|
| Turno personalizado      | `custom_nombre`   | `custom_horas` | `custom_veces`  |
| Otros (protocolos, etc.) | `otros_nombre`    | `otros_horas`  | `otros_veces`   |

---

## 📐 Jornada de referencia

```javascript
const REFERENCIA_MES = 140;   // horas/mes de jornada ordinaria
// Anual = 140 × 12 = 1.680 h/año
```

Para cambiar la jornada de referencia (por ejemplo, a 130 h/mes), modifica únicamente esta constante.

---

## 🎨 Personalización visual

Las variables de color están en el bloque `:root` del CSS:

```css
:root {
  --bg:       #0d1117;    /* fondo principal */
  --surface:  #161b22;    /* tarjetas */
  --surface2: #1c2330;    /* inputs */
  --border:   #2a3441;    /* bordes */
  --accent:   #e8513a;    /* color de acento (rojo-naranja) */
  --accent2:  #f0a04b;    /* segundo acento (ámbar) */
  --green:    #3fb950;    /* verde para "otras situaciones" */
  --text:     #e6edf3;    /* texto principal */
  --text-muted: #7d8590;  /* texto secundario */
}
```

---

## 📁 Estructura de archivos (para GitHub/Vercel)

```
Ordinaria/
├── index.html          ← aplicación completa (standalone, sin dependencias)
├── VARIABLES.md        ← este archivo de notas
├── README.md           ← descripción pública del proyecto
└── .gitignore          ← (opcional) excluir .DS_Store, etc.
```

---

## 🚀 Cómo añadir nuevos tipos de turno

1. Añade un nuevo bloque `<div class="row">` en el HTML con el input correspondiente.
2. Añade un objeto al array `campos` en el script:

```javascript
{ id: 'n_nuevo_turno', h: XX, pid: 'p_nuevo_turno' },
```

3. Donde `h` es el número de horas que cuenta ese turno.

---

## 🔄 Versiones / Changelog

| Versión | Fecha      | Cambios                        |
|---------|------------|--------------------------------|
| 1.0     | 2025-03    | Versión inicial — Urgencias    |

---

> **Nota**: Este archivo no tiene efecto en la aplicación. Es solo un documento de referencia para el desarrollador.
