# Primeras nociones de defensa_siciliana # 

Nuestro trabajo se centra en la creación de un archivo programable que simule el juego clásico AJEDREZ.

Para ello usamos 2 ficheros: el primer fichero (Tablero.txt) es fijo, es decir, no se modifica al usar varias veces el programa y contiene una representación de un tablero original de ajedrez con las mismas piezas y dimensiones, cuyo contenido es usado por el programa al leerlo por una cadena de caracteres y el segundo fichero (FinTablero.txt) no es un fichero fijo ya que cada vez que se ejecuta el programa cambia su contenido al ser el encargado de almacenar el ultimo movimiento de piezas que se produce en el tablero y se crea al escribir en un fichero el contenido de la cadena de caracteres usada en el primer.

También se usan 3 estructuras, 2 de ellas (casilla y _pcasilla) necesarias para realizar el movimiento de las figuras y una tercera (jaque) necesaria para determinar si alguno de los 2 reyes ha sido comido.

Además se utilizan vectores de estructuras:
```
_pcasilla peon[8], Peon[8]; 
casilla torre[2], Torre[2], caballo[2], Caballo[2], casilla alfil[2], Alfil[2], reina, Reina, rey, Rey;
```
Cuyos tipos de datos son los de las 2 estructuras comentadas antes y cuyas dimensiones dependen de la cantidad de piezas por figura, cabe destacar que las figuras Blancas son las mayúsculas mientras que las negras son las minúsculas

A parte se utiliza un vector de tipo entero de dimensión 64 (disponible) que se encarga de controlar los huecos o casillas (en este caso al ser una cadena de caracteres son posiciones) del tablero en donde se puede colocar una figura.

Por último una variable char (pieza) para saber que pieza se usa y una variable int (turno) que maneja si toca mover las piezas blancas o negras.

 