## Identificación
| Campo                      | Información                                                     |
|----------------------------|-----------------------------------------------------------------|
| Autor                      | Daniel Valencia                               |
| Nombre                     | Agregar jugadores                                             |
| Descrpción                 | El usuario debe seleccionar la opcion agregar jugador, depues de eso se ingresaran los datos requeridos del jugador para asi poder agregarlo                                              |
| Datos de entrada           | Nombre completo, id, fecha de nacimiento, nacionalidad, estatura, peso, posición y fecha en la que ingreso al club                                    |
| Datos de salida            | N/A                                            |
| Actor                      | Administrador |
| Requerimiento base         | RQ01                         |
| Pre Condición              | El jugador no este en el club                                                         |
| Post Condición             | Se agrega un nuevo jugador al club     |
| Mockup                     |[![image.png](https://i.postimg.cc/wT6h8gDM/image.png)](https://postimg.cc/3Wcy2MSQ) [![Agregar-jugadores.png](https://i.postimg.cc/ZnzZ92DC/Agregar-jugadores.png)](https://postimg.cc/8J4x9KGS)|

## Fujo
| Actor                      | Sistema                                                     |
|----------------------------|-----------------------------------------------------------------|
| 1.Digitar los dato correspondientes|                                |
| 2. Hacer click sobre el boton "Agregar" |  3. Valida que los datos sean correctos    |
|  |  4. Persiste la información    |
| |  5. Muestra el menu pricipal de opciones    |

## Excepciones
| Paso                       | Solución                                                     |
|----------------------------|-----------------------------------------------------------------|
| 3. los datos no son correctos | 3.1 No se persisten los datos              |
| | 3.2 Mensaje "Los datos no son correctos" |

[Volver](https://github.com/danieel13/APP-CLUBES-FUTBOL/wiki/Casos-de-uso)