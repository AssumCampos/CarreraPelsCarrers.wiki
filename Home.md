# Carrera pels carrers!

![image](https://user-images.githubusercontent.com/115658790/198892978-b0061b94-3b78-493b-bcef-dc1b1e6ceadc.png)

## Género
Carrera Pels Carrers es un videojuego de arcade en tercera persona con partidas
rápidas de una duración aproximada de 5 minutos. Es un juego basado en la
repetición para conseguir batir los tiempos de los mejores corredores o competir con
los tiempos de amigos y amigas.

Además, tiene el componente del género de carreras/simulación ya que transcurre
por las calles de la ciudad de València.

## Sinopsis
La nave espacial de nuestro alienígena se ha roto y se ha quedado sin energía
suficiente para continuar su viaje. Es así como nuestro amable compañero cae en
València.

Para poder volver, tendrá que recorrer diferentes lugares característicos valencianos
para recoger la energía que se ha esparcido por todo el mapa. ¿Podrás ser el más
rápido recogiendo la energía y volviendo a la nave? Al recoger tres basuras de la
calle, además de dejar la ciudad más limpia, podrás correr más rápido durante un
tiempo. ¡Aprovéchalo para quedar el primero!

## Objetivo
El objetivo de nuestro juego es recoger la energía suficiente para poder despegar y
volver con tu nave lo antes posible. El número de energía necesaria para hacer
despegar la nave dependerá del tamaño del mapa. Nuestro protagonista no podrá
acceder a su nave hasta que no recoja mínimo este número de energías. Además,
deberá tener cuidado con los rosales que los humanos plantaron en la ciudad para
mejorar el aire; si los pisa irá más lento.

Como misión complementaria, el jugador puede completar a lo largo de las carreras
algunos logros opcionales tales como: recoger 100 basuras, visitar 3 puntos
emblemáticos en una misma carrera, quedar entre los 10 mejores tiempos, etc. Los
logros se pueden consultar desde el menú principal.

## Mecánicas jugables
Para lograr el objetivo del juego, se deben tener en cuenta distintas mecánicas que
permitirán al jugador completar la carrera con éxito.

Primero, es posible recoger basura repartida por las calles. Al recoger suficientes
basuras, se puede activar un buff que duplica nuestra velocidad durante un tiempo
de diez segundos.

Por otro lado, independientemente de si tenemos la velocidad mejorada activada o
no, pisar rosales se penalizará con reducir la velocidad del jugador a la mitad
mientras este continúe encima de ellos.

Estos interactuables que se encuentran por las carreteras son importantes a la hora
de llegar a los puntos turísticos donde se consigue la energía de la nave. El número
de energía necesaria para poder permitir el acceso a la nave es de dos, tres y cuatro
para el mapa pequeño, mediano y grande respectivamente.

## Controles
El jugador se puede mover utilizando las teclas WASD y girar la cámara moviendo el
ratón.

Para usar el poder de supervelocidad⚡ una vez se tiene cargado, se debe hacer click
con el botón izquierdo del ratón.

Para ayudar al jugador para encontrar los puntos de energía, se puede apoyar en el
minimapa arriba a la derecha. Se puede alejar y abarcar más espacio del minimapa
si se mantiene pulsado el botón TAB.

Para realizar una pausa a mitad de carrera, se podrá pulsar tanto la tecla ESC como
la tecla P. Dentro de pausa hay varias opciones que se pueden consultar tales como
las descripciones de los logros, las opciones de sonido y visuales, etc.

## Relación con los ODS
Nuestro juego se ambienta en València, una metrópolis que cada vez intenta tener
una ciudad y comunidad más sostenible. Conformamos una alianza entre todos los
universos para obtener el superpoder que cualquier ciudadano y ciudadana tiene
que es cuidar del medioambiente. Obteniendo así una acción por el clima de manera
indirecta y conseguir una coalición entre todos los ecosistemas terrestres. Además,
cuando nuestro personaje pisa vegetación, que ayuda a mejorar el aire de nuestra
ciudad, recibe un retraso en sus movimientos para así concienciar sobre la
importancia de la vegetación en nuestro ecosistema. Si un extraterrestre es capaz de 
aliarse con los humanos para hacer de la ciudad un lugar más sostenible y más 
favorable para el clima, ¿cómo no vamos a ser capaces de aliarnos entre nosotros
para conseguirlo?

Así pues, Carrera pels carrers se compromete con los Objetivos de Desarrollo
Sostenible número:
11. Lograr que las ciudades sean más inclusivas, seguras, resilientes y sostenibles.
13. Adoptar medidas urgentes para combatir el cambio climático y sus efectos.
15. Gestionar sosteniblemente los bosques, luchar contra la desertificación, detener
e invertir la degradación de las tierras, detener la pérdida de biodiversidad.
17. Revitalizar la Alianza Mundial para el Desarrollo Sostenible.

## Apartado técnico
El videojuego se ha desarrollado utilizando Unity y con el lenguaje de programación
C#.

Carrera Pels Carrers consta de tres mapas diferentes en función del tamaño que se
desee. Dichos mapas se han realizado mediante un script(generateMap.cs) que
utiliza parcelas cuadradas prefabricadas y las distribuye según unos patrones
establecidos. Las parcelas pueden tener dos, tres o cuatro salidas en los puntos
cardinales para formar esquinas, aristas o caras en cada caso. Además, hay
parcelas específicas que tienen los monumentos a visitar que han sido creadas a
partir de las existentes y colocadas en sitios específicos del mapa una vez ya creada
la base porque este script se ejecuta desde el editor de Unity. El resultado se ha
conseguido es el de una ciudad conectada al completo y donde es fácil orientarse
con el apoyo del minimapa y que a la vez, no deja sensación de repetición de las
calles.

Para realizar la distribución de las basuras y los rosales por todo el mapa se han
utilizado los scripts GenerateTrash.cs y GenerateRosales.cs. Todos están
distribuidos en la parte del mapa correspondiente a las carreteras. Para conseguir
esto, el script utiliza Physics.Raycast. Primero se crea un vector con posiciones en X
y Z aleatorias en el rango (0, tamMapa) y con un valor de 30 en la coordenada Y. El
Raycast se lanza en dirección down (0,-1,0) y consulta las layers Floor y
FloorDecoration. La primera para detectar que ha impactado en carretera y que se
puede generar y la segunda se utiliza para detectar que no ha colisionado con nada
de lo que hay en la propia carretera como, por ejemplo, semáforos o coches.
Además, en GenerateRosales.cs, se lanzan 4 Raycast más desde las 4 esquinas del
collider para no dar pie a rosales generados con un trozo debajo de un coche.
