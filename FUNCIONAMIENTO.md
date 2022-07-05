# Resumen # 
En resumen el programa se basa en una cadena de caracteres que lee el fichero Tablero.txt y a partir de ahí se "juega" con las posiciones de la cadena de caracteres imprimiendo o eliminando las distintas figuras del ajedrez y terminando el juego al pulsar 'f' o 'F' o al producirse un jaque mate.
## Inicializar ##
Estas funciones se emplean para asignar a los distintos vectores de estructuras las posiciones de la cadena de caracteres que estos representan y manejan (las piezas).
```
void iniciarFigura(char texto[], casilla a[], casilla b[], char letra, char Letra);
void iniciarP(char texto[], _pcasilla a[], _pcasilla b[], char letra, char Letra);
void iniciarKQ(char texto[], casilla *a, casilla *b, char letra, char Letra);
```
## Figuras ## 
Estas funciones se usan para mover las piezas de una casilla del tablero a otra aunque dependiendo de la figura hay que tener en cuenta posibles prohibiciones en sus movimientos como puede ser que una pieza al moverla se encuentre con otra (siendo del mismo color), este bloqueada por otras (siendo del mismo color) o que la posición a la que se la quiera mover no este dentro de las posiciones permitidas de la cadena de caracteres.
```
void TORRE(char x[], casilla torre[], int turno, int disponible[]);
void CABALLO(char x[], casilla caballo[], int turno, int disponible[]);
void ALFIL(char x[], casilla alfil[], int turno, int disponible[]);
void PEON(char x[], _pcasilla peon[], int turno, int disponible[]);
void REINA(char x[], casilla *reina, int turno, int disponible[]);
void REY(char x[], casilla *rey, int turno, int disponible[]);
```
En el programa para mover una pieza a otra casilla hay que cambiar su posición en la cadena de caracteres siempre que las funciones restrictivas lo permitan y el propio movimiento de la figura. Para llevar a cabo esto se tiene en cuenta que los caracteres de la cadena van de izquierda a derecha y de arriba a abajo (el valor de su posicion), que todas las filas de la cadena contienen 33 caracteres, que para mover diagonalmente hacia arriba izquierda hay que restar -72 a la posicion anterior, que para mover diagonalmente hacia arriba derecha hay que restar -64 a la posición anterior, que para mover diagonalmente hacia abajo izquierda hay que sumar 64 a la posicion anterior, que para mover diagonalmente hacia abajo derecha hay que sumar 72 a la posicion anterior, que para mover hacia arriba hay que restar -68 a la posicion anterior y que para mover hacia abajo hay que sumar 68 a la posicion anterior.
Luego se usa la parte aux de las estructuras para no mover otras piezas que no han sufrido un incremento en su valor .x y para imprimir espacio la posición de .aux  en la cadena e imprimir en una figura la nueva posición de .x, por lo que en el programa se realiza una continua eliminación e impresión de las posiciones de la cadena.
## Restrictivas ## 
Son las funciones que impiden movimientos de las piezas
```
int huecos(int q, int w[]);
int bloqueo(int m, int n, int b, char texto[]);
int bloqueoC(int m, int n, char texto[]);
int bloqueoComerP(int m, int n, char texto[]);
```
  
