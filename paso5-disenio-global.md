# Paso 5: Diseño Global

La siguiente figura muestra los módulos que utiliza la aplicación principal definida en `AppModule`. Los de color amarillo son externos y los demás son definidos en la aplicación. 

|![](https://github.com/Uniandes-isis2603/TutorialesTalleres-Angular/blob/master/resources/img/paso5-modules.jpeg)|
|---|
|Módulos que importa la aplicación|

|Módulo Externo| Descripción/Necesidad|
|---|---|
|`BrowserModule` | Módulo de angular que contiene las directivas que usamos en los templates html. |
| `HttpClientModule`|  Módulo de angular para hacer los llamados `http`. |
|`NgModule` |Módulo de angular que contiene la definición de un módulo angular.|
|`FormsModule`| Módulo de angular que contiene las directivas para hacer formularios.|
|`NgxPaginationModule`|Módulo para hacer paginación en angular.|
|`NgbModule`| Módulo que contiene componentes de bootstarp-angular como el calendario.|
|`ToastrModule`| Módulo para procesar mensajes para el usuario.|
|`BrowserAnimationsModule`|Módulo necesario para el toaster `ToastrModule`.|


|![](https://github.com/Uniandes-isis2603/TutorialesTalleres-Angular/blob/master/resources/img/paso5-appmoduleservicio.jpeg)|
|---|

|[Volver Paso 5](https://github.com/Uniandes-isis2603/TutorialesTalleres-Angular/wiki/paso5)|
|--|