## Historias de usuario: iteración 1

| Id           | Nombre                                              | Resumen                                                                                                      | Detalla | Revisa |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- | ------ |
| [HU001](HU001) | Consultar catálogo de álbumes                       | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan       |     Edgar F. Luna Gélvez    | Juan Carlos Nieto  Zarate      |
| [HU002](HU002)         | Consultar la información detallada de un álbum      | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él                |     Edgar F. Luna Gélvez    |    Juan Carlos Nieto  Zarate     |
| [HU003](HU003)         | Consultar el listado de músicos                     | Como usuario visitante quiero ver el listado de músicos para escoger los que más me interesan                |    Daniel Alberto Larios Torres     |   Edgar F. Luna Gélvez     |
| [HU004](HU004)         | Consultar la información detallada de un músico     | Como usuario visitante quiero ver el detalle de un músico para ampliar la información sobre él               |    Daniel Alberto Larios Torres     |    Edgar F. Luna Gélvez     |
| [HU005](HU005)         | Consultar listado de coleccionistas                 | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese |    Juan Carlos Nieto  Zarate     |    Daniel Alberto Larios Torres     |
| [HU006](HU006)         | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales           |    Juan Carlos Nieto  Zarate     |   Daniel Alberto Larios Torres      |
| [HU007](HU007)        | Consultar listado de premios                        | Como usuario visitante quiero consultar el listado de premios para seleccionar el que más me interese        |    Edgar F. Luna Gélvez     |    Juan Carlos Nieto  Zarate    |
| [HU008](HU008)         | Consultar la información detallada de un premio     | Como usuario visitante quiero ver el detalle de un premio para ver a quién se ha otorgado                    |     Edgar F. Luna Gélvez    |     Juan Carlos Nieto  Zarate   |

## Historias de usuario: iteración 2

| Id   | Nombre                        | Resumen                                                                                                           | Detalla | Revisa |
| ---- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------- | ------ |
| [HU009](HU009) | Crear un álbum                | Como coleccionista quiero agregar un álbum al listado                                                             |         |        |
| [HU010](HU010) | Asociar tracks con un álbum   | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo                                   |         |        |
| HU11 | Comentar un álbum             | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión                                         |         |        |
| HU12 | Agregar músicos favoritos     | Como coleccionista quiero agregar mis músicos favoritos para que los demás usuarios conozcan mis gustos musicales |         |        |
| [HU013](HU013) | Agregar álbum a coleccionista | Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo                                   |         |        |
| HU14 | Agregar músicos a una banda   | Como coleccionista quiero agregar músicos a una banda para actualizar su información                              |         |        |
| HU15 | Crear premios                 | Como coleccionista quiero crear nuevos premios para poder asociarlos a los músicos y a las bandas                 |         |        |
| HU16 | Agregar un premio a una banda | Como coleccionista quiero agregar un premio a una banda para actualizar su información                            |         |        |
| [HU017](HU017) | Crear un coleccionista                | Como usuario visitante quiero crear un coleccionista para interactuar con la plataforma                                                             |         |        |
| [HU018](HU018) | Crear un performer             | Como usuario visitante quiero crear un performer ya sea músico o banda para utilizarlo dentro de la plataforma                                                            |         |        |
## Comentarios 📋
En general es un buen trabajo. Aspectos a tener en cuenta:  es una buena práctica en el mockup reflejar en que sección de la aplicación se encuentra el usuario. es necesario prestar atención a los detalles establecidos en los criterios de aceptación.

HU02
- Para el criterio "Se deben mostrar los comentarios actuales que tiene el album y una opción para adicionar nuevos comentarios" - no pertenece al dominio de la HU.

HU03
- Podrían especificar un criterio donde se detalle que información se despliega en el card de músicos. Gracias.

HU04
- Para el criterio "La fecha se mostrará en un formato amigable al usuario", especificar el formato de despliegue de fecha evitar palabras como "amigable al usuario" ya que pueden ser interpretadas subjetivamente.
- Para el criterio "La vista deberá adaptarse a distintos tipos de pantallas", especificar el detalle de las dimensiones de las pantallas soportadas (Breakpoints)

HU07
 - Por favor realizar los mocks correspondientes donde se visualice el comportamiento descrito en los criterios de aceptación, ya que solo se aprecia la vista del modal pero no se puede comprobar los criterios [3,4,5].

HU08
 - Por favor realizar los mocks correspondientes donde se visualice el comportamiento descrito en los criterios de aceptación, ya que solo se aprecia la vista del modal pero no se puede comprobar el criterio [3], si el menú es acordeón debería tener algún ícono que invite a la acción.
