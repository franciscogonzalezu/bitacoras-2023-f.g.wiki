Bitácora de Implementación del Sistema de Autonomía Paralela de Nivel 3


***

En la capacitación de hoy, tuvimos que implementar un sistema de autonomía paralela de nivel 3. Para esto, y con el conocimiento que obtuvimos hace algunas capacitaciones nos propusimos terminarlo. De la capacitación pasada, teníamos los publisher correctamente de la distancia real al tópico del joy controller, y la cámara detectaba correctamente a los patitos.

***

Comenzando la capacitación, hicimos el fork y pull del github como se nos indicó para utilizar los nuevos parámetros de la cámara entrenada que venía y lo ajustamos para que viera bien a los patitos. Luego verificamos que anduviera bien, pero notamos que en los nodos del doble callback había un problema, aunque nos habían ayudado para hacerlo de esta manera, después como que algo se cayó hacia atrás en el código y no pudimos hacer el test en la pista, pues el duckiebot no echaba a andar los motores a diferencia de como lo hacía en capacitaciones pasadas. Mi teoría es que estaba sobreescribiendo un nodo algún callback y por eso el duckiebot no andaba.

***

Ahora se abre un nuevo arco como equipo porque se nos asignó a nosotros tres el proyecto del duckieTesla y para ello, nos juntamos con nuestros mentores (Nacho y Pachon). Para ello nos organizamos como grupo e hicimos el primer intento de carta Gantt. Como propuesto quedó revisar como usar Docker y ver la documentación del Duckietown training experience.