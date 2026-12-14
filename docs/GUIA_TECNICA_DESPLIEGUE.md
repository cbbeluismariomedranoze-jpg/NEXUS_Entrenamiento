# NEXUS — Manual técnico y de despliegue

## 1. Propósito

Este documento permite a otro desarrollador comprender, instalar, ejecutar y continuar NEXUS. Describe la estructura observada en el repositorio; las pruebas de compilación y ejecución deben repetirse en el equipo de despliegue.

## 2. Tecnologías y dependencias

- C# y .NET 8.
- Windows Forms para la interfaz gráfica.
- Aplicación de consola para el entrenamiento y la misión.
- Microsoft SQL Server Express.
- Microsoft SQL Server Management Studio (SSMS).
- Paquete NuGet `Microsoft.Data.SqlClient` versión `7.1.2` en `NexusWindowsForms`.
- Git y GitHub para control de versiones.

## 3. Estructura del repositorio

| Ruta | Propósito |
|---|---|
| `NEXUS_Entrenamiento.sln` | Solución para abrir los proyectos en Visual Studio. |
| `NexusTraining/` | Lógica de consola, reglas de entrenamiento y misión, clases del dominio y pruebas. |
| `NexusTraining/Program.cs` | Punto de entrada y selección del modo de ejecución. |
| `NexusTraining/Simulacion.cs` | Reglas de simulación y estado del entrenamiento original. |
| `NexusTraining/NexusV2.cs` | Clases y lógica de la misión: personajes, mundo, inventario y progreso. |
| `NexusTraining/Pruebas.cs` | Pruebas automatizadas de consola. |
| `NexusWindowsForms/` | Interfaz gráfica y acceso a datos. |
| `NexusWindowsForms/MainForm.cs` | Construcción de la interfaz y eventos de los botones. |
| `NexusWindowsForms/ConexionBD.cs` | Apertura y comprobación de conexión SQL Server. |
| `NexusWindowsForms/RepositorioNexus.cs` | Consultas para crear, guardar, listar, cargar y eliminar partidas. |
| `docs/NEXUS_DB.sql` | Script de esquema y datos iniciales. |
| `docs/` | Documentación y diagramas del proyecto. |

## 4. Arquitectura y flujo de datos

La aplicación combina una capa de presentación (consola y Windows Forms), el dominio del videojuego y una capa de persistencia. Windows Forms reutiliza el proyecto `NexusTraining` y accede a SQL Server a través de `RepositorioNexus` y `ConexionBD`.

### Operaciones de persistencia

- **Crear:** `CrearNuevaPartida(nombre)` valida el nombre, crea el cadete y las filas relacionadas con partida, misión, inventario y zonas. Usa una transacción SQL.
- **Guardar:** `GuardarPartida(partidaId, mundo)` actualiza estado y progreso, reemplaza el inventario guardado y actualiza las zonas visitadas dentro de una transacción.
- **Cargar:** `CargarPartida(partidaId)` recupera los datos del cadete, estado de partida y misión mediante una consulta con JOIN, y consulta el inventario y las zonas con consultas parametrizadas.
- **Listar:** `ObtenerPartidas()` permite consultar las partidas registradas.
- **Eliminar:** `EliminarPartida(partidaId)` elimina una partida según la implementación del repositorio; las claves foráneas en cascada del esquema ayudan a eliminar los registros dependientes.

Los nombres y firmas anteriores se encuentran en `NexusWindowsForms/RepositorioNexus.cs`. Revisar ese archivo si el código cambia.

## 5. Modelo de datos

La base de datos `NEXUS_DB` contiene seis tablas:

- `Cadetes`: identidad y nombre del explorador.
- `Partidas`: recursos, zona actual, finalización y estado del encuentro.
- `Objetos`: catálogo de objetos.
- `InventarioPartida`: cantidades por objeto y partida.
- `ProgresoMision`: objetivos alcanzados y estado de la misión.
- `ZonasVisitadas`: estado de visita de cada zona por partida.

El script define claves primarias y foráneas, restricciones de rango para vida, energía y zona, y una restricción para que la cantidad de objetos no sea negativa.

## 6. Instalación y configuración

### Requisitos previos

1. Windows.
2. Visual Studio con la carga de trabajo de desarrollo de escritorio de .NET.
3. .NET 8 SDK.
4. SQL Server Express y SSMS.
5. Acceso de Windows autorizado a la instancia de SQL Server.

### Obtener el código

```bash
git clone https://github.com/cbbeluismariomedranoze-jpg/NEXUS_Entrenamiento.git
cd NEXUS_Entrenamiento
```

Abrir `NEXUS_Entrenamiento.sln` en Visual Studio y restaurar los paquetes NuGet.

### Crear la base de datos

1. Iniciar el servicio de SQL Server.
2. Abrir SSMS y conectarse a la instancia local.
3. Revisar `docs/NEXUS_DB.sql` antes de ejecutarlo.
4. Ejecutar el script para crear `NEXUS_DB` y sus tablas.

**Advertencia de portabilidad:** el script publicado incluye rutas físicas explícitas para los archivos MDF/LDF bajo `C:\Program Files\Microsoft SQL Server\MSSQL17.SQLEXPRESS\MSSQL\DATA\`. Si esa ruta no existe en el equipo de destino, adaptar las rutas a las carpetas de datos de su instalación o ajustar el script para que SQL Server utilice las rutas predeterminadas. No sobrescribir una base de datos existente sin respaldo.

### Configurar conexión

El archivo `NexusWindowsForms/ConexionBD.cs` utiliza una cadena similar a:

```csharp
Server=.\\SQLEXPRESS;Database=NEXUS_DB;Trusted_Connection=True;TrustServerCertificate=True;
```

Si la instancia tiene otro nombre, ajustar el valor `Server`. La autenticación integrada requiere que la cuenta de Windows tenga permisos sobre `NEXUS_DB`. No guardar contraseñas reales en el repositorio.

## 7. Compilar y ejecutar

### Windows Forms

1. Abrir la solución en Visual Studio.
2. Seleccionar `NexusWindowsForms` como proyecto de inicio.
3. Compilar la solución.
4. Ejecutar con **F5**.
5. Utilizar **Probar conexión SQL** para comprobar la conectividad.

### Consola

```bash
dotnet run --project NexusTraining
dotnet run --project NexusTraining -- --v2
dotnet run --project NexusTraining -- --pruebas
```

El primer comando inicia el entrenamiento original; `--v2` abre la misión y `--pruebas` ejecuta las pruebas de consola.

### Publicación local (opcional)

En PowerShell, desde la carpeta del repositorio:

```powershell
dotnet publish .\NexusWindowsForms\NexusWindowsForms.csproj -c Release -r win-x64 --self-contained false
```

El resultado se genera en la carpeta de publicación de .NET. Este procedimiento debe probarse en un equipo Windows; no reemplaza la configuración de SQL Server. Si se requiere un instalador independiente, todavía debe construirse y validarse por separado.

## 8. Mantenimiento

- Mantener la lógica de dominio separada de los eventos de interfaz en futuras mejoras.
- Usar parámetros SQL en lugar de concatenar valores del usuario.
- Conservar transacciones cuando una operación modifica varias tablas.
- Probar creación, guardado, carga y eliminación después de cambiar el esquema.
- Actualizar este documento, el README y el informe QA en cada release.
- Registrar los defectos pendientes en GitHub Issues.
- No publicar archivos locales de configuración, credenciales ni copias privadas de bases de datos.

## 9. Lista de validación para otro desarrollador

- [ ] Clonó el repositorio desde GitHub.
- [ ] Restauró y compiló la solución en Visual Studio.
- [ ] Creó la base de datos con el script ajustado a su instalación.
- [ ] Verificó la conexión desde la interfaz.
- [ ] Creó una partida.
- [ ] Guardó y cargó una partida.
- [ ] Cerró y reabrió la aplicación para verificar persistencia.
- [ ] Ejecutó las pruebas de consola.
- [ ] Registró errores y capturas reales en el informe QA.
