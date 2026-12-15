
# NEXUS v3 — Validación, programación y distribución

## 1. Objetivo
Documentar las pruebas funcionales, la validación de archivos, la persistencia de datos y el manejo de errores del proyecto NEXUS.

## 2. Entorno de pruebas
- Lenguaje: C#
- Interfaz gráfica: Windows Forms
- Persistencia: SQL Server
- Rama de trabajo: testing-debugging

## 3. Casos de prueba

### Prueba 1: Verificación del proyecto
- Acción: ejecutar NEXUS y pulsar COMPROBAR PROYECTO.
- Resultado esperado: mostrar un mensaje de verificación correcta si existen la solución y el proyecto de consola.
- Resultado observado: la aplicación mostró un mensaje de verificación correcta.
- Estado: APROBADA.

### Prueba 2: Archivos faltantes
- Acción: comprobar el comportamiento cuando falta la solución o el proyecto de consola.
- Resultado esperado: mostrar una advertencia clara.
- Resultado observado: PENDIENTE.
- Estado: PENDIENTE.

### Prueba 3: Guardado y recuperación
- Acción: guardar una partida, cerrar NEXUS y volver a abrirlo.
- Resultado esperado: recuperar los datos guardados desde SQL Server.
- Resultado observado: PENDIENTE DE REPETIR EN ESTA VERSIÓN.
- Estado: PENDIENTE.

### Prueba 4: Error de conexión a SQL Server
- Acción: probar la aplicación cuando SQL Server no está disponible.
- Resultado esperado: informar del error sin cerrar inesperadamente la aplicación.
- Resultado observado: PENDIENTE.
- Estado: PENDIENTE.

## 4. Mejora implementada
Se mejoró el método CheckProject() para verificar la existencia tanto de la solución NEXUS_Entrenamiento.sln como del proyecto NexusTraining/NexusTraining.csproj. Si faltan archivos, la aplicación muestra una advertencia.

## 5. Conclusión
La primera prueba funcional confirmó que la comprobación del proyecto funciona en el entorno utilizado. Las demás pruebas deben ejecutarse antes de registrar sus resultados definitivos.
