# ENGINEERING REVIEW — NEXUS

**Bootcamp:** ABC: Software Engineering Bootcamp 2026  
**Jornada:** 01 — Engineering Review  
**Fecha de referencia:** 30/11/2026  
**Producto:** NEXUS V1.0 — Academia de Exploradores  
**Tecnologías verificadas en el repositorio:** C#, .NET 8, Windows Forms, Microsoft.Data.SqlClient y SQL Server Express (instancia configurada como \`.\SQLEXPRESS\`).  
**Estado:** evaluación técnica preliminar basada en el código fuente del repositorio. Las pruebas de persistencia deben repetirse en el entorno de entrega.

---

## Resumen ejecutivo

NEXUS conserva el videojuego original de consola y añade una aplicación Windows Forms. El proyecto gráfico incorpora conexión con SQL Server y operaciones para crear, consultar, guardar, cargar y eliminar partidas. La integración de persistencia se implementa principalmente en \`NexusWindowsForms/ConexionBD.cs\`, \`NexusWindowsForms/RepositorioNexus.cs\` y \`NexusWindowsForms/MainForm.cs\`.

La revisión diferencia las funcionalidades identificadas en el código de las verificaciones que deben realizarse en el equipo donde se ejecutará la entrega. No se considera validada una operación únicamente porque exista su método.

# MISIÓN 01 — Technical Assessment

## Cinco fragmentos de código

### 1. Lógica de programación: validación de acceso a una simulación

**Ubicación:** \`NexusTraining/Simulacion.cs\`, constructor de \`Simulacion\`.

\`\`\`csharp
Autorizada = edad >= 16 && energia >= 40 && estabilidad >= 60;
Conectada = Autorizada;
\`\`\`

**Qué hace:** evalúa tres condiciones antes de autorizar la inmersión. La simulación solo se autoriza si se cumplen los límites de edad, energía y estabilidad.

**Importancia:** representa reglas del videojuego y evita iniciar una sesión que no cumple los requisitos establecidos.

**Evidencia sugerida:** ejecutar la versión de consola con valores que cumplan y que no cumplan las condiciones, y registrar ambos resultados.

### 2. Colecciones: inventario y zonas visitadas

**Ubicación:** \`NexusWindowsForms/RepositorioNexus.cs\`, método \`CargarPartida\`.

\`\`\`csharp
var inventario = new Dictionary<TipoObjeto, int>();
bool[] zonasVisitadas = new bool[4];
\`\`\`

**Qué hace:** utiliza un diccionario para reconstruir las cantidades de objetos y un arreglo booleano para representar las cuatro zonas visitadas.

**Importancia:** permite recuperar el estado del inventario y el mapa al continuar una partida.

**Evidencia sugerida:** cargar una partida y comprobar que se recuperen el inventario y las zonas visitadas.

### 3. Programación orientada a objetos: herencia y encapsulación

**Ubicación:** \`NexusTraining/NexusV2.cs\`, clases \`Personaje\` y \`Cadete\`.

\`\`\`csharp
public abstract class Personaje
{
    public string Nombre { get; }
    public int Vida { get; protected set; }
    public int Energia { get; protected set; }
}

public sealed class Cadete : Personaje
{
    public Cadete(string nombre) : base(nombre, 100, 70) { }
}
\`\`\`

**Qué hace:** \`Cadete\` hereda propiedades y comportamiento de la clase abstracta \`Personaje\`. Los modificadores de acceso controlan cómo se consultan y modifican los datos.

**Importancia:** organiza las entidades del juego y facilita mantener reglas comunes de vida y energía.

### 4. Windows Forms: formularios y eventos

**Ubicación:** \`NexusWindowsForms/MainForm.cs\`, método \`CreateButton\` y construcción del menú.

\`\`\`csharp
button.Click += (_, _) => action();
\`\`\`

**Qué hace:** enlaza el evento \`Click\` de cada botón con la acción correspondiente. El menú utiliza esta función para conectar los botones con métodos como crear partida, cargar partida, guardar y comprobar conexión.

**Importancia:** permite que el jugador interactúe con el juego mediante una interfaz gráfica, en lugar de depender exclusivamente de la consola.

**Evidencia sugerida:** abrir la aplicación, pulsar los botones de conexión SQL, nueva partida y partidas guardadas, y capturar los resultados.

### 5. Integración de C# con SQL Server

**Ubicación:** \`NexusWindowsForms/ConexionBD.cs\` y \`NexusWindowsForms/RepositorioNexus.cs\`.

\`\`\`csharp
private static readonly string cadenaConexion =
    @"Server=.\\SQLEXPRESS;Database=NEXUS_DB;Trusted_Connection=True;TrustServerCertificate=True;";
\`\`\`

Ejemplo de consulta parametrizada en \`RepositorioNexus.cs\`:

\`\`\`csharp
using var comando = new SqlCommand(
    @"INSERT INTO Cadetes (Nombre)
      OUTPUT INSERTED.CadeteId
      VALUES (@Nombre);",
    conexion, transaccion);

comando.Parameters.AddWithValue("@Nombre", nombre.Trim());
\`\`\`

**Qué hace:** configura el acceso a la base \`NEXUS_DB\` y utiliza parámetros para enviar el nombre del cadete. La creación de una partida utiliza una transacción para guardar sus registros relacionados como una unidad.

**Importancia:** permite conservar el progreso entre sesiones y reduce el riesgo de inyección SQL al separar los valores del texto de la consulta.

**Limitación por verificar:** la cadena usa la instancia local \`.\SQLEXPRESS\` y autenticación integrada. Para alojar SQL Server en otra máquina habrá que configurar el acceso remoto, permisos y una cadena de conexión apropiada.

## Resultado de la misión 1

| Conocimiento | Estado en el código | Evidencia que se debe conservar |
|---|---|---|
| Lógica de programación | Implementado | Validación de la simulación y resultado en ejecución |
| Arreglos o colecciones | Implementado | Recuperación de inventario y zonas |
| Programación orientada a objetos | Implementado | Clases \`Personaje\`, \`Cadete\` y entidades del juego |
| Formularios y eventos Windows Forms | Implementado | Menú gráfico y eventos de botones |
| C# con SQL Server | Implementado en el código | Prueba de conexión y partida persistida en SSMS |

# MISIÓN 02 — Database Assessment

## Tablas identificadas por las operaciones de persistencia

El repositorio utiliza las tablas \`Cadetes\`, \`Partidas\`, \`ProgresoMision\`, \`InventarioPartida\` y \`ZonasVisitadas\`. El código de \`RepositorioNexus.cs\` permite identificar inserciones, consultas, actualizaciones y eliminación de partidas.

**Convenciones:** Sí = operación identificada en el código; Pendiente = verificar o implementar; N/A = no corresponde como operación independiente en el flujo actual.

| Tabla | Create | Read | Update | Delete | Observaciones |
|---|---|---|---|---|---|
| \`Cadetes\` | Sí | Sí, mediante consulta de partidas | Pendiente | N/A / revisar política de eliminación | El cadete se registra al crear una partida y se consulta para mostrar/cargarla. |
| \`Partidas\` | Sí | Sí | Sí | Sí | Es la entidad central de guardado, carga y eliminación. |
| \`ProgresoMision\` | Sí | Sí | Sí | Pendiente de verificar | Se crea con la partida y se actualiza al guardar el progreso. Confirmar qué ocurre al borrar una partida relacionada. |
| \`InventarioPartida\` | Sí | Sí | Sí, mediante reemplazo de filas | Pendiente de verificar | Al guardar se sincronizan las cantidades. Verificar restricciones o eliminación en cascada. |
| \`ZonasVisitadas\` | Sí | Sí | Sí, mediante reemplazo de filas | Pendiente de verificar | Se inicializa para las cuatro zonas y se sincroniza con el progreso. |

## Prueba prioritaria: guardar y continuar una partida

1. Abrir NEXUS Windows Forms y pulsar **PROBAR CONEXIÓN SQL**. Debe indicar conexión exitosa.
2. Pulsar **NUEVA PARTIDA**, introducir un nombre de prueba y anotar el ID asignado.
3. Abrir SQL Server Management Studio y consultar la base \`NEXUS_DB\`:
   \`\`\`sql
   USE NEXUS_DB;
   SELECT * FROM Cadetes;
   SELECT * FROM Partidas;
   SELECT * FROM ProgresoMision;
   SELECT * FROM InventarioPartida;
   SELECT * FROM ZonasVisitadas;
   \`\`\`
4. En la aplicación, guardar la partida y cambiar el estado del juego mediante una acción válida.
5. Guardar, cerrar la aplicación y volver a abrirla.
6. Entrar a **PARTIDAS GUARDADAS**, cargar el ID de prueba y comprobar que el estado del cadete, zona, inventario y misión se recuperan.
7. Repetir la prueba con una partida descartable para verificar la eliminación y confirmar que no quedan registros huérfanos en las tablas relacionadas.

**Resultado de ejecución:** completar con fecha, entorno y resultado observado después de ejecutar los pasos. No marcar la prueba como aprobada sin evidencia.

## Principales mejoras pendientes de base de datos

- Verificar en SSMS la versión exacta de SQL Server y el esquema instalado en el equipo de demostración.
- Probar guardar, cerrar, reabrir y continuar una partida real; guardar capturas de cada etapa.
- Confirmar las claves foráneas y el comportamiento al eliminar una partida, evitando registros huérfanos.
- Añadir tratamiento y registro de errores de base de datos que facilite el diagnóstico sin mostrar información sensible.
- Evitar depender de una cadena de conexión fija en el código; mover la configuración a un archivo protegido o a configuración del entorno.
- Configurar un usuario SQL con privilegios mínimos si la base se aloja en un servidor remoto.
- Considerar copias de seguridad y recuperación antes de usar datos importantes.

# MISIÓN 03 — Infrastructure Request

## Solicitud preliminar para NEXUS

**Objetivo:** habilitar una demostración controlada de la aplicación y su persistencia, sin tratar esta estimación como autorización de producción.

### Componentes que necesitan instalarse

- **Equipo cliente Windows:** aplicación NEXUS Windows Forms y .NET Desktop Runtime compatible con .NET 8; Visual Studio solo es necesario para desarrollo y compilación.
- **Servidor de datos:** SQL Server Express compatible con el esquema de \`NEXUS_DB\`.
- **Red:** comunicación entre la aplicación cliente y el servidor SQL mediante conexión protegida y reglas de firewall limitadas.

### Sistema operativo y software

- Cliente: Windows 10/11 de 64 bits compatible con la aplicación.
- Servidor propuesto: Windows Server 2022 o una versión soportada disponible en la institución.
- Base de datos: Microsoft SQL Server Express; la versión exacta instalada debe confirmarse en SSMS. El repositorio configura la instancia \`SQLEXPRESS\`.
- Aplicación: C# / .NET 8 Windows Forms; paquete \`Microsoft.Data.SqlClient\` declarado en el proyecto.

### Recursos iniciales solicitados

| Recurso | Estimación inicial | Justificación |
|---|---:|---|
| vCPU | 2 | Prototipo, pocos usuarios y operaciones de guardado/carga. |
| RAM | 4 GB | Sistema operativo y SQL Server Express para una carga de prueba pequeña. |
| Almacenamiento | 40 GB SSD | Sistema, base de datos, logs y margen para copias de seguridad pequeñas. |

Los recursos son una estimación para laboratorio y deben ajustarse a la carga real, límites de la edición de SQL Server y políticas del docente.

### Conectividad y seguridad

- En el estado actual, la cadena \`Server=.\\SQLEXPRESS\` indica una instancia local; no permite por sí sola conectarse a una máquina remota.
- Para despliegue, configurar nombre/IP del servidor, instancia/puerto, autenticación, permisos mínimos y firewall.
- No exponer SQL Server directamente a Internet. Permitir el acceso únicamente desde las máquinas cliente autorizadas o una red privada.
- La aplicación Windows Forms se instala en cada equipo cliente; no necesita alojarse como sitio web en el servidor.
- Definir una estrategia de backup y una prueba de restauración antes de considerar el despliegue listo.

## Evidencias que se deben adjuntar

- Captura de NEXUS Windows Forms con el resultado de **PROBAR CONEXIÓN SQL**.
- Captura de SSMS mostrando la base \`NEXUS_DB\` y sus tablas.
- Captura de una partida creada y sus registros relacionados.
- Evidencia de cerrar y volver a abrir NEXUS y continuar una partida guardada.
- Captura de las versiones instaladas de .NET y SQL Server.

## Conclusión

NEXUS presenta una base funcional para la evaluación de ingeniería: lógica del videojuego, clases orientadas a objetos, colecciones, interfaz Windows Forms y una capa de persistencia SQL Server. La prioridad técnica es respaldar con evidencias reproducibles la prueba de guardado y continuación, validar la eliminación de datos relacionados y preparar una configuración segura si se cambia de una instancia local a infraestructura remota.

La solicitud de infraestructura es preliminar y queda sujeta a revisión y autorización del docente.
