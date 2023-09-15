Actividades Realizadas

El principal desafío semanal consistió programar un detector de patos que permitiera detectar patos en imágenes, detectando el amarillo.
Para enfrentar este desafío, comenzamos por entender los conceptos de Image Processing y Computer Vision que se encontraban en el google colab que subieron a enlaces. En esto aprendimos el uso de espacios de colores como RGB y HSV y las operaciones básicas que se pueden realizar en imágenes, como la dilate y erode, luego, dentro del duckiebot configuramos la terminal para poder acceder, programar y publicar la máscara para poder ajustar los parámetros del template que nos dieron.


***

Por esta razón, los conceptos vistos en clases fueron de gran utilidad para enfrentar este desafío. Inspirándonos en el colab pudimos escribir comandos para que la cámara pueda crear una máscara para que filtre el amarillo.
Lo más complejo del desafío fue ajustar los límites de color de manera que la segmentación fuera precisa en imágenes con más iluminación. Para esto, tuvimos que ir el día siguiente de la capacitación porque se nos agotó el tiempo, logramos configurar bien la máscara con el erode y el dilate, pero el blob se generaba de forma muy extraña, por lo que después de varios intentos quedó un blob extraño todavía, pero que siempre encerraba el color amarillo.


***

Dicho esto no logramos implementar correctamente el blob y se debió a no comprender que hacen los valores x,y,w,h en el template que, a pesar de intentar distintas configuraciones, nos daba cosas raras. Por eso subimos nuestro código en github para (algún día) revisarlo
Con esto aprendimos los conceptos fundamentales de Image Processing y Computer Vision para detectar el amarillo, ajustar los parámetros lo necesario para que capte el amarillo pero no el blanco incluso si la imágen está muy iluminada asi que seguiremos en el siguiente capítulo


***

NO HAY MEME ADMIN SE HA PUESTO AL DIA CON CAA Y ELECTRO (SAPONE ME VA A RAJAR NO TENGO NINGUNA DUDA AYUDA ESTO NO ES UN MEME) 

![image](https://github.com/franciscogonzalezu/bitacoras-2023-f.g/assets/140219655/6305b088-b867-4969-b680-bc36258f0470)
