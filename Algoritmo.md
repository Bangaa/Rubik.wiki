# ALGORITMO

El algoritmo de encriptación es un algoritmo de sustitución polialfabético y de permutación. La
sustitución a realizar depende de la clave, del contenido del mensaje y del largo del mensaje a
encriptar. La clave es de 26 carácteres de largo (letras desde la 'a' a la 'z). Técnicamente existen
26! claves diferentes, que son todas las posibles combinaciónes del alfabeto, pero no es necesario
dar los 26 carácteres de la clave sino que basta con dar una palabra sin letras repetidas y el orden
del resto del alfabeto se deduce con las letras que falten, ejemplo: Dijkstra, Pedro, etc.

## FUNCIONAMIENTO

La tabla base que usé para el funcionamiento (Figura 2-1 a/b) se genera asignándole a cada
carácter del alfabeto elegido un número en base al código Gray. Este número se usa en pasos
posteriores en las operaciones de sustitución de carácteres.

![image](https://user-images.githubusercontent.com/9372815/165863770-0cada046-cc23-4a19-a1c3-57029198e187.png)

La encriptación se hace a nivel de bits mediante la operación XOR (OR exclusivo) entre varios
carácteres del mensaje como se explica a continuación.

1. Primero se genera una matriz cuadrada con los carácteres del mensaje que se quiere encriptar.
Para esto se calcula la raíz cuadrada del largo del mensaje, se rellena la matriz con los
carácteres del mensaje más la cantidad de carácteres espacio necesarios para completar la
matriz (Figura 2-2).
2. Se empieza por i = 0
3. Como cada carácter del alfabeto tiene asignado un número, se puede operar a nivel de bits
con otros carácteres del alfabeto. Lo que se hace en este paso es calcular el XOR por
columnas generando una nueva fila con nuevos carácteres.
4. Reemplazar la fila i de la matriz por la nueva fila generada (Figura 2-3)
5. Trasponer la matriz y hacer i = i + 1.
6. Volver al paso 2 hasta reemplazar todas las filas de la matriz.
7. Generar el texto cifrado uniendo las filas de la matriz (Figura 2-4)

Ejemplo de entrada (azul), su correspondiente matriz (verde) y su representacion
según sus lugares en la tabla (naranjo):

![image](https://user-images.githubusercontent.com/9372815/165863960-098c9d16-5ad3-4b61-a17c-d21ee8b529ab.png)

Iteraciones sobre las filas de la matriz ocupando la clave 'qwertyuiop'. Son 4
iteraciones porque la matriz tiene 4 filas:

![image](https://user-images.githubusercontent.com/9372815/165863977-b051f610-2508-4c33-94d6-08401c70421b.png)

Salida del ejemplo. Se muestra la matriz resultante (verde) y su correspondiente
texto (calipso):

![image](https://user-images.githubusercontent.com/9372815/165864170-92607c87-836d-4f3b-bdbd-c9c9556d8817.png)

El algoritmo tiene orden <span style="font-family:monospace;">O(log(n)<sup>2</sup>)</span> donde *n* es el largo del texto a cifrar. Se puede implementar
de forma paralela lo que puede reducir su costo de computación.

Una ligera desventaja es que en el peor de los casos se deben agregar <span>2&radic;n</span> nuevos carácteres
a la matriz para hacerla cuadrada.