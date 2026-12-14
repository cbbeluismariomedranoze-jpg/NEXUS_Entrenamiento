# Arquitectura actual de NEXUS

## 1. Alcance revisado

Este documento describe la implementación actual del repositorio, que conserva el videojuego original de consola y agrega una interfaz Windows Forms con persistencia mediante SQL Server. La solución usa C# y .NET 8.

Archivos revisados en la rama `main`:
- `NexusTraining/Program.cs`
- `NexusTraining/Simulacion.cs`
- `NexusTraining/NexusV2.cs`
- `NexusTraining/Pruebas.cs`
- `NexusWindowsForms/MainForm.cs`
- `NexusWindowsForms/ConexionBD.cs`
- `NexusWindowsForms/RepositorioNexus.cs`
- `docs/NEXUS_DB.sql`

## 2. Componentes y responsabilidades

| Componente | Responsabilidad |
|---|---|
| `NexusTraining/Program.cs` | Punto de entrada de consola. Permite iniciar el entrenamiento, ejecutar la misión con `--v2` y lanzar pruebas con `--pruebas`. |
| `NexusTraining/Simulacion.cs` | Reglas del entrenamiento original: datos del cadete, energía, estabilidad, ecos, fragmentos IRIS, alertas y desconexión de emergencia. |
| `NexusTraining/NexusV2.cs` | Dominio de la misión: personajes, cadete, robot, enemigo, inventario, objetos, misión y mundo de juego. |
| `NexusTraining/Pruebas.cs` | Pruebas automatizadas de consola sin paquetes externos. |
| `NexusWindowsForms/MainForm.cs` | Interfaz gráfica, menú, eventos de botones y coordinación de las operaciones de partida. |
| `NexusWindowsForms/ConexionBD.cs` | Construcción de conexiones a SQL Server y comprobación de conectividad. |
| `NexusWindowsForms/RepositorioNexus.cs` | Operaciones de persistencia para crear, guardar, cargar, listar y eliminar partidas, según los métodos implementados. |
| `docs/NEXUS_DB.sql` | Script SQL para crear la base de datos, sus tablas, relaciones, restricciones y datos iniciales. |

## 3. Arquitectura lógica

NEXUS está organizado en tres áreas principales:

1. **Dominio del juego:** clases y reglas del entrenamiento y de la misión.
2. **Presentación:** consola y formulario principal de Windows Forms.
3. **Persistencia:** repositorio de partidas y conexión a SQL Server.

La interfaz gráfica llama al repositorio para las operaciones de datos y utiliza el proyecto `NexusTraining` para reutilizar la lógica del juego. Esta estructura representa la implementación actual; no implica que todas las responsabilidades estén separadas en proyectos independientes.

## 4. Base de datos

La base de datos se denomina `NEXUS_DB` y el script incluye seis tablas:

| Tabla | Uso |
|---|---|
| `Cadetes` | Datos de los exploradores registrados. |
| `Partidas` | Estado del jugador, recursos, zona actual y datos del encuentro. |
| `Objetos` | Catálogo de objetos del juego. |
| `InventarioPartida` | Objetos y cantidades guardados por partida. |
| `ProgresoMision` | Objetivos y estado de la misión. |
| `ZonasVisitadas` | Registro de zonas visitadas por partida. |

El esquema incluye claves primarias, claves foráneas y restricciones para la integridad de los datos. El repositorio usa consultas parametrizadas y transacciones al crear y guardar el estado de una partida.

## 5. Flujo de ejecución

### Aplicación Windows Forms

1. Se abre `NEXUS_Entrenamiento.sln` en Visual Studio.
2. Se selecciona `NexusWindowsForms` como proyecto de inicio.
3. La ventana principal presenta las opciones del sistema.
4. Las acciones de partida usan `RepositorioNexus` y `ConexionBD` cuando requieren persistencia.
5. SQL Server almacena el estado de la partida y sus datos relacionados.

### Aplicación de consola

- Sin argumentos: ejecuta el entrenamiento original.
- `--v2`: inicia la misión de NEXUS.
- `--pruebas`: ejecuta el conjunto de pruebas de consola.

## 6. Configuración de conexión

El archivo `NexusWindowsForms/ConexionBD.cs` contiene una cadena de conexión local que usa la instancia `SQLEXPRESS`, la base de datos `NEXUS_DB` y autenticación integrada de Windows. Cada equipo debe ajustar el nombre de la instancia según su instalación local. No se deben publicar credenciales privadas.

## 7. Verificación y limitaciones

- El proyecto de Windows Forms apunta a `.NET 8 para Windows` y usa el paquete `Microsoft.Data.SqlClient`.
- La ejecución con SQL Server requiere que la instancia esté instalada, iniciada y que la base de datos exista.
- La cadena de conexión está configurada para `.\SQLEXPRESS`; una instalación con otro nombre necesita ajuste.
- El repositorio incluye pruebas automatizadas para la aplicación de consola; las pruebas de integración con SQL Server deben ejecutarse en el equipo de validación.
- La misión usa eventos aleatorios durante la exploración; los resultados concretos pueden variar entre ejecuciones.
- La compatibilidad en un equipo limpio, la instalación independiente y la validación externa de QA deben registrarse con resultados reales antes de declarar aprobada la versión final.

## 8. Referencias

- [README del proyecto](../README.md)
- [Diseño del videojuego](diseno-del-juego.md)
- [Script de base de datos](NEXUS_DB.sql)
- [Formulario principal](../NexusWindowsForms/MainForm.cs)
- [Repositorio de partidas](../NexusWindowsForms/RepositorioNexus.cs)
- [Conexión SQL Server](../NexusWindowsForms/ConexionBD.cs)
