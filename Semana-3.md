# Semana 12 - 16 de abril

Esta semana vamos a empezar a utilizar el programa de localización de [Hypoellipse](https://pubs.usgs.gov/of/1999/ofr-99-0023/). Este programa hace la inversión de la matriz A<sub>i,j</sub> (10.3 de los [apuntes](https://github.com/Elodoin/practicas_sergio/blob/main/PDFs/ApuntesSismolog_a.pdf)) haciendo un mínimos cuadrados sobre los observables X, que en nuestro caso son las ondas P y ondas S teóricas <sup>1</sup>.

Para poder localizar, tendremos que realizar las siguientes tareas: 


## 1. Terminar el selector de estaciones
Como te comentaba la [semana pasada](https://github.com/Elodoin/practicas_sergio/wiki/Semana-2), el programa de carga del fichero de estaciones debe permitir escoger una fecha y qué estaciones queremos usar. Introduce un comentario al comienzo del código comentando las variables que introduces "In: " y el "Out: " que da el programa. 

## 2. Hacer Merge de las Branch que tienes abiertas
Actualmente, tienes 2 branchs abiertas [calculo_tempos_2.0](https://github.com/Elodoin/practicas_sergio/tree/calculo_tempos_2.0) y [calculo_tempos](https://github.com/Elodoin/practicas_sergio/tree/calculo-tempos). Cuando el script de lectura de estaciones esté finalizado, actualiza la branch y haz un merge de calculo_tempos_2.0 al main y elimina la branch calculo_tempos.  

## 3. Probar hypoellipse
En [Utils_hypoellipse.py](https://github.com/Elodoin/practicas_sergio/blob/calculo_tempos_2.0/utils_sergio/utils_hypoellipse.py) hay varias funciones que nos serán de utilidad. En principio utilizaremos "hypoellipse_format" e "hypoellipse_locator". Debes, para un punto dado, concatenar los string de salida del programa con un "\n" en una sola variable y pasarla como variable de entrada a "hypoellipse_locator". Fijate que la ruta, "hypoellipse_route", sea la correcta donde tienes almacenado este programa. Al ejecutar el script tal y como está generará varios ficheros con el nombre que tenga adjudicada la variable "name_file". 

Prueba a intentar ejecutar el código para las coordenadas del Teide, usando las estaciones de Tenerife para la fecha 01/01/2021 y ver si se ejecuta correctamente y qué resultados dan los ficheros name_file + ".out", namefile + ".sum" y name_file + ".arc"



<sup>1</sup> Uso indistintamente el Fases y Ondas, pero en general me refiero a lo mismo. 