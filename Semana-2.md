# Semana 5 - 9 de Abril 

Vistos los avances de la semana pasada, esta semana se deben realizar las siguientes tareas: 

## 1. Refactorización del script lectura-estaciones.py 
Este código tenía dos errores: A la hora de introducir las latitudes y las longitudes de las estaciones,se estaban introduciendo invertidas, es decir, donde iba la latitud se estaba introduciendo la longitud y viceversa. El segundo error estaba asociado a que la altura de las estaciones se estaba introduciendo en metros y la unidad debía ser en Km. _Se deben leer las descripciones y la estructura de las funciones que se utilizan para poder entender qué se está haciendo_

La función _distancia_ y la función _tiempo_ iteran sobre las k-estaciones que se van a utilizar, por tanto, con una refactorización (reestructuración) de las funciones, se puede realizar este bucle sobre las estaciones una sola vez y ahorrar tiempo de cálculo.

La estructura está bien pensada, la duda que me surge es si no generará complicaciones a la hora de calcular las localizaciones. Como se comenta en el Tema 5 del [PDF](https://github.com/Elodoin/practicas_sergio/blob/main/PDFs/ApuntesSismolog_a.pdf), para localizar un terremoto necesitamos la posición de las estaciones, y los tiempos de llegada. Para realizar los mapas, vamos a calcular la localización de cada punto en función de los tiempos teóricos que obtienes (variables: OndaP y OndaS).

Cuando obtengamos las localizaciones teóricas, las vamos a comparar con las coordenadas espaciales que corresponden a cada punto del mallado y así poder establecer un error. Por tanto, vas a tener que poder identificar a qué punto del espacio y a qué estación corresponde cada fase calculada. 

## 2. Selección de estaciones 
Añadir al script una función que seleccione las estaciones que están funcionando en un determinado momento. Si te fijas, en el fichero de estaciones todas tienen un momento de inicio y uno de final. El programa debe permitir seleccionar qué estaciones se quieren escoger y en qué fecha.

## 3. Resumen semanal
Te voy a solicitar que me hagas un resumen escrito los viernes explicando qué has desarrollado / aprendido durante la semana y, en la medida de lo posible, lo referencies al código. Esto me va a servir también para saber si estás entendiendo lo que estamos haciendo además de saber en qué punto estás en cada momento y, te servirá a ti como recopliación para la memoria de prácticas 
