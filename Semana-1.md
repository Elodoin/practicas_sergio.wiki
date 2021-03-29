# Semana 29 - 31 de Marzo
Para esta semana se pretende comenzar a estructurar el código de calculo de fases para cada punto de una isla. 

Como comentábamos la semana pasada, lo que queremos que desarrolles para estas prácticas es un programa que sea capaz de hacer mapas de los errores y sesgos de las localizaciones de terremotos con los descriptores estadísticos correspondientes. Por tanto, el primer paso, va a ser que con los programas del módulo _utils_ seas capaz de calcular las fases teóricas de los terremotos. 

En el Tema 5 del [PDF](https://github.com/Elodoin/practicas_sergio/blob/main/PDFs/ApuntesSismolog_a.pdf). Se nombran las fases de un terremoto. Normalmente, para los terremotos que se suelen dar en Canarias, encontramos una fase P (longitudinal) y una fase S (transversal), que con un [modelo de tierra](https://github.com/Elodoin/practicas_sergio/blob/main/utils_sergio/canary.prm) dado, se puede obtener las localizaciones de los terremotos (si quieres entrar más en profundidad, el Tema 10.1 explica el sistema de ecuaciones que se resuelve). 

Por tanto, para nuestro problema lo primero que harás será obtener los tiempos de llegada desde un punto del espacio (longitud, latitud, profundidad), con el [modelo de tierra](https://github.com/Elodoin/practicas_sergio/blob/main/utils_sergio/canary.prm) hasta cada una de nuestras estaciones. Para ello tendrás que utilizar las funciones de _tempos_ y _distance_ del archivo [utils_tempos.py](https://github.com/Elodoin/practicas_sergio/blob/main/utils_sergio/utils_tempos.py). El programa _tempos_ calcula los tiempos teóricos para la onda P. 

***

## Las tareas a realizar son las siguientes: 
1. Terminar de leer los temas propuestos
2. Funcionalizar el programa de los plots y hacer una pull request
3. Abrir una branch nueva para la funcion de calculo de tiempos de llegada. Puedes poner esa función en el mismo fichero de utils_tempos si te es más cómodo 

***



### Notas
En el fichero del [modelo de tierra](https://github.com/Elodoin/practicas_sergio/blob/main/utils_sergio/canary.prm) las tres primeras columnas son de control, la cuarta son las velocidades, la quinta son las profundidades de las capas y la quinta es la relación (R) entre Vp y Vs, es decir: Vp = R * Vs. Por tanto, conociendo este ratio y sabiendo que las dos ondas tienen el mismo recorrido, puedes obtener el tiempo teórico que tarda la onda S en llegar a una estación desde un punto dado, conociendo el tiempo de la onda P: Tp = R * Ts



