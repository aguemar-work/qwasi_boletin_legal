# 📝 Reseña del Proyecto: Generador de Boletines (Actualizada)

Este documento resume el análisis técnico y de producto tras las últimas mejoras implementadas (incluye enlace para boletín completo, botones «Ver boletín» / «Ver norma» y auditoría de código de mayo 2026).

---

## ✅ Lo Bueno

- **Encaje con el problema:** Herramienta interna sin backend innecesario. Astro + página estática = carga rápida y despliegue simple.
- **Experiencia de edición:** Controles de texto rico (negrita, cursiva, listas), bloques dinámicos, reordenar temas y campo «Enlace para boletín completo» con botón **Ver boletín** sobre el logo de El Peruano.
- **Diseño visual:** Inter, tarjetas, simulador de cliente de correo y paleta corporativa QWASI; se siente profesional para un MVP interno.
- **Autoguardado:** `localStorage` recupera título, enlace del boletín, bloques y contenido enriquecido sin fricción.
- **Categorización en el correo:** Etiquetas SST / Medio Ambiente y tipo (ej. Resolución) se reflejan en el HTML final.
- **HTML de correo bien pensado:** Tablas, estilos inline, ancho 600px, comentarios `<!--[if mso]-->` y botones compatibles con Outlook.
- **Copiar al portapapeles:** Uso de `ClipboardItem` con `text/html` para pegar con formato en Gmail/Outlook — por encima del típico «copiar código».
- **Botones de acción claros:** **Ver boletín** (enlace global) y **Ver norma** (por tema) comunican bien la intención al destinatario.

---

## ❌ Lo Malo

- **Monolito en frontend:** `NewsletterForm.astro` supera las **~1.160 líneas** (markup + script + estilos globales). Cada feature nueva (como `peruanoLink`) aumenta el costo de mantenimiento.
- **Manejo de strings HTML:** `generateEmailHTML` concatena template literals. Funciona hoy; escala mal si el diseño del email crece o hay más plantillas.
- **Duplicación de lógica:** La recolección de bloques del DOM está repetida en `updatePreview` y `copyToClipboard`. Cambios en campos exigen tocar dos sitios (riesgo de desincronización).
- **TypeScript superficial:** Mucho `any`, interfaces en el frontmatter que no enlazan con el `<script>`, y sin ESLint/Prettier/tests en el proyecto.
- **Inconsistencias de producto:** `package.json` dice `boletin_informativo` pero la UI muestra «Boletín Legal»; `salutation` / `closing` en `initialContent` no se usan (el correo tiene textos fijos).
- **Validación de enlaces parcial:** Solo `blockLink` tiene validación básica en el input; `peruanoLink` y el contenido del editor no pasan por las mismas reglas.

---

## 😱 Lo Feo

- **Manipulación directa del DOM:** `createElement`, `insertAdjacentHTML`, `innerHTML` y `querySelector` en bloque. Funcional, pero imperativo y más difícil de depurar que un enfoque declarativo.
- **Código muerto o a medias** (engaña al que mantiene el proyecto):

  | Pieza | Estado |
  |--------|--------|
  | `initialContent` | Definido, no usado |
  | `interface BlockData` (`linkTitle`, etc.) | No conectada al script |
  | `sanitizeRichText()` | **Definida pero nunca llamada** — la descripción va cruda al HTML del correo |
  | `mainImageUrl` | Soportado en guardado y email, **sin campo en el formulario** |
  | `empty-blocks-msg` | Referenciado en JS, **no existe en el DOM** |
  | `toggleBlock()` | Busca `content-${id}` pero los bloques usan `block-${id}` — colapsar no funciona |
  | Variable `title` en `addBlock` | Asignada y no usada |

- **Contenido sin escapar:** `subject`, subtítulos, descripción (`innerHTML` del editor) y URLs se interpolan directo en el HTML. Para uso interno de confianza suele bastar; un texto con `</td>` o HTML inesperado puede romper el layout del correo o la vista previa.
- **Vista previa hacky:** Se inyecta un documento HTML completo (`<!DOCTYPE>…`) dentro de `#email-preview` vía `innerHTML`. Los navegadores lo toleran; no es el patrón más limpio.

---

## 🛠️ Lo Mejorable (Próximos Pasos)

Prioridad sugerida **antes de más features**:

1. **Modularizar:** Extraer `generateEmailHTML` (y tipos del estado del boletín) a `src/lib/emailTemplate.ts`.
2. **Un solo origen de verdad:** Función `collectFormState()` usada por vista previa, `localStorage` y copiar al portapapeles.
3. **Sanitizar o eliminar:** Usar `sanitizeRichText` al generar el correo, o borrar la función si no se va a usar.
4. **Limpiar fantasmas:** Terminar o quitar `mainImageUrl`, `toggleBlock`, `empty-blocks-msg`, `initialContent` y tipos no usados.
5. **Validación de URLs:** Aplicar la misma lógica a `peruanoLink` y, si aplica, escapar atributos `href` / texto insertado en el HTML.
6. **Componentes UI:** Extraer el bloque de edición de tema a un módulo propio para reducir el monolito.

---

## 📊 Veredicto (referencia)

| Criterio | Nota aprox. |
|----------|-------------|
| ¿Resuelve el problema del equipo? | 8/10 |
| UX / presentación | 8/10 |
| Calidad del HTML de correo | 7.5/10 |
| Mantenibilidad / arquitectura | 4.5/10 |
| Seguridad / validación | 5/10 |
| Higiene del código (dead code, tests) | 4/10 |

**En corto:** MVP interno **sólido y usable**; la deuda técnica es de **orden y limpieza**, no de «no saber programar». Si el alcance se congela, puede vivir así; si crecen campos y editores, conviene la pasada de limpieza de la tabla anterior.

---

## 🚀 El Futuro

- **Plantillas configururables:** Colores o logos desde la UI, guardados en `localStorage`.
- **Gestión de imágenes:** Campo real para `mainImageUrl` o selector de cabecera alternativa.
- **Exportación / importación JSON:** Compartir borradores entre el equipo Legal.
- **Compatibilidad correo:** Pruebas manuales o checklist para Outlook desktop, Outlook web y Gmail al pegar HTML.
- **Textos configurables:** Saludo y cierre editables (hoy hardcodeados en el template del email).

---

*Última revisión: mayo 2026.*
