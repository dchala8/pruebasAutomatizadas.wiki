## Pros
* Es una herramienta de fácil implementación para realizar análisis y comparación de imagenes.
* Los resultados son obtenidos en términos porcentuales, por lo cual se puede definir un umbral de aceptación de acuerdo a los criterios definidos en la estrategia de pruebas.
* Los parámetros de comparación son configurables, permitiendo ignorar aspectos como ciertos colores, efectos de auti-suavizado, transparencia, etc.
* Se puede integrar con cualquier herrramienta compatible con javscript, lo que la hace flexible y portable.
* Tiene una baja curva de aprendizaje inicial, ya que ofrece una sintaxis clara y sencilla de entender.
* Permite ignorar de la comparación áreas específicas de la imagen.

## Contras
* Aunque la regresión es automatizada, siempre es necesaria la verificación humana para identificar si las diferencias encontradas hacen parte de un bug o están asociadas a un cambio de diseño planeado.
* La herramienta utiliza un simple algoritmo de comparación pixel a pixel, lo cual podría no ser práctico al comparar imagenes donde el contenido se desplaza solo unos pocos pixeles, generando inesperados resultados fallidos. Este comportamiento es indeseado en pruebas visuales de interfaz de usuario.