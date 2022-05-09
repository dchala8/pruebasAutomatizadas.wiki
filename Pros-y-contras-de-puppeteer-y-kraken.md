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
## Pros
* Es una herramienta ligera que no requiere altos recursos de procesamiento.
* Permite construir un proyecto base que trae incorporada una estructura de archivos aplicando patron BDD, lo que permite integrar a otros roles del negocio a entender y construir las pruebas desde otra perspectiva.
* Permite realizar comandos de señalización para probar aplicaciones donde intervienen varios usuarios.
* Tiene soporte multiplataforma, lo que permite realizar pruebas a una aplicación desde diferentes dispositivos y sistemas operativos.
* Facilita la creación de escenarios de pruebas con datos aleatorios gracias a la integración con Faker y otras librerias.
* Posibilidad de poder reusar un faker utilizado en un escenario anterior.

## Contras
* La documentación no es suficientemente completa, especialmente para indicar posibles problemas durante la instalación y cómo se podrían resolver.
* No hay documentación sobre como realizar la ejecución de las pruebas en casos donde existan múltiples escenarios y features.
* La construcción del proyecto base no trae por defecto la creación de archivos que cumplan con patrones de diseño como Page Object o screenplay.
* La documentación es confusa respecto a los identificadores que pueden utilizarse con faker, dado que la estructura propuesta como $FAKERNAME_ID no es clara. En realidad la estructura se compone del tipo de dato (Name,Number,Email,String,String,Date,URL) y el ID. Ejemplo: number_3, string_2.
* A pesar de que es posible varios archivos .step para construir la lógica de los casos de prueba, no hay una referencia sobre está característica en la documentación.
* No hay información sobre cómo ejecutar varios escenarios de manera secuencial, lo que requiere una gran capacidad de procesamiento en casos donde existen muchos escenarios.



