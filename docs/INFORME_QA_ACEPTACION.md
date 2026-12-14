# NEXUS — Informe QA y aceptación

**Producto:** NEXUS — Academia de Exploradores  
**Release candidata de referencia:** v1.0.0-rc.1  
**Versión final objetivo:** v1.0.0  
**Fecha de ejecución QA:** completar el día de las pruebas  
**Responsable de ejecución:** completar con quien realmente ejecutó las pruebas

## 1. Objetivo

Verificar que un usuario pueda compilar y ejecutar NEXUS, conectar con SQL Server y crear, guardar, recuperar y eliminar partidas sin perder los datos confirmados.

## 2. Alcance

- Interfaz Windows Forms.
- Conexión a SQL Server y base de datos `NEXUS_DB`.
- Operaciones de persistencia del repositorio.
- Entrenamiento y misión de consola.
- Pruebas de consola disponibles mediante `--pruebas`.
- Instalación a partir del repositorio y de la documentación.

## 3. Evidencia disponible en el repositorio

La revisión estática confirma que el código incluye `MainForm.cs`, `ConexionBD.cs`, `RepositorioNexus.cs`, los proyectos .NET 8 y el script `docs/NEXUS_DB.sql`. Esto confirma la existencia de esos componentes, pero no sustituye la ejecución de pruebas en el equipo.

## 4. Casos de prueba de aceptación

**Instrucción:** ejecutar cada caso en la versión que se pretende publicar como `v1.0.0`. Completar el resultado real y añadir un enlace a la captura o evidencia en GitHub. No marcar una prueba como aprobada sin haberla ejecutado.

| ID | Prueba | Resultado esperado | Resultado real / estado | Evidencia |
|---|---|---|---|---|
| QA-01 | Abrir la solución y compilar en Visual Studio | La solución compila sin errores. | Pendiente de registrar para la versión final. | Añadir captura de compilación. |
| QA-02 | Ejecutar Windows Forms | Aparece el menú principal. | Pendiente de registrar para la versión final. | Añadir captura del menú. |
| QA-03 | Probar conexión SQL | La aplicación confirma conexión o muestra un error claro. | Pendiente de registrar para la versión final. | Añadir captura del resultado. |
| QA-04 | Crear una partida con nombre válido | Se crea el cadete y una partida con sus registros relacionados. | Pendiente de registrar para la versión final. | Añadir captura de la partida creada. |
| QA-05 | Intentar crear una partida con nombre vacío | La operación se rechaza con validación. | Pendiente de registrar para la versión final. | Añadir captura del mensaje. |
| QA-06 | Guardar el progreso | Se persisten recursos, estado, misión, inventario y zonas. | Pendiente de registrar para la versión final. | Añadir captura de guardado y datos. |
| QA-07 | Cerrar, abrir y cargar una partida | La partida conserva los datos guardados. | Pendiente de registrar para la versión final. | Añadir captura antes y después. |
| QA-08 | Consultar partidas guardadas | Se listan las partidas existentes. | Pendiente de registrar para la versión final. | Añadir captura de la lista. |
| QA-09 | Eliminar una partida | La partida seleccionada deja de aparecer y no quedan datos dependientes huérfanos. | Pendiente de registrar para la versión final. | Añadir captura antes y después. |
| QA-10 | Ejecutar `dotnet run --project NexusTraining -- --pruebas` | El conjunto de pruebas termina e informa su resultado. | Pendiente de registrar para la versión final. | Adjuntar captura de terminal. |
| QA-11 | Seguir la guía desde un clon limpio | Otro usuario puede configurar y ejecutar el proyecto siguiendo los pasos. | Pendiente de prueba externa. | Registrar sistema, pasos y resultado. |
| QA-12 | Revisar el script SQL en un entorno distinto | La base de datos se crea con rutas e instancia configuradas para ese entorno. | Pendiente de prueba externa. | Añadir captura de SSMS. |

## 5. Registro de defectos y limitaciones

Registrar cada defecto detectado en GitHub Issues e incluir el enlace aquí.

| ID / enlace al Issue | Descripción | Severidad | Estado |
|---|---|---|---|
| Completar después de ejecutar las pruebas. | No inventar defectos ni declarar ausencia de errores sin una prueba suficiente. | — | Pendiente |

Limitaciones conocidas antes de la validación final:
- La aplicación depende de Windows, .NET 8, Visual Studio para compilar y SQL Server para persistencia.
- La cadena de conexión utiliza por defecto `.\SQLEXPRESS` y puede requerir ajuste.
- El script SQL incluye rutas físicas específicas que podrían no existir en otro equipo.
- No se ha documentado aquí una prueba de instalación independiente en un equipo limpio; debe comprobarse antes de afirmar compatibilidad general.

## 6. Criterios de aceptación de la versión final

La versión se considerará lista para aceptación cuando:
- La compilación no presente errores.
- Las operaciones de creación, guardado, carga y eliminación hayan sido ejecutadas y documentadas.
- La persistencia se haya comprobado después de cerrar y volver a abrir la aplicación.
- Los defectos relevantes estén corregidos o registrados como limitaciones.
- La guía técnica permita que otra persona ejecute el proyecto.
- Las capturas y resultados reales estén guardados en el repositorio.

## 7. Conclusión

**Estado actual del informe:** plantilla de validación preparada; las pruebas de aceptación de la versión final deben ejecutarse y documentarse antes de marcar el producto como aprobado.

Fecha de cierre QA: pendiente.  
Responsable de aceptación: pendiente.
