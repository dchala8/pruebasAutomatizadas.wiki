## Kraken
Para los escenarios de prueba con generación de datos en Kraken utilizamos diferentes estrategias:
* Datos aleatorios: Se realizó uso de la herramienta Faker para generar cadenas de caracteres con diferentes longitudes. También se utilizó la librería integrada de Faker, especialmente para crear datos de tipo String.
* Datos peuso aleatorios dinámicos: Se utilizaron en escenariospositivos donde se requiere obtener utilizar data predefinida para obtener respuestas esperadas. En la funcionalidad de miembros se utilizó data para crear interactuar con los miembros de la aplicación (crear, actualizar, modificar). También se utilizó en escenarios donde se seleccionaba un color de un pool e

## Contras
* Aunque la regresión es automatizada, siempre es necesaria la verificación humana para identificar si las diferencias encontradas hacen parte de un bug o están asociadas a un cambio de diseño planeado.
* La herramienta utiliza un simple algoritmo de comparación pixel a pixel, lo cual podría no ser práctico al comparar imagenes donde el contenido se desplaza solo unos pocos pixeles, generando inesperados resultados fallidos. Este comportamiento es indeseado en pruebas visuales de interfaz de usuario.