ROS

Bitácora 

***

En este día los espíritus patunos están de buen humor, nos hemos puesto al día con respecto al día anterior (de lo que nos faltó de la capacitación anterior) conectamos el duckiebot a internet porque ahora el puerto que estaba fallando funcionó y con ayuda de un duckietowner engineer, instalamos visual studio dentro de ubuntu y logramos instalar el joy package en el duckiebot utizando la interfaz más intuitiva del vscode 

***

Después hicimos la prueba de modificar un nodo, utilizando la terminal vimos experimentalmente qué botón representaba qué indice de los array de buttons y direcciones dentro del código del duckiebot por lo que, luego de discutir un poco cuáles serían los controles adecuados para que, avance, retrocesa y, frene, decidimos que los controles solo iban a funcionar si apretabamos el botón A, avance con el R, retroceda con L y gire a la izquierda o derecha con los que están al lado de esos (lo siento no soy un experto en joysticks aqui puro emulador a lo pobre). Este desafío  lo hicimos modificando el nodo que nos dieron en python, al principio tuvimos un error de variable porque se nos olvidó cambiar algunas por el nombre que les dimos (por ejemplo y->frenar) pero luego de un par de compilaciones y revisiones quedó todo fino.

***

Habiendo finalizado todo esto pusimos el duckiebot en el suelo y lo echamos a andar, entonces ocurrió nuestro primer enfrentamiento... El duckiebot del grupo de al lado estaba ahí y no tenía buena cara, entonces comenzó un combate a muerte entre duckiebots, un duelo nunca antes visto con mucha violencia y sangre... Hasta que se pusieron a bailar, quizás esta fue la primera vez que se ha avistado la danza de  apareamiento de un duckiebot. ///

Volviendo al duckiebot, vimos notablemente que se giraba un poco a la izquierda cuando terminaban de acelerar las ruedas, al observar, hacer unos tests y cambios en la variable omega al Patricio MCQueen, concluimos que la rueda izquierda desaceleraba lento y andaba un poco más lento que la rueda derecha. Para solucionar esto intentamos dos cosas; pedimos un par de ruedas de repuesto y se las intercambiamos, lo testeamos, mismo problema, entonces pusimos que al usar el comando de avanzar o retroceder le pusimos una velocidad omega constante de forma antihoraria... Pero falló denuevo.
No pudimos solucionar "ese" problema pero nos dijieron que quizás cambiaban los drivers del motor y que probablemente era eso así que no le dimos más importancia.

***

Por último Felipe hizo el test de manejo y todo fue bien 🗿


