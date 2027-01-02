# KR_Enciclopedia

Colección personal de enciclopedias ilustradas en español de la saga Kingdom Rush, desarrollada por Ironhide Game Studio.

El proyecto reúne **1,000 fichas de seis juegos**. Cada enciclopedia permite consultar torres, héroes, enemigos y jefes, comparar estadísticas y explorar habilidades e invocaciones. Las ilustraciones originales se conservan dentro de cada archivo HTML, con una paleta de colores inspirada en el mundo de cada juego.

## Colección de enciclopedias

| No. | Juego | Enciclopedia | Estatus |
|:---:|---|:---:|:---:|
| 01 | Kingdom Rush | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_KR.html) | Completado |
| 02 | Kingdom Rush Frontiers | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_Frontiers.html) | Completado |
| 03 | Kingdom Rush Origins | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_Origins.html) | Completado |
| 04 | Kingdom Rush Vengeance | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_Vengeance.html) | Completado |
| 05 | Kingdom Rush 5: Alliance | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_Alliance.html) | Completado |
| 06 | Kingdom Rush Genesis | [Consultar](https://oliver-sa21.github.io/KR_Enciclopedia/Enciclopedia_Genesis.html) | Completado |

## Tecnologías utilizadas

| Tecnología | Implementación |
|---|---|
| HTML5 | Estructura de las enciclopedias y sus fichas. |
| CSS3 | Paletas de colores, vistas previas y adaptación a diferentes pantallas. |
| JavaScript | Búsqueda, filtros, navegación entre fichas y selección de niveles y variantes. |
| Base64 | Integración de ilustraciones e iconos en los archivos HTML. |
| Python | Extracción, procesamiento y verificación de imágenes y datos. |
| 7-Zip | Extracción de recursos originales de los videojuegos. |
| Git | Control de versiones del proyecto. |
| GitHub | Almacenamiento del repositorio y publicación mediante GitHub Pages. |

## Características

- Fichas ilustradas con estadísticas, descripciones y habilidades en español.
- Torres agrupadas por familia y nivel de mejora, con sus especializaciones.
- Héroes con estadísticas máximas, habilidades y pasivas cuando están disponibles.
- Torres y héroes extra de escenarios específicos, con filtros propios.
- Bestiarios ordenados por primera aparición, con filtros para jefes y minijefes según el juego.
- Identificación de enemigos exclusivos del modo infinito y de posible contenido descartado.
- Numeración independiente por categoría y búsqueda por nombre, número o habilidad.
- Vistas previas ampliables y navegación entre fichas con los botones Anterior y Siguiente.
- Paneles de unidades e invocaciones en la vista completa, con sus imágenes y estadísticas.
- Selector de modos de ataque, transformaciones y variantes en las fichas correspondientes.
- Identificación de las facciones de Linirea y Vez’nan en Alliance y filtro de torres clásicas en Genesis.
- Ilustraciones e iconos originales integrados en cada HTML y verificados para detectar archivos dañados.
- Consulta en línea mediante GitHub Pages y uso sin conexión al descargar el HTML de cada juego.
- Impresión y exportación a PDF desde el navegador.

## Identidad visual

Cada enciclopedia utiliza una paleta inspirada en la ambientación de su videojuego.

| Juego | Inspiración | Paleta de colores |
|---|---|---|
| Kingdom Rush | Linirea | Verde bosque y dorado |
| Frontiers | Hammerhold | Marrón, arena y ámbar |
| Origins | Reino élfico | Verde esmeralda y plata |
| Vengeance | Ejército de Vez’nan | Negro y carmesí |
| Alliance | Alianza de Linirea y Vez’nan | Azul profundo y dorado |
| Genesis | Armaduras de Linirea | Azul acero, marfil y oro |

## Contenido de la colección

| Juego | Torres | Torres extra | Héroes | Héroes extra | Bestiario | Total de fichas |
|---|---:|---:|---:|---:|---:|---:|
| Kingdom Rush | 20 | 3 | 13 | 0 | 70 | 106 |
| Kingdom Rush Frontiers | 20 | 10 | 16 | 3 | 64 | 113 |
| Kingdom Rush Origins | 20 | 8 | 16 | 3 | 51 | 98 |
| Kingdom Rush Vengeance | 88 | 4 | 17 | 0 | 127 | 236 |
| Kingdom Rush 5: Alliance | 84 | 17 | 19 | 3 | 130 | 253 |
| Kingdom Rush Genesis | 88 | 16 | 15 | 3 | 72 | 194 |
| **Total** | **320** | **58** | **96** | **12** | **514** | **1,000** |

Cada nivel o especialización de torre cuenta como una ficha. Las 88 fichas de torres de Genesis incluyen 68 propias y 20 clásicas. El bestiario incluye a los jefes y minijefes. Las invocaciones y variantes que aparecen dentro de una ficha se cuentan junto con ella.

## Estructura del repositorio

```text
KR_Enciclopedia/
├── elementos/
│   ├── Alliance/
│   ├── Frontiers/
│   ├── Genesis/
│   ├── KR/
│   ├── Origins/
│   │   ├── Enemigos/
│   │   ├── Extras/
│   │   ├── Heroes/
│   │   ├── Invocaciones/
│   │   ├── Torres/
│   └── Vengeance/
│       ├── Enemigos/
│       ├── Extras/
│       ├── Heroes/
│       ├── Invocaciones/
│       ├── Torres/
├── Enciclopedia_Alliance.html
├── Enciclopedia_Frontiers.html
├── Enciclopedia_Genesis.html
├── Enciclopedia_KR.html
├── Enciclopedia_Origins.html
├── Enciclopedia_Vengeance.html
└── README.md
```

## Autor

**Oliver Sánchez Arrioja**

## Créditos

Kingdom Rush y sus recursos gráficos pertenecen a Ironhide Game Studio.

Este proyecto es una colección personal no oficial, desarrollada con fines informativos, educativos y de entretenimiento, sin fines comerciales.
