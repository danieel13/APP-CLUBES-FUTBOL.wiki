| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| [CU01]      | Agregar los jugadores.                                   | Media     |
| [CU02]       | Mostrar los elementos: identificador, nombre y cantidad de todos los productos en la base de datos| Alto     |
| [CU03]     | Crear elementos nuevos en el inventario                                                          | Alto      |
| [CU04]        | Editar los elementos del inventario                                           | Alto      |
| [CU05]        | Borrar un elemento en el inventario                                                              | Alto      |
| [CU06]        | Crear nuevos roles de empleado(n)                                                                | Medio     |
| [CU07]       | Borrar los Roles de empleado(n)                                                                  | Medio     |
| [CU08]        | Mostrar las estadísticas del día en una tabla al presionar en el botón "Finalizar día"           | Medio     |
| [CU09]       | Advertir cuando las existencias sean menores a 10                                                | bajo      |
## Tablas Caso de uso.

CU01
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                  |
| Nombre                     | Agregar jugadores.                                              |
| Datos de entrada           | Nombre completo, fecha de nacimiento, nacionalidad, estatura, peso, posición y fecha en la que ingreso al club.                                         |
| Datos de salida            | N/A                                            |
| Actor                      | Usuario                             |
| Pre Condición              | El jugador no este en el club.                                                         |
| Post Condición             | N/A|

CU02
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Actualizar despues de cada partido.                                               |
| Datos de entrada           | Partidos jugados, minutos jugados, goles y asistencias.                                            |
| Datos de salida            | N/A                                              |
| Actor                      | Usuario                                  |
| Pre Condición              | EL jugador debe estar en el club.                                                            |
| Post Condición             | Si el jugador esta en el club, los datos seran actualizados. |

CU03
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Registro historia clinica.                                                |
| Datos de entrada           | Enfermedades que tenga el jugador, escrito del estado fisico del jugadore despues de cada partido.             |
| Datos de salida            | N/A                                            |
| Actor                      | Usuario                                    |
| Pre Condición              | EL jugador debe estar en el club.                                                              |
| Post Condición             | Si el jugador esta en el club, los datos seran actualizados. |

CU04
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Editar jugadores                                             |
| Datos de entrada           | Partidos jugados, minutos jugados, goles y asistencias                                              |
| Datos de salida            | N/A                                              |
| Actor                      | Usuario                                    |
| Pre Condición              | El jugador debe estar en el club.                                                             |
| Post Condición             | Si el jugador esta en el club, los datos seran actualizados. |

CU05
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Eliminar jugadores.                                               |
| Datos de entrada           | Nombre completo del jugador a eliminar                                             |
| Datos de salida            | N/A                                              |
| Actor                      | Usuario                                    |
| Pre Condición              | El jugador debe estar en el club.                                                             |
| Post Condición             | N/A|

CU06
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Ordenar jugadores.                                                |
| Datos de entrada           | Nombre completo del jugador                                              |
| Datos de salida            | Lista de los jugadores ordenados.                                              |
| Actor                      | Usuario                                  |
| Pre Condición              | N/A                                                             |
| Post Condición             | N/A |

CU07
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Confirmar Usuarios                                              |
| Datos de entrada           | Usuario, Contraseña                                              |
| Datos de salida            | Pantalla Principal                                              |
| Actor                      | Usuario                                    |
| Pre Condición              | N/A                                                             |
| Post Condición             | Si es correcta la información ingresara a la pantalla principal |

CU08
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Mostrar jugadores.                                               |
| Datos de entrada           | N/A                                           |
| Datos de salida            | Lista de los jugadores                                              |
| Actor                      | Usuarios                                    |
| Pre Condición              | N/A                                                             |
| Post Condición             | N/A |

CU09
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Fernando Valencia Chapeta.                                      |
| Nombre                     | Buscar jugador.                                              |
| Datos de entrada           | id del jugador, nombre completo del jugador.                                              |
| Datos de salida            | Información del jugador.                                              |
| Actor                      | Usuario                                    |
| Pre Condición              | N/A                                                            |
| Post Condición             | Si el jugador existe, se mostrara la información del jugador |