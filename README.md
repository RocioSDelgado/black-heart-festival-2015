# Black Heart Festival · 2015

**Diseño de interacción y producción multimedia**  
Proyecto de 3.º de Comunicación Audiovisual · Laura Mateos del Pozo y Rocío Delgado Crespo

¿Cómo puede alguien descubrir el sonido de un festival y, en la misma visita, averiguar quién toca, dónde se celebra y cómo llegar? Esa pregunta conecta las dos funciones de Black Heart Festival, una web que combina la presentación audiovisual del evento con una guía para el público.

El proyecto se desarrolló en **2015** con Adobe Flash Professional CS6 y ActionScript 3.0. El **26 de julio de 2016** que aparece en las pantallas es la fecha anunciada para el festival. La versión que se puede recorrer hoy es una reconstrucción posterior en HTML, CSS, SVG y JavaScript.

[Versión web en GitHub Pages](https://rociosdelgado.github.io/black-heart-festival-2015/) · [Repositorio](https://github.com/RocioSDelgado/black-heart-festival-2015)

## Una visita en tres pasos

1. **Inicio → Cartel → Artistas.** Observa cómo se mantienen la fecha, el lugar y el menú mientras cambia el contenido central. Se puede explorar la programación sin perder las referencias prácticas.
2. **+ Info.** Reproduce el vídeo. La imagen en movimiento comparte espacio con una breve presentación del festival. Al cambiar de sección, el vídeo se pausa.
3. **Multimedia → Galería.** Usa las flechas de la barra superior para recorrer las 15 posiciones de la galería. Es el ejemplo más claro de cómo se trasladó la navegación de Flash a JavaScript.

## Las decisiones de diseño de 2015

El encargo pedía una interfaz intuitiva, un tono informal, coherencia con el logotipo y presencia de las redes sociales. La presentación de clase recoge el análisis de la competencia, los guiones gráficos, la estructura de navegación y la usabilidad.

La paleta se apoya en dos tonos próximos al negro y al blanco, `#010101` y `#FCFCFC`. Sobre esa base, las fotografías y el cartel aportan color. El escenario de **1024 × 768 píxeles** reserva la parte superior para la identidad del festival y los datos de la cita, el centro para cada sección y el pie para los patrocinadores.

La dificultad de mantener una interfaz tan estable se aprecia al abrir el archivo de trabajo. En Flash, cada sección tenía su propia línea de tiempo. Había que coordinar las capas de imágenes, textos y botones con los fotogramas en los que debían responder a un clic. El proyecto reúne **diez escenas** y una biblioteca de símbolos reutilizables.

## Qué ocurría al pulsar un botón

En la pantalla de inicio, el botón de **+ Info** escuchaba el clic del usuario. La función asociada enviaba la reproducción al primer fotograma de la tercera escena. Estas dos líneas proceden del archivo original, la primera del registro del evento y la segunda del interior de la función.

```actionscript
info2_btn.addEventListener(MouseEvent.CLICK, fl_ClickToGoToScene_10);
MovieClip(this.root).gotoAndPlay(1, "Escena 3");
```

En la galería, las acciones `nextFrame()` y `prevFrame()` desplazaban el cabezal de reproducción. La posición en la línea de tiempo determinaba qué fotografía se veía. Hoy esa posición se guarda en una variable de [navegacion.js](docs/navegacion.js).

```js
function changePhoto(step) {
  photo = (photo + step + 15) % 15;
  go(9);
}
```

Al avanzar desde la última posición se vuelve a la primera. La función `go` muestra el grupo gráfico correspondiente y oculta los demás. Así se puede comparar una misma decisión de interacción en dos entornos de programación.

## Cómo se recuperó la web

Los navegadores actuales ya no ejecutan el complemento Flash Player. Para conservar el proyecto se partió del archivo editable FLA. Se leyeron los datos XML que describían las escenas, las capas y los símbolos, y se recuperaron los recursos multimedia de su biblioteca.

| Elemento de Flash | Adaptación para el navegador |
| --- | --- |
| Escenario y posición de los elementos | Un SVG con las coordenadas originales mantiene la proporción 4:3 al cambiar de tamaño. |
| Símbolos y mapas de bits | Las imágenes se guardaron en WebP y se reutilizan desde las escenas. |
| Eventos y fotogramas de ActionScript | JavaScript controla la sección visible y la posición de la galería. |
| Vídeo FLV incrustado | Se recuperaron la imagen y el audio y se codificaron en MP4 con H.264 y AAC. El reproductor utiliza controles HTML. |

En **+ Info**, por ejemplo, la primera extracción dejó todo el párrafo en una línea. Para recuperar la composición se ajustó el texto al ancho de su columna y se volvió a colocar el vídeo a la izquierda.

### Alcance de la reconstrucción

La barra superior pertenece a la adaptación y permite acceder directamente a las diez escenas. Se conserva la composición de escritorio. En pantallas pequeñas se reduce el conjunto. Algunas animaciones, acciones de los botones y enlaces externos del original quedan fuera de esta versión. Las secciones de entradas y reservas son demostrativas.

## Cómo abrirlo

Descarga el repositorio, descomprímelo y abre [docs/index.html](docs/index.html) en un navegador. Conserva la carpeta `assets` junto al HTML. No necesitas instalar Flash ni compilar el proyecto.

- [Guía de publicación en GitHub Pages](PUBLICAR.md)
- [Código de navegación](docs/navegacion.js) y [estilos](docs/estilos.css)
- [Presentación académica](originales/Black-Heart-Festival.pptx) y [archivo fuente de Flash](originales/Black-Heart-2015.fla)

El vídeo aparece en la biblioteca original con el nombre *Coachella 2015- Thank You.flv*. Los materiales audiovisuales y las marcas de terceros pertenecen a sus respectivos titulares.
