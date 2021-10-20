| Caso de uso | Descripción Corta                                                                                     | Prioridad |
|-------------|--------------------------------------------------------------------------------------------------|-----------|
| [CU01](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU01-Agregar-jugadores)      | Agregar los jugadores.                                   | Media     |
| [CU02](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU02-Actualizar)       | Actualizar despues de cada partido. | Alto     |
| [CU03](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU03-Registro-historia-clinica)     | Registro historia clinica.                                                         | Alto      |
| [CU04](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU04-Editar-jugadores)        | Editar jugadores.                                           | Alto      |
| [CU05](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU05-Eliminar-jugador)        | Eliminar jugadores.                                                              | Alto      |
| [CU06](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU06-Ordenar-jugadores)        | Ordenar jugadores.                                                                | Medio     |
| [CU07](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU07-Iniciar-sesi%C3%B3n)       | Iniciar sesión                                                                  | Medio     |
| [CU08](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU08-Mostrar-jugadores)        | Mostrar jugadores.           | Medio     |
| [CU09](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/CU09-Buscar-jugador)       | Buscar jugador.                                               | bajo      |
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
| Nombre                     | Editar jugadores.                                             |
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
| Nombre                     | Iniciar sesión                                              |
| Datos de entrada           | Usuario, Contraseña                                              |
| Datos de salida            | N/A                                             |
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