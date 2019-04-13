## Descripción del problema
Se debe desarrollar el juego Scrabble utilizando el lenguaje de programación Java, utilizando una lógica Servidor-Cliente. De 2 a 4 jugadores pueden participar en una misma partida con el objetivo de competir entre ellos. El jugador tiene dos opciones para jugar, puede elegir si crea una nueva partida o si se une a una ya existente, esto último lo puede lograr compartiendo un código que se le pedirá a los usuarios que quieran unirse a la partida.



## Planificación y administración del proyecto
### Lista de Features:
* Creación de una nueva partida multijugador.
* Unión a una partida existente
* Inicialización del juego
* Juego por turnos
* Creación de palabras horizontal y verticalmente
* Actualización del juego con nueva información de otros jugadores
* Finalización del juego
### Historias de usuario
1. Como jugador quiero que haya un menú sencillo, para así poder controlar bien el juego y que no haya ambigüedades.
2. Como jugador, quiero poder crear una partida, para poder definir un número de jugadores.
3. Como jugador espero que el sistema me brinde una manera sencilla de poder invitar a mis amigos a jugar, para poder jugar sin problemas.
4. Como jugador, espero poder unirme a una partida existente, para poder jugar en el momento que desee.
5. Como jugador espero que se cargue la partida del juego correctamente, para que no haya confusiones al jugar.
6. Como jugador quiero poder crear la palabra de una forma entretenida y eficiente, para que el juego sea más fluido.
7. Como jugador espero que haya un botón para verificar la palabra, para evitar confusiones del momento en que esté lista la palabra.
8. Como jugador espero tener una segunda oportunidad en caso de que la palabra sea inválida, para volver a intentarlo.
9. Como jugador espero poder contactar al experto en palabras, para que pueda verificar si mi palabra es correcta.
10. Como jugador quiero que no se salten turnos, para que sea un juego justo.
11. Como jugador espero que cuando algún jugador realiza su turno, los demás puedan ver que movimientos hizo, para poder estar actualizado en todo momento.
12. Como jugador espero que hayan varias formas de ganar el juego, para que sea un juego más entretenido.
### Descomposición de user story en tareas 
1. Creación de la pantalla de inicio.
2. * Creación de la pantalla para crear una nueva partida.
   * Conexión con el servidor.
   * (Servidor) Manejar conexiones con los jugadores.
   * (Servidor) Verificar que tipo de acción se desea realizar.
   * (Servidor) Creación de lista de partidas.
   * (Servidor) Creación de lista de jugadores con sus IDs.
   * Envío de información al servidor.
   * Generación de ID único para cada jugador.
   * Creación de una nueva partida.
   * Recepción de información del servidor.
   * Unión de jugador a nueva partida.
3. Generación de ID único para cada partida.
4. * Creación de pantalla para unión a partida existente.
   * Unión de jugador a partida existente por medio del ID de la partida.
   * Actualización del juego para los demás jugadores.
5. * Generación aleatoria de piezas para cada jugador.
   * Escoger aleatoriamente a un jugador para iniciar la partida.
   * Creación de la pantalla de juego. 
   * Creación de cuadrícula de juego o actualización de cuadrícula.
   * Carga de diccionario.
6. * Drag and drop de letras para formar las palabras.
   * Obtención de la palabra creada por el jugador en la cuadrícula.
7. Envío de la palabra creada al servidor para validarla.
8. Dar 2 oportunidades al jugador del turno actual para formar un palabra, caso contrario dar la oportunidad de consultar al experto en palabras. 
9. * Manejo de SMS para el experto en palabras.
   * Recepción de respuesta del experto.
   * Agregación de palabra nueva al diccionario de palabras.
10. Validación del turno actual por medio del ID único de cada jugador.
11. Actualización del juego cada vez que un jugador realiza un movimiento o completa su turno.
12. Validar que el jugador con el puntaje más alto o el que acabe con todas sus fichas primero gane.

## Diagrama de clases 
![](https://github.com/paola0298/ProyectoI_CE/blob/master/res/images/Captura%20de%20pantalla%20de%202019-04-12%2022-37-03.png)

![](https://github.com/paola0298/ProyectoI_CE/blob/master/res/images/_Diagrama de clases.png)

## Descripción de las estructuras de datos desarrolladas
Se utilizo como estructura de datos listas enlazadas simple y circular, las cuales consisten en el almacenamiento de nodos. Para la solución del proyecto se utilizó una lista enlazada simple la cual tiene sólo una dirección. Además, para el tablero se utiliza una matriz, la cual es una matriz bidimensional que tiene objetos de tipo Token. 

## Descripción de algoritmos desarrollados
Se utiliza una listas enlazadas para guardar:
-Partidas existentes
-Jugadores
-Fichas
-Palabras Actuales
Para validar el que el jugador entre a una partida existente se utilizará un ID de partida. La lista se recorre hasta encontrar el ID de la partida, de no encontrarse se le informa al jugador. 
Para colocar las palabras se presiona la letra y luego se presiona donde quiere que se coloque. El usuario puede preguntar por medio de un mensaje a un experto si la palabra creada es valida, si quiere intentar otra vez o pasar el turno.
Al usuario colocar una palabra en la matriz, se actualiza la matriz internamente y al presionar el botón se envía al servidor, donde se actualiza el juego para los demás jugadores.


## Problemas encontrados

Durante el diseño del proyecto se encontraron problemas en la definición de las tareas, debido a la dependencia de algunas tareas sobre otras. En el momento del desarrollo se dieron complicaciones para probar los algoritmos porque para probar el algoritmo para la obtención de la palabra creada por el jugador en la cuadricula se necesitaba el algoritmo crear la palabra y este no estaba completado aún. Por fortuna esto no impidió que las partes esenciales del proyecto se pudieran desarrollar sin problemas mayores.

En la utilización de la librería gráfica JavaFX se encontraron problemas para adaptar la librearía mencionada a la solución por lo que se requirió modificar en parte del diseño para compatibilizar la solución a las herramientas disponibles. También se tuvieron problemas para hacer que el cliente supiera cuando ya era su turno, y se resolvió utilizando hilos, esto para consultárselo al servidor cada cierto intervalo de tiempo.

Se encontraron problemas en la administración del grupo, la falta de comunicación y orden fue un factor clave, que afectó el desarrollo y la planificación del proyecto, esto debido a la falta de experiencia de los miembros, no obstante, gracias al esfuerzo y disciplina del equipo los problemas de organización y sus derivados se pudieron solucionar.