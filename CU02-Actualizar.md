## Identificación
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Actualizar despues de cada partido.                                               |
| Descrpción                 | Despues de cada partido el asistente tecnico actualizará algunos datos de cada jugador                                   |
| Datos de entrada           | Partidos jugados, minutos jugados, goles y asistencias.                                            |
| Datos de salida            | Mensaje: "Jugador actualizado"                                              |
| Actor                      | Administrador|
| Requerimiento base         | RQ02                             |
| Pre Condición              | EL jugador debe estar en el club                                                            |
| Post Condición             | Se actulizan los datos del jugador |
| Mockup                     | [![Actualizar-datos.png](https://i.postimg.cc/FH8t6wg1/Actualizar-datos.png)](https://postimg.cc/gxVBXS7P)|


## Flujo
| Actor                      | Sistema                                                     |
|----------------------------|-----------------------------------------------------------------|
| 1. El usuario accese a la opción editar y podra actualizar los partidos jugados, minutos jugados, goles y asistencias  |  2. Valida que los datos sean correctos                               |
| 3. El usuario da click en "Actualizar"| 4. Se actualizan los datos del jugador     |

## Excepciones
| Paso                       | Solución                                                     |
|----------------------------|-----------------------------------------------------------------|
|2. Los datos no son correctos | 2.1 No se actualizan los datos                                |
| | 2.2 Mensaje "Los datos no son correctos" |

[Volver](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/Casos-de-uso)