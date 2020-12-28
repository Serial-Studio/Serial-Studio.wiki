Los widgets permiten visualizar la información proveniente del dispositivo serial de manera rápida y conveniente. En la sección del [protocolo de comunicación](https://github.com/Serial-Studio/Serial-Studio/wiki/Protocolo-de-Comunicación) se explica como instruir a Serial Studio a generar widgets.

## Acelerómetro

El widget del *acelerómetro* calcula el promedio de las fuerzas G en cada eje y los muestra en un indicador similar al que se encuentra en la mayoría de las aeronaves.

Significado de cada manecilla:

- **Rojo** valor máximo registrado
- **Azul** valor mínimo registrado
- **Amarillo** último valor registrado

Para crear este widget, es necesario tener el siguiente sintaxis en el **grupo** con los datos del acelerómetro:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/g-meter.png?raw=true" width="200px" align="left">

```
{
   "t":"Acelerómetro",                    # Título del grupo
   "w":"accelerometer",                   # Tipo del widget para este grupo
   "d":[                                  # Arreglo de datos del grupo
      {
         "t":"Eje X",                     # Título del primer dato
         "v":"%valor_actual_eje_x%",      # Valor del primer dato
         "w":"x"                          # Especificar que este dato corresponde al eje x
      },
      {
         "t":"Eje Y",                     # Título del segundo dato
         "v":"%valor_actual_eje_y%",      # Valor del segundo dato
         "w":"y"                          # Especificar que este dato corresponde al eje y
      },
      {
         "t":"Eje Z",                     # Título del tercer dato
         "v":"%valor_actual_eje_z%",      # Valor del tercer dato
         "w":"z"                          # Especificar que este dato corresponde al eje z
      }
   ]
}
```

## Tanque/Barra

Este widget sirve para poder indicar el valor de alguna medición respecto a un rango de valores máximos y mínimos. Ejemplos de aplicación:
- Voltaje de la batería
- Nivel de oxígeno/agua/etc
- Progreso de alguna tarea
- Etc.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/bar.png?raw=true" width="200px" align="left">

A diferencia de los demás widgets, este widget se construye a nivel de `dataset`, no de `grupo`. Para crear este widget, es necesario tener el siguiente sintaxis en un **dataset**:

```
{
   "t":"Voltaje de Batería",    # Título del dataset
   "v":"%valor_actual%",        # Valor actual del dataset
   "w":"bar",                   # Especificación del tipo de widget (bar)
   "min":0,                     # Valor mínimo posible
   "max":5                      # Valor máximo posible
}
```

**Nota:** en caso de que él dataset especifique unidades (con la llave JSON `u`), estos se van a mostrar junto a los números que indican el nivel del tanque.

## Horizonte artificial

El horizonte artificial es una representación de dos ejes de un giroscopio. Este instrumento es ampliamente utilizado en aeronaves y drones para darnos una idea general de la orientación de la aeronave.

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/gyro.png?raw=true" width="200px" align="left">

Hacer uso de este instrumento requiere generar un widget a nivel de `grupo`:

```
{
   "t":"Gyroscope",          # Título del grupo
   "w":"gyro",               # Especificación de widget
   "d":[
      {
         "t":"X",            # Título de conjunto de datos
         "v":"%valor_x%",    # Valor de conjunto de datos
         "w":"yaw"           # Correspondencia de valor (yaw)
      },
      {
         "t":"Y",            # Título de conjunto de datos
         "v":"%valor_y%",    # Valor de conjunto de datos
         "w":"roll"          # Correspondencia de valor (roll)
      },
      {
         "t":"Z",            # Título de conjunto de datos     
         "v":"%valor_z%",    # Valor de conjunto de datos
         "w":"pitch"         # Correspondencia de valor (pitch)
      }
   ]
}
```

**Nota:** el widget espera que los valores recibidos sean medidos en **grados** con valores de `-180°` a `180°`.

## Mapa

Finalmente, el mapa puede ser utilizado para mostrar la ubicación del GPS. 

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/map.png?raw=true" width="200px" align="left">

Hacer uso de este instrumento requiere generar un widget a nivel de `grupo`:

```
{
   "t":"GPS",                 # Título del grupo
   "w":"map",                 # Tipo de widget del grupo
   "d":[
      {
         "t":"Longitude",     # Título del conjunto de datos
         "v":"%longitud%",    # Valor del conjunto de datos
         "w":"lon"            # Correspondencia del dato al widget (longitud)
      },
      {
         "t":"Latitude",      # Título del conjunto de datos
         "v":"%latitud%",     # Valor del conjunto de datos
         "w":"lat"            # Correspondencia del dato al widget (latitud)
      }
   ]
}
```
