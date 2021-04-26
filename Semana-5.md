# 26 - 30 de Abril

**_Nota importante sobre hypoellipse: _**
Las estaciones que se van a usar se deben poner en orden alfabético, si no hypoellipse no las usa para localizar. (Es una basura, lo sé)


## 1. Cálculo de errores en cada coordenada.
Como te comentaba la semana pasada, y el principal objetivo de esta práctica, vas a empezar con el cálculo de errores. La metodología que vas a seguir va a ser, para las estaciones de la isla de Tenerife vas a calcular los tiempos teóricos de cada punto del mallado y vas a comparar las localizaciones del mallado con las obtenidas con hypoellipse. 

En primera aproximación, vamos a calcular el error en cada una de las coordenadas para un punto dado de la siguiente manera:

error_longitud = (lon_teórica-lon_hypoellipse)*cos(lat_teórica)*111
error_latitud = (lat_teórica-lat_hypoellipse)*111
error_profundidad = prof_teórica-prof_hypoellipse.


## 2. Representación del error para cada profundidad
Una vez obtengas los errores para cada punto del mallado. Vas a representar para cada coordenada, un mapa en el que se represente con una escala de colores el error cometido. Para ello harás un panel de 3 subplots en los que en cada subplot se represente el error en cada coordenada.

Una vez tengas eso, haz que el programa te genere las gráficas en función de la profundidad. Es decir, para cada capa de profundidad, te represente en el mismo panel los 3 subplots de los errores en coordenadas.


## 3. Lectura de residuos de las fases:
Si te da tiempo, como te comentaba al principio de las prácticas, una de las cosas que vamos a hacer es, jugar con los residuos de las fases. Estos residuos se muestran en los ficheros.out debajo de la cabecera

"  stn c pha remk p p-sec s-sec resid  std-er   dist  azm ain    tc c vthk  ttob-ttcal-dlay-edly=resid rmk stn pha sources"

Extrae los valores de los residuos, estos van a estar en el mismo orden en el que metes las estaciones. Si llegas hasta aquí me comentas y te amplio lo que se va a ir haciendo

