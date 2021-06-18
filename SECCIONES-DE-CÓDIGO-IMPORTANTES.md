                                    SECCIONES DE CÓDIGO IMPORTANTES

Antes de iniciar a programar cada una de las clases, instancias y métodos para realizar el programa se procedió a declarar las variables y funciones que se iban a usar durante toda la programación del juego. En este apartado se declararon las variables de música, se declararon variables para las imágenes y se realizaron las funciones para que estas imágenes pudieran verse en la interfaz gráfica del juego. Además, se definió otra función que pudiera mostrar el cuadro de texto en donde se pudiera colocar el nombre del jugador 


MOVIMIENTO DEL JUGADOR 


En este proyecto, con respecto al movimiento del jugador es el mismo en los tres niveles, por lo tanto, se creó la clase jugador1, se definieron sus atributos y se definió su único método, el cual es la función update, la cual se encarga de actualizar la posición y la vida del jugador por cada fotograma. Para que el jugador se pudiese mover mediante las flechas del teclado o mediante las letras wasd, se realizó con el código pygame.key.get_pressed. Mediante este código se determinó las coordenadas a las que se tenía que mover el jugador si se presionaba una flecha del teclado. Adjunto imagen

![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/1.png)

Posteriormente, como la imagen del jugador en los atributos se colocó dentro de un rectángulo, mediante el código de la siguiente imagen se logra que el jugador colisione con otro objeto correctamente, evitando dejar espacios vacíos con los que se pueda colisionar
 
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/2.png)

Finalmente, mediante el atributo self.vida_restante, se va a lograr determinar cuando el jugador está muerto o cuando sigue con vida y cuánta vida tiene, esto se realizó de la siguiente manera
 
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/3.png)








FUNCIONAMIENTO DE LOS PROYECTILES


Antes de explicar el funcionamiento de los proyectiles se tiene que explicar la creación de cada uno de los tres niveles. Para crear los tres niveles se creó una clase niveles, la cual tenía distintas funciones. Dentro de estas funciones se encontraba la función del Nivel1, Nivel2 y Nivel3. Dentro de cada una de estas funciones se encontraba la clase Meteoros, la cual se encarga de crear los meteoritos que tienen que ser esquivados por el jugador. Esto se hizo de esta forma debido a que si se utiliza la clase Meteoros como una clase global, no es posible asignarle un método por el cual la colisión de cada meteorito con el jugador le reste vida, dado que, el jugador es creado hasta que se inician los niveles. En los tres niveles el funcionamiento de los meteoritos es igual, solamente cambia su cantidad, por lo tanto, se va a explicar la clase Meteoros en específico. 
Primeramente, se definió los atributos que posee un meteoro, los cuales son, una coordenada “x” y una coordenada “y”. Después, dentro de esta clase se generó la función update, la cual se encarga del movimiento de los meteoritos. Dentro de esta función se determinó un conjunto de condiciones, para que el movimiento de los meteoros fuera impredecible. Esto se realizó mediante el módulo random. En resumen, en esta parte se colocó la condición de que, si alguno de los meteoros colisionaba con algún borde de la pantalla de juego, cambiara su dirección tanto en x como en y de manera aleatoria, por lo que esto permite que el meteoro tenga una dirección impredecible. Este módulo random también se utilizó para cambiar la velocidad con la que se movían los meteoritos luego de colisionar con el borde de la pantalla. Igualmente, se determinó que, si el meteoro colisionaba con el jugador,  este se destruyera y le quitara una vida al jugador, además que con respecto al puntaje, el jugador perdiera una determinada cantidad de puntos dependiendo del nivel. Adjunto código del movimiento

![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/4.png)







FUNCIONAMIENTO DE LA PANTALLA PRINCIPAL Y DE LOS BOTONES


Para el funcionamiento de los botones tanto en la pantalla principal como en las ventanas auxiliares se generó una clase llamada Botón, la cual cambia el color del botón cuando el  mouse se posiciona sobre el botón. También se creó la clase Cursor, la cual se encarga de rastrear la posición del mouse para así determinar la colisión de este con algunos de los elementos de la pantalla principal y de las pantallas auxiliares del juego. Adjunto imagen.
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/5.png)

Para poder crear la pantalla principal, la pantalla de mejores puntajes y la pantalla complementaria se creó la clase Menus, en la cual se realizaron varias funciones, cada una de estas funciones se realizaron con el objetivo de poder construir la interfaz gráfica de los menús. Primeramente, se creó la función inicio, en la cual se creó un while loop, el cual consiste en que mientras la variable iniciar sea True, se ejecute y se actualice todo lo que se define en el loop. En el loop se cargaron todas las imágenes y se les asignó su lugar en la pantalla principal. Adjunto imagen del loop, y todas sus características. Adjunto la imagen del loop

 ![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/6.png)



En el mismo while loop, se realizó el conteo de eventos, lo cual es esencial a la hora de trabajar con pygame. Este conteo de eventos se realizó con un ciclo for, y estos eventos son, por ejemplo, cuando se aprieta x botón pasa x cosa, etc. Adjunto imagen
 ![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/7.png)


De la misma forma en como se realizó la pantalla inicio, también se realizó la pantalla complementaria y la de los puntajes, este último se va a explicar de manera más desarrollada.







FUNCIONAMIENTO DE LOS PUNTAJES

Los puntajes se recopilan siempre que el juego termine en un archivo de texto llamado records.txt. En este archivo de texto, se guarda “nombre del jugador:” y luego el puntaje en formato str al finalizar el juego de cualquier forma, por ejemplo (jose:160). Estos datos servirán para poder realizar su ordenamiento mediante la función Quicksort, programada en un archivo .py diferente al del juego. 
Para la determinación de un nuevo récord, e informar al jugador si este consiguió uno de los mejores 7 puntajes, se definió una pantalla llamada nuevo_record. Para llamar a esta pantalla, primero se define que al finalizar el juego se guarda el puntaje del jugador, se ejecute la función quick_sort_record y se evalúe si este es mayor a 1 de los 7 mayores puntajes retornados por el Quicksort.
Si el puntaje del jugador es mayor a uno de los 7 mejores puntajes, se pasa a la pantalla nuevo_record, en la cual se muestra al jugador el puntaje obtenido y la posición, la cual se obtiene sumando una posición cada vez que el jugador no supere uno de los mejores puntajes. Adjunto las imágenes de los códigos
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/8.1.png)  

![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/8.2.png)


Con respecto a la pantalla de puntajes, esta se definió dentro de la clase Menus. Aquí se tomó la lista ordenada creada por el algoritmo Quicksort, y después con la función dibujar_texto, se procedió a colocar los siete resultados más altos obtenidos por el o los jugadores, tomando los primeros siete valores de la lista creada por medio del algoritmo Quicksort. Igualmente, se creó el botón home para que desde ese lugar se pudiera volver a la pantalla principal. Adjunto imagen del código
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/9.png)


Archivo records.txt, en donde se guarda el nombre del jugador y su puntuación
 
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/10.png)








IMPLEMENTACIÓN DEL ALGORITMO QUICKSORT EN EL JUEGO
Primeramente, se definió una función llamada Quick_sort, la cual recibe una lista(desordenada) la cual se crea a partir del archivo de texto llamado records.txt. Al ser una lista con sus elementos en formato string, primero la función separa los nombres de los jugadores de sus puntajes para luego realizar el reordenamiento y conforme va ordenando los puntajes, los une al nombre de su respectivo jugador, y retorna a la función dos listas, una con los puntajes menores al pivote y otra con los puntajes menores al pivote. Esto se hace hasta que la lista quede completamente ordenada. 
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/11.png) 

Además, se creó otra función recursiva llamada quick_sort_record, la cual recibe una lista desordenada la cual también se crea a partir del archivo de texto records.txt, pero esta solamente toma el valor de los puntajes para luego ordenarlos y utilizar esta lista creada con la función para determinar si el puntaje del jugador es mayor a alguno de los siete mejores puntajes. 
![](https://github.com/goz310103/OPERATION-MOON-LIGHT-PROYECTO-II/blob/main/wiki_images/12.png)




