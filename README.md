# Eurocontainer · E=Gedesel · BOX Integration Systems

Página de presentación para feria. Sitio estático (sin servidor, sin compilación): se publica tal cual en GitHub Pages.

**La web se ha movido a https://eurocontainer-gedesel-boxis.github.io/** (repositorio `eurocontainer-gedesel-boxis.github.io`), para que Google muestre el nombre del sitio y el símbolo y no «qrcard».

Este repositorio se mantiene solo para que sigan funcionando las direcciones antiguas: `index.html` redirige a la nueva dirección (los QR de las tarjetas de la feria apuntan a https://eurocontainer-gedesel-boxis.github.io/qrcard/) y aquí siguen los GIF de la firma de Outlook (`assets/firma-ruben-ruiz-boxis-v*.gif`), que ya están pegados en correos. **No borres este repositorio ni esos GIF.** El resto del contenido de abajo describe la web, que ahora se edita en el repositorio nuevo.

## Estructura

```
index.html            Contenido de la página
css/styles.css        Estilos (una sola hoja, sin parches superpuestos)
js/ui.js              Interfaz: aparición al hacer scroll, inclinación 3D de tarjetas, navegación, pase de fotos de Remolinos, vCards
js/viewer.js          Visor 3D de la unidad (three.js)
js/free-orbit.js      Controlador de cámara con órbita libre de 360° en todas las direcciones
assets/3d/            Modelo GLB propio (boxis-modelo.glb) y logotipo de Eurocontainer para la chapa
assets/logos/         Logotipos de BOX, Eurocontainer y E=Gedesel: `*-color.png` (a color, para fondo oscuro) y `*-original.png` (colores tal cual, para fondo claro)
assets/img/           Fotografías de la unidad y del belly tank
assets/img/remolinos/ Pase de fotos de Remolinos: vista aérea (01, la principal) y ampliaciones (02 a 06), con miniatura `-mini` y versión grande `-full`
assets/video/         Los dos vídeos del selector de la galería (cada uno con versión ligera para la vista normal, versión grande para pantalla completa, póster y miniatura `-mini`):
                      1. `montaje-*`: montaje del contenedor y del belly tank (H.264, con audio), ligera 848×478 y 4K nativa 3840×2160 (archivo original del propietario del sitio)
                      2. `boxis-recorrido*`: recorrido 3D del proceso de BOX Integration Systems (H.264, sin audio), ligera 960×540 y 1080p; empieza y termina con el mismo rótulo de las tres empresas que el cierre del vídeo 1
vendor/three/         three.js (r188dev) incluido en local (la página funciona sin CDN ni conexión a otros servidores)
```

## Visor 3D

Trabaja directamente sobre `assets/3d/boxis-modelo.glb`. Para cambiar el modelo basta con sustituir ese archivo por otro con los mismos nombres de material (`estructura-container`, `torre-extraccion`, `estructura-belly-tank`, `motor`, `ventilador-del-motor`, `aspas-ventilador`, `silenciador-escape`, `aislamiento-tubo-escape`, `cuadro-de-potencia`, `cuadros-de-control`, `filtros-de-aire`).

En tiempo de ejecución el visor añade lo que el GLB no trae: normales con aristas vivas, materiales físicos y suciedad por posición, tejado corrugado (el modelo original está abierto por arriba), sillines del silenciador, iluminación con sombras y los logotipos originales de Eurocontainer proyectados sobre la chapa corrugada.

Tres vistas:
1. **Exterior completo**: unidad cerrada con logotipos. Se abre de perfil (vista lateral a 90°) y gira sola 360°; el encuadre se recalcula en cada ángulo para que la base nunca quede cortada.
2. **Interior del contenedor**: corte animado (tejado, torre y lateral retirados) con motor, radiador, cuadros y filtros.
3. **Interior del belly tank**: solo se muestra el depósito (el contenedor se oculta) y queda abierto por un lateral.

Interacción: arrastrar para orbitar sin límites (360° en horizontal y en vertical, también desde abajo; `js/free-orbit.js`), rueda para acercar (tras pulsar en el visor, para no bloquear el scroll de la página), pulsar un componente para aislarlo y encuadrarlo, botones y teclado (flechas, + / −, Esc, Inicio, 1 / 2 / 3). En pantallas táctiles, un dedo gira y dos dedos acercan y orbitan. Cada pieza se identifica por color-ID en GPU, por lo que la selección es exacta.

Los parámetros editables (vistas, cortes, textos de cada pieza, posición y tamaño de los logotipos) están al principio de `js/viewer.js` (`PARTS`, `MODES`, `LOOKS`, `DECALS`).

## Tipografías y logotipos
- Titulares e interfaz: Barlow Condensed, Inter y Manrope, cargadas desde Google Fonts con tipografías del sistema como alternativa.
- Los logotipos proceden de los archivos facilitados, sin redibujar: se reescalan con separación limpia de color y transparencia (sin halos). Sobre el fondo oscuro se usa la versión a color (símbolo con sus colores de marca y rotulación clara) y sobre la chapa del modelo 3D la versión original con sus colores. En el logotipo de Eurocontainer la geometría procede del archivo de mayor resolución alineado con el logotipo facilitado.

## Galería
Cuatro elementos en una fila (unidad, belly tank, vídeo del montaje, instalaciones). El vídeo solo carga sus metadatos hasta que se pulsa reproducir. Al pasar a pantalla completa cambia automáticamente a la versión 4K nativa (`data-hires` en `index.html`, lógica en `js/ui.js`); con «ahorro de datos» activado se mantiene la versión ligera. Ambas versiones llevan audio. El archivo 4K es el vídeo original del propietario del sitio (sin reescalar); la versión ligera es un recorte a 848×478 del mismo origen para que la vista normal no tenga que descargar el archivo grande. En tablet pasa a 2×2 y en móvil a una columna.

## Contactos
Las tres tarjetas del equipo de BOX Integration Systems tienen el mismo formato (teléfono, correo, horario y sede), descargan su vCard desde `js/ui.js` (objeto `team`) y abren el correo con `mailto:`.

## Galería
- **Pase de fotos de Remolinos:** la foto de «Instalaciones en Remolinos» cambia sola cada 3 segundos y en bucle, empezando por la vista aérea. Con el ratón encima se detiene y se despliegan dentro de la foto las miniaturas para elegir cualquiera (la elegida se queda 8 segundos antes de seguir). En el móvil se desliza con el dedo. Para añadir o quitar fotos basta con añadir o quitar `<img class="slide">` en `index.html` (con `data-thumb` y, si hay versión grande, `data-full`). Los tiempos están en `js/ui.js` (`INTERVAL` y `HOLD`).
- **Pantalla completa:** al pulsar cualquier foto de la galería (Unidad Eurocontainer, Depósito en planta y las de Remolinos) se abre a pantalla completa, con flechas para pasar entre todas, deslizamiento en el móvil y cierre con la X, con Esc o pulsando fuera de la foto. Las fotos de Remolinos usan su versión `-full` (2560 px) en este visor.

## Google (Search Console)
- La página está verificada en Google Search Console con la etiqueta `google-site-verification` de `index.html`. No hay que quitarla: si se borra, la verificación deja de valer.
- `sitemap.xml` lista la página y sus fotos; se envía desde Search Console en «Sitemaps».
- En `index.html` hay datos estructurados (`application/ld+json`) con las tres empresas: nombre, logo, web oficial, dirección y, en Eurocontainer y Gedesel, teléfono y correo generales. Si cambia algún dato de contacto, hay que cambiarlo también ahí.
- Sección «Dónde estamos» (`#ubicacion`), encima de los contactos de BOX: un bloque por empresa en el orden de la página. Cada empresa tiene un desplegable con sus sedes en España (Eurocontainer: Remolinos, Zaragoza, Figueruelas P6 y P8; E=Gedesel: Zaragoza y Teruel; BOX Integration Systems: Remolinos, que comparte con Eurocontainer). Al pulsar una sede, el mapa de Google se mueve a ella; cada una tiene «Cómo llegar». Direcciones de las webs oficiales y coordenadas de Google Maps, en `data-sede` de cada botón.
- Cabecera y pie: los logos de las tres empresas en este orden, Eurocontainer, E=Gedesel y BOX Integration Systems. Arriba a la izquierda llevan al inicio de la página; abajo, centrados, cada uno lleva a su web oficial (eurocontainer.es, gedesel.net y boxis.es).
- Tarjetas de Eurocontainer y E=Gedesel: en «Sede» hay un desplegable «Otras sedes» con el resto de direcciones (cada una enlaza a Google Maps). En ordenador se abre flotando para no descuadrar las tarjetas; en el móvil, dentro de la tarjeta. Si cambia alguna sede, hay que cambiarla aquí y en «Dónde estamos».

## Firma de correo

`firma.html` (no indexada) contiene la firma de Rubén Ruiz para Outlook: el GIF `assets/firma-ruben-ruiz-boxis-v3.gif` (versión navideña, 600×338, en bucle; la v1 corporativa sigue en `assets/firma-ruben-ruiz-boxis-v1.gif`) enlazado a esta página. Se abre en el navegador, se copia con Ctrl+A y Ctrl+C y se pega en el editor de firmas de Outlook; la imagen se sirve desde esta web, así que no caduca. Si se cambia el diseño, se sube con otro nombre (`-v2`, `-v3`…) porque el Outlook nuevo guarda en caché la imagen de cada dirección.
