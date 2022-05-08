# Puppeteer

## Pros
* Permite que al cargar una pagina se pueda esperar a que carguen ciertos elementos de la misma antes de continuar con el test
* Permite usar múltiples tipos de selectores para interactuar con la pagina, esto incluye tags, ids, contenidos de los elementos entre otros
* Permite navegación entre paginas del navegador de manera sencilla
* Dado el usa asincronismo hacer manejo de errores es bastante simple
* En términos generales permite la escritura de código muy claro que permite evaluar con detalle lo que se esta haciendo y escribir flujos largos bien definidos
* En la medida que la pagina tenga Ids o clases mas especializadas y únicas, el proceso de testeo se puede hacer extremadamente sencillo
* Tiene una baja curva de aprendizaje inicial

## Contras
* Los sectores para esperar antes de continuar son limitados con la información encontrada
* Requiere la creación de métodos para procesos que deberían estar implementados como hacer click en un elemento por texto contenido o borrar el contenido de un texto input
* En algunos casos las actualizaciones de contenido no recargan la pagina y solo generan un spiner que también puede tener una demora en aparecer, si bien no es problema de puppeteer es un caso en el que tampoco tiene herramientas preestablecidas fuera de los conteos de tiempo
* Presenta fallos con algunos selectores, particularmente cuando están en listas, seleccionaba el primero independientemente de los criterios de selección únicos como el contenido, aunque no fue así para todos los casos de uso de listas
* El no conocer bien la herramienta puede llevar a test flaky
* Nuevamente, mas de manejo de la herramienta, pero en algunas ocasiones no se detiene en el punto donde hubo un error sino que sigue cometiendo errores hasta que llega a un error critico

# Kraken
