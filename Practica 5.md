## Laser Mapping

El objetivo de la práctica es crear un algoritmo de exploración y navegación para construir un mapa de una nave desconocida utilizando la odometría y el LIDAR.

<img width="1408" height="768" alt="imagen" src="https://github.com/user-attachments/assets/7d51da17-fe5e-44b6-8f03-86f0abdc4e60" />


El robot se desplaza por el suelo de los almacenes, detectando los obstáculos, reaccionando ante ellos, identifica las zonas libres y actualiza un mapa que representa la probabilidad de que cada posición esté ocupada.

Se convinan dos funcionalidades:

 - Construcción del mapa: utiliza las mediciones del LIDAR y la posición estimada del robot para actualizar una cuadrícula probabilística.

 - Exploración autónoma: controla el movimiento mediante una máquina de estados (avanzar, retroceder y girar) para evitar obstáculos.
   
**Idea:**

Se obtiene la posición y la orientación del robot con la odometría.

Se leen las medidas del LIDAR.

Se limpian las distancias para eliminar valores no válidos.

Se analiza el entorno para decidir el siguiente movimiento.

Se actualiza el mapa, pero solo si el robot se ha movido o girado lo suficiente.

**Implementación:**

*Bayes*

El mapa se construye como una rejilla de ocupación en la que cada celda almacena su log-odds, l = ln(p/(1−p)). La regla de Bayes se reduce a una suma. Esto es muy útil aquí, porque en cada actualización se procesan los rayos láser y cada rayo modifica cientos de celdas. Además, L = 0 equivale a prob = 0,5, es decir, a una celda desconocida, y por eso el mapa se inicializa con np.zeros: el robot parte sin ninguna información previa sobre el entorno.

Los pesos elegidos son 1.2 para ocupado y -0.4 para libre. Cada rayo atraviesa muchas celdas libres, pero solo su celda final se marca como ocupada, y únicamente si la distancia medida es menor que el rango máximo. Si ambos pesos fueran iguales, las celdas de una pared, que reciben una sola suma por rayo, se verían compensadas por los rayos que pasan cerca de ellas, y los obstáculos se difuminarían. Con una proporción 3:1, una detección de obstáculo equivale a tres observaciones de espacio libre. Así, los obstáculos reales se consolidan al verse varias veces desde distintas posiciones, mientras que una lectura errónea aislada pierde peso.

Los límites -5 y 5 para evitar una saturación y situaciones irreversibles.

*Lidar*

La función lecturas_lidar() recibe las 360 medidas crudas y devuelve una lista limpia. Si una medida es None, infinita o menor o igual que 0, se interpreta como "no hay obstáculo" y se sustituye por el alcance máximo. Las medidas mayores que el alcance máximo también se recortan a ese valor. Así se obtiene una lista de distancias fiable que se usa tanto para navegar como para construir el mapa.
También establezco distancias de seguridad para evitar que se estampe, el robot retroce durante unos ciclos y gira. 

Para controlar el movimiento, se dividen los valores del LIDAR en sectores según el ángulo:

- Frente: se usa distancia_minima, para reaccionar ante el obstáculo más cercano.
  
- Izquierda y derecha: se usa distancia_media para saber qué lado tiene más espacio libre.

Con obtener_distancias obtenemos los valores del sector pedido, distancia_minima y distancia_media calculan el mínimo y la media sobre esa lista.

*Mapa*

Se calcula la celda del robot en el mapa.

Para cada rayo (uno de cada dos), se obtiene su ángulo respecto al robot y se suma la orientación del robot para tener el ángulo absoluto en el mundo.

Conocidas la distancia y el ángulo absoluto, se calculan las coordenadas del extremo del rayo, que se pasan a píxeles. Así tenemos la celda inicial y la final de cada rayo.

Para saber qué celdas atraviesa, se usa una interpolación lineal entre la celda inicial y la final, generando las columnas y filas intermedias.

Todas las celdas del recorrido, menos la última, se consideran libres y se les suma PESO_LIBRE.

Se comprueba si el rayo ha detectado un obstáculo antes del alcance máximo 

  toca_obstaculo = distancia > 0.0 and distancia < RANGO_MAX_LASER

Si es así, la celda final se considera ocupada y se le suma PESO_OCUPADO. Si la distancia coincide con el alcance máximo, no se puede asegurar que haya un objeto. En ese caso solo se marcan como libres las celdas atravesadas y la celda final no se modifica.

*Exploración y navegación*

Además de construir el mapa, el robot se desplaza de forma segura evitando obstáculos. Para ello se usa una máquina de estados (paso_exploracion) que decide el comportamiento según el LIDAR y la odometría.

Tiene tres estados: AVANZAR, para el movimiento normal; RETROCEDER, para las maniobras de retroceso; y GIRAR, para cambiar de dirección. El robot pasa de uno a otro según la distancia a los obstáculos y su orientación actual.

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

Tiene tres estados: AVANZAR, para el movimiento normal; RETROCEDER, para las maniobras de retroceso; y GIRAR, para cambiar de dirección. El robot pasa de uno a otro según la distancia a los obstáculos y su orientación actual.

Estado AVANZAR

El robot mira continuamente la distancia mínima del frente. Si no hay obstáculos cerca, avanza a velocidad constante sin girar.

Si aparece un obstáculo a distancia moderada, compara las distancias medias de la izquierda y de la derecha y elige el lado con más espacio libre. Antes de girar pasa al estado de retroceso, para ganar margen y no chocar.

Si el obstáculo está muy cerca, hay riesgo alto de choque. El robot retrocede inmediatamente para alejarse y replantear la trayectoria.

Estado RETROCEDER

El robot va hacia atrás en línea recta, sin girar, durante TICKS_RETROCESO ciclos, controlados por un temporizador. Al terminar, calcula la orientación objetivo: un giro hacia la izquierda o la derecha según la decisión anterior. Después pasa al estado de giro.

Estado GIRAR

El robot se queda prácticamente en el mismo sitio y gira hasta la orientación objetivo. En cada ciclo calcula el error angular entre la orientación actual y la deseada. El giro termina cuando el error es menor de 5° o cuando se acaba el tiempo máximo (MAX_TICKS_GIRO). Después vuelve a AVANZAR.

Detección y recuperación de atascos

Cada cierto número de ciclos (TICKS_REVISAR_ATASCO) se compara la posición actual con una posición de referencia guardada con la odometría. Si el robot está en AVANZAR y ha recorrido menos de AVANCE_MIN_NO_ATASCADO, se entiende que está bloqueado por un obstáculo o por la forma del entorno. Entonces pasa a RETROCEDER, y se reinician la referencia y el contador. Es un método sencillo, basado solo en la odometría, pero eficaz para que el robot se libere sin ayuda externa.

<img width="1408" height="768" alt="imagen" src="https://github.com/user-attachments/assets/80f6d932-4e26-4dc8-abb2-343871c45cd2" />

**Nave pequeña**

*Low*

<img width="464" height="376" alt="Lowpequeño" src="https://github.com/user-attachments/assets/29929c4e-1b5c-4809-913f-fd1245ef7934" />



https://github.com/user-attachments/assets/53f4b89b-8637-4dd8-bd62-dbee7f63a5d2



*Medium*

<img width="485" height="292" alt="Mediumpequeño" src="https://github.com/user-attachments/assets/497cc5c4-d765-460f-ad2b-171cb1007833" />



https://github.com/user-attachments/assets/1394e3a8-f85a-4204-b510-68fe11fd4ec4



*High*

<img width="277" height="253" alt="Highpequeño" src="https://github.com/user-attachments/assets/4ccb0fd5-7359-4440-88d7-c8456e90ee0c" />



https://github.com/user-attachments/assets/a86d8e09-2816-4bba-b1f1-28e2d127f771



**Nave grande**

*Low*

<img width="591" height="319" alt="Lowgrande" src="https://github.com/user-attachments/assets/276e34d3-6038-4a29-a367-aa8e80034a55" />

*Medium*

<img width="1466" height="392" alt="Mediumgrande" src="https://github.com/user-attachments/assets/130e1081-c752-4295-a43b-876e259766dd" />

*High*

<img width="1037" height="399" alt="Highgrande" src="https://github.com/user-attachments/assets/213d03a4-d327-4e39-8eb9-ae644edfa698" />

Se puede observar que a mayor ruido, peor es la creación del mapa.

**Detalles:**

Normalizamos los ángulos para que los giros entre 180 y -180 sean los más optimos, es decir, que gire en el sentido más corto.

La exploración es reactiva y casi aleatoria (esquivar y girar). No hay condición de parada ni garantía de cubrir todo el almacén.

Antes de este algoritmo investigue otros como las fronteras. el problema era que en el momento que detectaba un obstáculo se quedaba dando vuektas sobre él. La navegación de corta césped tenía la limitación de una vez encontraba una pared volvía a hacer el mismo recorrido en sentido contrario. Por tanto, aunque  tuviésemos también un mapa donde guardaba lo que se había visitado o no, volvía a visitarlo todo.

Al final, elegí este porque al ser aleatorio puedes guardar la información de celdas ya obtenidas y condicionar el giro a otras zonas no visitadas. 
