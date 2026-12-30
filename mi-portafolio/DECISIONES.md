# Decisiones del portafolio

## Arquitectura

- El sitio es estático y utiliza HTML semántico (`header`, `nav`, `main`, `section`, `article`, `aside` y `footer`) para que su estructura sea clara, accesible y fácil de indexar.
- El contenido, la presentación y las interacciones están separados en `index.html`, `css/style.css` y `js/app.js`. No se agregan frameworks ni dependencias externas, lo que reduce el peso inicial y evita solicitudes de terceros.
- El diseño parte de pantallas móviles y amplía sus rejillas con Flexbox, CSS Grid y cuatro breakpoints. Los controles de navegación y tema incluyen estados accesibles; la navegación respeta la preferencia de movimiento reducido.
- Los proyectos enlazan a su demo y/o repositorio cuando son públicos. Los proyectos privados o locales se indican como tales.
- El formulario valida nombre, correo y mensaje en el navegador y luego abre el cliente de correo del visitante con un `mailto:` prellenado hacia `villaralan11@gmail.com`.

## Paleta de colores

- El tema claro es el predeterminado: fondo gris casi blanco (`#f5f5f7`) y superficies blancas, con una jerarquía sobria inspirada en páginas de producto de Apple.
- El azul (`#06c`) destaca enlaces y acciones; el texto gris carbón y las superficies neutras mantienen la jerarquía visual simple.
- El tema oscuro conserva esa jerarquía con fondo negro y superficies oscuras. Todos los tonos se gestionan con Custom Properties y el tema elegido se guarda en el navegador.

## Tipografía

- Se usa una pila de sistema nativa (`-apple-system`, BlinkMacSystemFont, system-ui y equivalentes) para una lectura limpia y sin solicitudes a fuentes externas.
- La tipografía monoespaciada se limita a etiquetas pequeñas; el resto del sitio prioriza una presentación simple y editorial.

## Mantenimiento

- Al agregar un proyecto, actualizar `index.html` y, si es público, enlazar demo y código.
- Cambiar el sufijo `?v=` de `css/style.css` y `js/app.js` al publicar cambios de estilos o scripts para evitar caché vieja.
