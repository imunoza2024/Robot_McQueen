## Montecarlo Laser Localitation

El objetivo de la práctica es programar un robot con láser y odometría para que se autolocalice conociendo el mapa. Para ello se implementa la localización de Monte Carlo adaptativa (AMCL), 
basada en una población dinámica de partículas. 

Cada partícula representa una hipótesis de dónde puede estar el robot y tiene posición, orientación y peso.

<img width="1344" height="756" alt="imagen" src="https://github.com/user-attachments/assets/33dc5510-133b-4df8-bdde-7080cfc853d3" />

El robot no conoce su posición con certeza, así que en lugar de guardar un único valor guarda una distribución de probabilidad sobre todas las poses posibles. 

+  Un modelo probabilístico de observación láser que compare la lectura real con la teórica desde cada partícula.
  
+  Un modelo probabilístico de movimiento basado en el movimiento incremental medido con la odometría.

+  El algoritmo de la ruleta para generar las poblaciones sucesivas.
  
+  El reinicio de la población en posiciones aleatorias cuando degenere.
  
+  Un número de partículas adaptativo: menor cuando el robot está bien localizado y mayor cuando está perdido.
  
+  La entrega y visualización de la pose estimada en cada iteración.

El robot no conoce su posición con certeza, así que en lugar de guardar un único valor guarda una distribución de probabilidad sobre todas las poses posibles.

• Modelo de movimiento probabilístico: el movimiento real nunca es exacto por el ruido, por eso se describe con una función de probabilidad. La distribución se desplaza lo que el robot se ha movido, pero se ensancha para reflejar la incertidumbre.

• Modelo de observación sensorial: da la probabilidad de obtener la lectura actual del sensor si el robot estuviera en cada posible pose.

• Fusión: se acumula la información de cada instante. En cada observación unos modos de la distribución suben y otros bajan, hasta que la probabilidad se concentra en un único modo: la posición del robot.

  
**Filtro de Montecarlo**

Cada partícula es un estado posible con un peso asociado.

-  Inicializar las partículas repartidas uniformemente, con pesos iguales.
  
-  Repetir: mover el robot y leer el sensor; actualizar la posición de cada partícula con el movimiento; asignar a cada partícula un peso según la probabilidad de la lectura del sensor desde su posición.
  
- Crear una nueva colección de partículas muestreando con reemplazo la colección actual, en función de los pesos.
  
- La nueva colección pasa a ser la población actual.
  
Después de varias iteraciones las partículas se agrupan en las zonas más probables, hasta converger en una sola, que corresponde a la posición del robot.

Como es adaptativo, el  número de partículas no es fijo. Con el robot bien localizado la nube es compacta y bastan pocas partículas; cuando está perdido hacen falta muchas para cubrir todo el mapa. 
Además se introducen partículas aleatorias y se reinicia la población cuando degenera

**Implementación**

Lee odometría y láser juntos, para que ambos correspondan al mismo momento.

Calcula distancia y giros respecto a la última actualización.

El filtro solo se actualiza si el robot se ha movido. Con el robot quieto, cada lectura repetiría la misma información y el filtro la contaría como evidencia nueva.

Cada partícula se mueve con mover_particula.

calcular_peso calcula el peso de cada partícula con el láser.  Se calcula el peso medio w_medio y su versión suavizada.

Se calcula la pose estimada con las partículas ponderadas.

Degeneración y adaptación.

Remuestreo con la ruleta.

Se muestran las partículas y la pose estimada, y se regula la frecuencia.

El robot avanza si el láser frontal detecta algo a menos de 0.8 m, se para y gira. Moviéndose ve paredes distintas y descarta los lugares que solo se parecían al principio.

**Código explicado**

Se leen los datos y se carga el mapa. El mapa es una tabla de 1012x1012 con blanco (1) es zona libre y negro (0) es pared u obstáculo.

Se crea una clase para la partícula donde guardamos la posición y el peso. Es la hipótesis: «creo que el robot está aquí, mirando hacia allá, y creo en esto con este peso».

Genera n partículas con x, y y theta aleatorios dentro de los límites del mapa, y solo las acepta si is_free es verdadero (no se colocan dentro de paredes). Todas reciben peso 1/n. 

La odometría entrega la pose acumulada desde la posición inicial. Por eso en cada actualización se calcula el movimiento incremental entre la lectura anterior y la actual.

    distancia     = raíz((x1-x0)² + (y1-y0)²)
    giro_inicial  = atan2(y1-y0, x1-x0) - yaw0
    giro_final    = (yaw1 - yaw0) - giro_inicial

La idea es girar, avanzar, girar con el robot y replicar lo mismo sobre las partículas. A cada uno se le suma ruido gaussiano (random.gauss) con desviaciones de 0.02 rad, 0.01 m y 0.02 rad. 
Este ruido es la parte probabilística del modelo de movimiento: la nube se ensancha un poco al moverse, igual que la incertidumbre real, y cada partícula explora una variante ligeramente distinta. 
Si la distancia es menor de 1 cm, giro1 se pone a 0, porque atan2 daría valores sin sentido con un desplazamiento casi nulo.

Para cada partícula te preguntas, si el robot estuviera aquí, ¿qué mediría el láser?, y se compara con lo que mide de verdad.
  
  +  Láser teórico: desde cada partícula se lanza un rayo imaginario por cada ángulo de RAYOS, avanzando de PASO_RAYO en PASO_RAYO hasta llegar a un píxel negro (pared) o al alcance máximo. La distancia recorrida es la medida teórica.
  
  +  Láser real: se toman de laser.values los mismos índices y se recortan a MAX_RANGO. El índice i corresponde al ángulo i - 90 grados respecto al frente del robot.
  
  +  Probabilidad de cada rayo: con el error = real - teórico
 
  +  Fusión de rayos: se consideran independientes, así que sus probabilidades se multiplican. Una partícula solo tiene peso alto si encaja en casi todos los rayos.

La función devuelve un peso por partícula sin normalizar.

Para estimar, se coge la partícula con más peso y se calcula la media ponderada por peso de las partículas que están a menos de 1 m de ella. Se calcula antes de remuestrear, mientras los pesos aún tienen información. 

En el remuestreo, cada partícula ocupa un trozo de la ruleta proporcional a su peso, se gira n veces y cada vez se copia la partícula elegida. Las copias reciben un ruido pequeño para que no sean idénticas y vuelven a peso 1/n. Asi obtenemos muchas copias de las partículas buenas y casi ninguna de las malas.

Se usa el peso medio w_medio de las partículas antes de normalizar. Si las partículas encajan con el láser, el valor es alto; si nada encaja, es bajo. Las partículas aleatorias actúan como exploradoras: si una cae cerca de la pose real, en la iteración siguiente tendrá un peso enorme y la ruleta la copiará muchas veces. 

[Localizacion.webm](https://github.com/user-attachments/assets/3a67e093-9fba-4dd4-8a44-dbd614d66373)



  

  
