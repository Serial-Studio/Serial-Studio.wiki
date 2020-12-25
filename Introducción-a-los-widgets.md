Los widgets permiten visualizar la información proveniente del dispositivo serial de manera rápida y conveniente. En la sección del [protocolo de comunicación](https://github.com/Serial-Studio/Serial-Studio/wiki/Protocolo-de-Comunicación) se explica como instruir a Serial Studio a generar widgets.

## Acelerómetro

El widget del *acelerómetro* calcula el promedio de las fuerzas G en cada eje y los muestra en un indicador similar al que se encuentra en la mayoría de las aeronaves. Las ecuaciones utilizadas para calcular las fuerzas G son:

![Ecuaciones para calcular fuerzas G](https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/equations/g-meter.png?raw=true)

El widget se muestra al usuario cómo:

<img src="https://github.com/Serial-Studio/Serial-Studio/blob/master/doc/screenshots/g-meter.png?raw=true" width="240px"/>

Significado de cada manecilla:

- **Rojo** valor máximo registrado
- **Azul** valor mínimo registrado
- **Amarillo** último valor registrado

Para crear este widget, es necesario tener el siguiente sintaxis en el **grupo** con los datos del acelerómetro:

```json
{
   "t":"Acelerómetro",                    # Título del grupo
   "w":"accelerometer",                   # Especificación del tipo del widget a utilizar para este grupo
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
``

