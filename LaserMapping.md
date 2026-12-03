## Laser Mapping

El objetivo de la práctica es crear un algoritmo de exploración y navegación para construir un mapa de una nave desconocida utilizando Odom y el LIDAR.

El robot se desplaza por el suelo de los almacenes, detectando los obstáculos, reaccionando ante ellos, identifica las zonas libres y actualiza un mapa que representa la probabilidad de que cada posición esté ocupada.

Se convinan dos funcionalidades:

 - Construcción del mapa: utiliza las mediciones del LIDAR y la posición estimada del robot para actualizar una cuadrícula probabilística.

 - Exploración autónoma: controla el movimiento del robot mediante una máquina de estados que permite avanzar, retroceder y girar para evitar obstáculos.

Idea:

 - Se obtiene la posición y orientación del robot mediante la odometría.

 - Se leen las mediciones del LIDAR.

 - Se procesan las distancias para eliminar valores no válidos.

 - Se analiza el entorno para decidir el siguiente movimiento.

 - Se actualiza el mapa cuando el robot se ha desplazado o girado un mínimo.

 - Se crea el mapa de probabilidades.

Implementación:

El mapa se construye como una rejilla de ocupación en la que cada celda almacena su log-odds, l = ln(p/(1−p)). Con esta representación, la regla de Bayes para integrar una nueva medición se reduce a una suma, lo que resulta muy adecuado en este proyecto, donde en cada actualización se procesan decenas de rayos láser y cada rayo modifica cientos de celdas. Además, l = 0 equivale a p = 0,5, es decir, a una celda desconocida, y por eso el mapa se inicializa con np.zeros: el robot parte sin ninguna información previa sobre el entorno.

Los pesos elegidos (+1,2 para ocupado y −0,4 para libre) reflejan la asimetría del propio sensor. Cada rayo atraviesa muchas celdas libres, pero solo su celda final se marca como ocupada, y únicamente si la distancia medida es menor que el rango máximo (RANGO_MAX_LASER). Si ambos pesos fueran iguales, las celdas de una pared, que reciben una sola suma por rayo, se verían compensadas por los rayos que pasan cerca de ellas, y los obstáculos se difuminarían. Con una proporción 3:1, una detección de obstáculo equivale a tres observaciones de espacio libre, de modo que los obstáculos reales se consolidan al ser vistos repetidamente desde distintas posiciones, mientras que una lectura espuria aislada pierde peso frente a las lecturas coherentes. En términos de probabilidad, una sola detección lleva la celda a ≈0,77 y una sola observación libre a ≈0,40: ningún dato aislado da certeza, y esta se obtiene por acumulación.

Los límites ±5,0 (p ≈ 0,993 y 0,007) evitan que las celdas se saturen de forma irreversible. Con un paso libre de −0,4, una celda saturada como ocupada necesita unas 13 observaciones libres para volver a la incertidumbre (5/0,4 ≈ 12,5), en lugar de cientos. Esto da margen para corregir errores acumulados de odometría o cambios en el entorno, y el np.clip tras cada actualización mantiene los valores acotados en float32.

Estas decisiones teóricas se complementan con dos decisiones de implementación. Primero, solo se actualiza el mapa cuando el robot se ha desplazado más de DIST_MIN_MOVIMIENTO o ha girado más de ANGULO_MIN_GIRO. El modelo bayesiano asume que las mediciones son independientes; si el robot está parado y se integra la misma lectura una y otra vez, se cuenta la misma información varias veces y las celdas se saturan con una confianza injustificada. Segundo, usar un rayo de cada dos reduce el coste computacional con poca pérdida de información, porque rayos contiguos recorren celdas casi idénticas.

El mapa es una matriz de celdas, su valor 0 es la probabilidad de ocupación del 50%, incertidumbre. El mapa utiliza valores probabilísticos que permiten acumular información procedente de diferentes mediciones.

También establezco distancias de seguridad para evitar que se estampe, el robot retroce durante unos ciclos y gira 

Si el robot se "atasca", es decir esta en el estado de avanzar pero en un tiempo no recorre distancia, se inicia una maniobra de recuperación

Se transforman las coordenadas, nos aseguramos que estén dentro de los parámetros tanto las del robot como los datos del LIDAR. De esta forma, se obtiene una lista de distancias que puede utilizarse posteriormente tanto para la navegación como para la construcción del mapa. Supone que una lectura inválida se interpreta como ausencia de obstáculo hasta el alcance máximo.

Para controlar el movimiento del robot, se dividen los valores del LIDAR en sectores. Se utiliza para detectar obstáculos situados delante del robot. Se calcula la distancia mínima del sector para reaccionar ante el obstáculo más cercano
Se utiliza para detectar obstáculos situados delante del robot. Se calcula la distancia mínima del sector para reaccionar ante el obstáculo más cercano

Conocida la distancia medida por el sensor y el ángulo absoluto, se calculan las coordenadas del extremo del rayo. Estas coordenadas se transforman a píxeles, así la posición inicial y final de cada rayo dentro de la matriz.

Para determinar qué celdas atraviesa cada medición, se utiliza una interpolación lineal. Posteriormente, se generan las coordenadas intermedias de las columnas y filas.

Esto permite obtener una aproximación discreta de la trayectoria del rayo dentro del mapa.

El programa también comprueba si el rayo ha detectado un obstáculo antes de alcanzar la distancia máxima:

    hits_obstacle = distance > 0.0 and distance < MAX_LASER_RANGE

Si se detecta un obstáculo, la celda final del rayo se considera ocupada.

Esta operación aumenta la probabilidad de ocupación de la celda correspondiente.

En cambio, si la distancia coincide con el alcance máximo del sensor, no se marca la celda final como ocupada. En ese caso, solamente se considera libre el recorrido del rayo.

Después, se aplica la saturación, la cual evita que la acumulación de evidencias produzca valores excesivamente grandes o pequeños
Cuando la distancia medida es menor que el alcance máximo del sensor, la celda donde finaliza el rayo se considera ocupada, aumentando así la probabilidad de que exista un obstáculo en esa posición. Por el contrario, si la distancia coincide con el alcance máximo del sensor, no se puede asegurar la presencia de un objeto. En ese caso, únicamente se actualizan como libres las celdas atravesadas por el rayo, dejando sin modificar la celda final. De esta forma, el mapa refleja de manera más precisa la información proporcionada por el sensor.

Sistema de exploración y navegación autónoma

Además de construir el mapa del entorno, se ha implementado un sistema de navegación autónoma que permite al robot desplazarse de forma segura evitando obstáculos. Para ello, se desarrolló una máquina de estados encargada de gestionar el comportamiento del robot en función de la información proporcionada por el sensor LIDAR y por la odometría.

El sistema se organiza en tres estados principales: FORWARD, utilizado para el avance normal; BACK, encargado de realizar maniobras de retroceso; y TURN, destinado a efectuar cambios de dirección. La transición entre estos estados se realiza dinámicamente según la distancia a los obstáculos detectados y la orientación actual del robot.

Estado FORWARD

Durante el estado de avance, el robot supervisa continuamente la distancia existente en la zona frontal. Si no se detectan obstáculos próximos, continúa desplazándose hacia delante con una velocidad lineal constante y sin aplicar velocidad angular.

Cuando aparece un obstáculo a una distancia moderada, el sistema analiza el espacio disponible a ambos lados del robot. Comparando las distancias medias medidas en la parte izquierda y derecha, selecciona la dirección que ofrece una mayor zona libre para realizar una maniobra evasiva. Antes de iniciar el giro, el robot pasa temporalmente al estado de retroceso con el fin de aumentar el margen de maniobra y reducir el riesgo de impacto.

Si el obstáculo se encuentra muy próximo, el sistema considera que existe un elevado riesgo de colisión. En esta situación, el robot inicia inmediatamente una maniobra de retroceso para alejarse del obstáculo antes de replantear la trayectoria.

Estado BACK

En el estado de retroceso, el robot se desplaza hacia atrás manteniendo una trayectoria recta, sin realizar ningún movimiento de giro. Esta maniobra se ejecuta durante un tiempo determinado mediante un temporizador interno que controla la duración de la acción.

Una vez finalizado el retroceso, el sistema calcula una nueva orientación objetivo para el robot. Dicha orientación corresponde a un giro aproximado de noventa grados respecto a la dirección actual, pudiendo realizarse tanto hacia la izquierda como hacia la derecha según la decisión tomada previamente. Con ello se busca orientar el robot hacia una zona potencialmente más despejada del entorno.

Estado TURN

Tras completar el retroceso, el robot entra en el estado de giro. En esta fase permanece prácticamente en la misma posición mientras modifica su orientación hasta alcanzar la dirección objetivo calculada anteriormente.

El sistema evalúa continuamente el error angular entre la orientación actual y la deseada. Mientras exista una diferencia significativa, el robot continúa girando en el sentido seleccionado. El proceso finaliza cuando la orientación alcanzada es suficientemente próxima a la deseada o cuando se alcanza el tiempo máximo permitido para la maniobra. Una vez completado el giro, el robot vuelve al estado de avance para continuar con la exploración del entorno.

Detección y recuperación de atascos

Además de evitar obstáculos, el sistema incorpora un mecanismo de detección de atascos destinado a identificar situaciones en las que el robot no logra avanzar correctamente. Para ello, se almacena periódicamente una posición de referencia obtenida mediante la odometría y se compara con la posición actual tras un determinado número de ciclos de ejecución.

Si durante ese intervalo el desplazamiento realizado es demasiado pequeño y el robot se encuentra en fase de avance, se interpreta que puede haberse quedado bloqueado por algún obstáculo o por la propia geometría del entorno. Ante esta situación, el sistema activa automáticamente una maniobra de recuperación.

La estrategia consiste en cambiar al estado de retroceso y reiniciar los temporizadores y referencias de posición. Gracias a este procedimiento, el robot puede intentar liberarse de zonas problemáticas y continuar la exploración sin necesidad de intervención externa. Aunque se trata de un método sencillo basado únicamente en la información de odometría, resulta eficaz para incrementar la robustez y autonomía del sistema de navegación.

Detalles: 

Normalizamos los ángulos para que los giros entre 180 y -180 sean los más optimos, es decir, que gire en el sentido más corto.

Videos y fotos

Videos de pruebas con otros algoritmos
