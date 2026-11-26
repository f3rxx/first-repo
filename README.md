# Sitio web: Carlo Acutis Education School (CAES)

Página de inicio (landing page) del colegio. Es un sitio estático en HTML, CSS y JavaScript, sin dependencias ni proceso de compilación.

## Cómo verlo

**Opción rápida:** haz doble clic en `index.html` y se abrirá en el navegador.

**Con un servidor local** (recomendado para probar el mapa y el formulario como en producción). Desde esta carpeta:

```
npx serve .
```

Luego abre la dirección que aparezca, normalmente http://localhost:3000.

Para ver la página sin animaciones, como en las capturas de revisión, añade `?static` a la dirección. Por ejemplo: `index.html?static`.

## Cómo publicarlo

Sube la carpeta completa a cualquier hosting web estático: el hosting del dominio, Netlify, Vercel, GitHub Pages u otro. Los archivos necesarios son:

```
index.html
css/
js/
assets/img/
assets/fonts/
```

Los archivos originales de `assets/` (fotos, escudo y textos `.md`) no son necesarios en el servidor. Consérvalos como respaldo.

## Estructura

| Archivo | Qué contiene |
|---|---|
| `index.html` | Todo el contenido y los textos de la página |
| `css/styles.css` | Diseño: colores, tipografía, composición, animaciones y versión móvil |
| `js/config.js` | WhatsApp y servicio de envío del formulario |
| `js/main.js` | Menú, navegación, animaciones, pestañas y validación del formulario |
| `assets/img/` | Imágenes optimizadas para la web, derivadas de los originales |
| `assets/fonts/` | Tipografías Bricolage Grotesque (títulos) y Onest (textos) |

## Dónde modificar los textos institucionales

Todos los textos están en `index.html`. Cada sección empieza con un comentario visible, por ejemplo `<!-- ============ MISIÓN Y VISIÓN ============ -->`.

| Texto | Dónde está |
|---|---|
| Frase principal y presentación | Sección `INICIO`, clases `hero__lead` y `hero__text` |
| Pilares educativos | Sección `PILARES`, elementos `<li class="pillar ...">` |
| Misión | Comentario `TEXTO OFICIAL: Misión` |
| Visión | Comentario `TEXTO OFICIAL: Visión` |
| Identidad, «Las raíces no cambian», áreas, actividades, familia y valores | Sección `QUIÉNES SOMOS` |
| Dirección y teléfonos | Sección `CONTACTO` y pie de página |

Los textos se tomaron de los documentos de `assets/`:
- `mision_vision_CAES.md`
- `definicion_institucional_caes_sección_inicio.md`
- `contacto_CAES.md`

Si cambian los textos oficiales, actualiza también esos documentos.

## Pendientes de información

Estos datos no estaban en los recursos, así que se dejaron espacios marcados:

1. **Correo electrónico institucional:** en `index.html`, busca `PENDIENTE: correo institucional` y reemplaza «Próximamente» por un enlace `<a href="mailto:correo@dominio">correo@dominio</a>`.
2. **Redes sociales:** busca `PENDIENTE: redes sociales` y pon los enlaces a las cuentas oficiales.
3. **Ubicación exacta en el mapa:** el mapa busca la dirección «Carrera 30 #46-80, Villavicencio». Si el punto no queda exacto:
   - abre Google Maps;
   - busca el colegio y elige *Compartir → Insertar un mapa*;
   - copia la dirección del atributo `src` y reemplaza la del `<iframe>` en la sección Contacto.
4. **Envío del formulario** (siguiente sección).
5. **Imagen para redes sociales:** cuando el dominio esté publicado, cambia `og:image` en `index.html` por la dirección completa, por ejemplo `https://caes.com/assets/img/og-caes.jpg`.

## Formulario de contacto

El formulario valida todos los campos en el navegador. **Por ahora no envía mensajes**, porque el sitio no tiene un servidor para recibirlos. Cuando un visitante completa el formulario, la página le dice claramente que la solicitud no se ha enviado y le ofrece mandar los mismos datos por WhatsApp a Secretaría.

Para activar el envío real:

1. Crea un formulario en un servicio como [Formspree](https://formspree.io), Getform o Basin, o usa un servidor propio.
2. Copia la dirección de envío que te den. Por ejemplo: `https://formspree.io/f/abcd1234`.
3. Pégala en `js/config.js`, en `formEndpoint: ''`.

Desde ese momento el formulario envía los datos y muestra la confirmación solo si el servicio responde correctamente.

## WhatsApp

El número está en `js/config.js` (`whatsapp: '573123272029'`, Secretaría) y en los enlaces `https://wa.me/573123272029` de `index.html`: el botón flotante y la línea de WhatsApp en Contacto. Si el número cambia, actualízalo en los tres lugares.

## Imágenes

Las versiones web están en `assets/img/`: se redujeron de tamaño y la foto del patio se recortó para quitar la marca de agua y la fecha del teléfono. Los originales no se modificaron.

Para añadir una foto nueva:
1. Guarda una copia de unos 1600 px de ancho en `assets/img/`, y otra de unos 900 px para móviles.
2. Usa los dos tamaños en el atributo `srcset`, como en las imágenes existentes.
3. Escribe un texto `alt` que describa la foto.

Publica fotos de estudiantes solo con la autorización de sus familias.

## Colores

Los colores se definen una sola vez al inicio de `css/styles.css`, en `:root`:
- **Azules del escudo:** `--navy-900`, `--blue-600`, …
- **Rojo:** `--red-600`
- **Neutros:** `--sand-50`, `--ink`, …

Cambiar un valor ahí lo actualiza en toda la página.

## Accesibilidad

- Navegación completa con teclado, enlace para saltar al contenido y foco visible.
- Pestañas de áreas accesibles con las flechas del teclado.
- Formulario con etiquetas y mensajes de error asociados a cada campo.
- Contraste de texto según WCAG AA.
- Si el dispositivo tiene activado «reducir movimiento», las animaciones se desactivan.
