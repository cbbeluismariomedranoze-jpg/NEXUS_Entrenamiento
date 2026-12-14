# NEXUS — Manual de usuario

**Producto:** NEXUS — Academia de Exploradores  
**Versión documental:** preparación para la entrega final del Hito 5  
**Plataforma:** Windows, C# y Windows Forms

## 1. ¿Qué es NEXUS?

NEXUS es un videojuego de ciencia ficción ambientado en el año 2297. El usuario asume el papel de un cadete que explora zonas, participa en misiones, administra recursos y se enfrenta a entidades. La aplicación incluye una versión de consola y una interfaz gráfica de Windows Forms.

## 2. Requisitos para utilizarlo

- Equipo con Windows.
- .NET 8 SDK.
- Visual Studio con soporte para desarrollo de escritorio de .NET y Windows Forms.
- SQL Server Express y SQL Server Management Studio (SSMS).
- Base de datos `NEXUS_DB` creada con el script del repositorio.

## 3. Preparar y abrir NEXUS

1. Clona el repositorio: `git clone https://github.com/cbbeluismariomedranoze-jpg/NEXUS_Entrenamiento.git`.
2. Abre `NEXUS_Entrenamiento.sln` en Visual Studio.
3. Configura SQL Server siguiendo el [manual técnico y de despliegue](GUIA_TECNICA_DESPLIEGUE.md).
4. En el Explorador de soluciones, selecciona `NexusWindowsForms` como proyecto de inicio.
5. Ejecuta con **F5**.

> Si el proyecto no puede conectar con SQL Server, verifica que el servicio esté iniciado, que exista `NEXUS_DB` y que el nombre de instancia coincida con la configuración de conexión.

## 4. Opciones de la pantalla principal

La ventana principal muestra las siguientes opciones:

- **Iniciar entrenamiento:** inicia el juego con la lógica de NEXUS y el flujo de partida persistente.
- **La anomalía perdida:** abre la misión de consola.
- **Documentación:** abre los documentos del proyecto cuando están disponibles en la carpeta del repositorio.
- **Acerca de NEXUS:** muestra información del proyecto.
- **Comprobar proyecto:** verifica la presencia de archivos del proyecto de consola.
- **Nueva partida:** registra un explorador y crea una partida.
- **Partidas guardadas:** permite consultar partidas registradas.
- **Guardar partida:** guarda el progreso actual.
- **Probar conexión SQL:** comprueba la conexión a `NEXUS_DB`.
- **Salir:** cierra la interfaz gráfica.

Los botones y su comportamiento están definidos en `NexusWindowsForms/MainForm.cs`. Algunas opciones requieren que SQL Server esté correctamente configurado.

## 5. Flujo recomendado para una partida

1. Inicia NEXUS y selecciona **Probar conexión SQL**.
2. Si la conexión es correcta, selecciona **Nueva partida** e introduce un nombre de cadete.
3. Inicia el entrenamiento y juega las acciones disponibles.
4. Guarda el progreso mediante la opción correspondiente.
5. Cierra la aplicación completamente.
6. Vuelve a abrir NEXUS y consulta **Partidas guardadas**.
7. Selecciona la partida y cárgala para continuar.
8. Comprueba que se recuperen los recursos, la zona, el inventario y el progreso que se guardaron.

## 6. Uso de la versión de consola

Desde la terminal, en la carpeta del repositorio:

```bash
dotnet run --project NexusTraining
```

Para iniciar la misión:

```bash
dotnet run --project NexusTraining -- --v2
```

Para ejecutar las pruebas automatizadas de consola:

```bash
dotnet run --project NexusTraining -- --pruebas
```

## 7. Solución de problemas

| Problema | Qué comprobar |
|---|---|
| No se puede conectar a SQL Server | Que SQL Server Express esté iniciado y la instancia configurada sea correcta. |
| No existe `NEXUS_DB` | Ejecutar el script `docs/NEXUS_DB.sql` en SSMS siguiendo las instrucciones técnicas. |
| Visual Studio no encuentra el proyecto | Abrir la solución `NEXUS_Entrenamiento.sln` desde la carpeta clonada. |
| La partida no aparece | Confirmar que la creación y el guardado terminaron sin error y revisar la base de datos. |
| No se puede continuar en otro equipo | Configurar .NET 8, SQL Server y la cadena de conexión de ese equipo. |

## 8. Capturas de pantalla que deben incorporarse

Antes de la entrega final, añadir capturas reales tomadas durante una ejecución del proyecto:

1. **Figura 1.** Menú principal de NEXUS.
2. **Figura 2.** Comprobación satisfactoria de conexión SQL.
3. **Figura 3.** Creación de una nueva partida.
4. **Figura 4.** Lista de partidas guardadas.
5. **Figura 5.** Partida cargada después de cerrar y volver a abrir la aplicación.

No se incluyen imágenes simuladas en este manual. Las capturas deben obtenerse del programa ejecutándose en el equipo de validación.
