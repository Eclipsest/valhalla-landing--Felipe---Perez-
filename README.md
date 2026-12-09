# Valhalla — Auditoría de software

- **Estudiante:** Felipe Pérez Vargas
- **Clan:** Van Rossum
- **Cohorte:** 8

## Enlaces

- [Repositorio en GitHub](https://github.com/Eclipsest/valhalla-landing--Felipe---Perez-)
- [Sitio publicado](https://eclipsest.github.io/valhalla-landing--Felipe---Perez-/)

## Capturas

### Vista móvil — 375 px

![Captura de la página en móvil a 375 px](./assets/mobile-375.png)

### Vista de escritorio — 1440 px

![Captura de la página en escritorio a 1440 px](./assets/desktop.png)

### Validación con el validador W3C

![Resultado del validador W3C sin errores ni advertencias](./assets/image.png)![alt text](./assets/image.png)

## Decisiones técnicas

1. **Etiquetas semánticas:** usé `header` para presentar la sección principal, `main` para reunir el contenido único, `section` para dividir las partes temáticas, `article` para las tarjetas independientes y `footer` para cerrar la página. También usé `nav` en los menús para que su estructura sea clara y accesible.
2. **Grid o Flexbox según el contenido:** utilicé Flexbox en elementos alineados en una sola dirección, como el formulario de suscripción, el contenido de las tarjetas y la navegación. En cambio, usé Grid mediante las clases de Bootstrap y columnas `row` para organizar secciones completas y distribuir el contenido en 2 o 3 columnas en escritorio; en móvil se apilan.
3. **Menú sin JavaScript:** resolví el menú móvil con un `input` de tipo `checkbox` conectado por `id` a una etiqueta visible. La pseudoclase `:checked` junto con CSS muestra u oculta la navegación al pulsar el botón “Menú”, sin dependencias de JavaScript.

## Plus realizados (A)

- Diseño adaptable para móvil y escritorio.
- Carrusel móvil de testimonios construido solo con HTML y CSS, usando enlaces de destino, `:target` y desplazamiento con `scroll-snap`.
- Navegación móvil desplegable sin JavaScript.
- Uso de Bootstrap para la cuadrícula responsive y utilidades de alineamiento.
- Atributos `alt` en las imágenes y etiquetas `label` en los campos de formulario.
- Al realizar el Plus (A) no añadi ningun framework al realizarlo.



## Declaración de uso de IA

**No usé inteligencia artificial para desarrollar este proyecto,Mi principal Ayuda fueron mis repositorios de GITHUB como RuedaLibre Para el desarrollo de la actividad**

## Retos encontrados y soluciones

- **Responsive de las secciones:** al cambiar de un diseño de escritorio a columnas apiladas en móvil, ajusté las clases responsive de Bootstrap y las reglas de CSS para evitar desbordamientos y mantener el espaciado.
- **Menú sin JavaScript:** el principal reto fue controlar el estado abierto y cerrado. Lo resolví con un `checkbox` oculto visualmente y una etiqueta que funciona como disparador, activando el menú mediante `:checked`.
- **Carrusel en móvil:** hice que los testimonios fueran desplazables horizontalmente y respetaran puntos de ajuste; además, añadí controles basados en enlaces y anclas sin JavaScript.
- **Validación HTML:** corregí la estructura hasta obtener una página comprobada con el validador W3C sin errores ni advertencias.
