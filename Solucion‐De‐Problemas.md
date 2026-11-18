# Solución de Problemas

## 1. Introducción

Esta página reúne los problemas que pueden aparecer durante el uso, desarrollo y mantenimiento de Clima G.

Su objetivo es facilitar el diagnóstico de errores y evitar que un problema localizado afecte al funcionamiento de toda la plataforma.

## 2. Objetivos

- Identificar errores frecuentes.
- Explicar sus posibles causas.
- Documentar procedimientos de diagnóstico.
- Facilitar la recuperación de servicios.
- Registrar problemas conocidos.
- Evitar soluciones improvisadas.
- Mantener actualizada la documentación técnica.

## 3. Reglas generales de diagnóstico

Antes de modificar el código:

1. Identificar el módulo afectado.
2. Leer el mensaje de error completo.
3. Revisar los registros disponibles.
4. Comprobar si el problema es local o remoto.
5. Verificar las dependencias.
6. Reproducir el problema cuando sea posible.
7. Aplicar una corrección específica.
8. Volver a ejecutar las pruebas.

No se deben modificar varios módulos sin identificar primero la causa del problema.

## 4. Problemas de la aplicación

### 4.1. La aplicación no carga

Posibles causas:

- Error en JavaScript.
- Archivos faltantes.
- Problemas de publicación.
- Recursos inaccesibles.
- Errores de configuración.

Diagnóstico:

- Revisar la consola del navegador.
- Comprobar las solicitudes de red.
- Verificar que los archivos existan.
- Revisar el último despliegue disponible.

### 4.2. La interfaz aparece incompleta

Posibles causas:

- Errores de CSS.
- Recursos que no cargan.
- Problemas de JavaScript.
- Conflictos entre componentes.

Se debe identificar el recurso que falla antes de modificar la interfaz.

## 5. Problemas del mapa

### 5.1. El mapa no aparece

Posibles causas:

- Error de inicialización.
- Problemas de conexión.
- Recursos geográficos inaccesibles.
- Configuración incorrecta.

Comprobaciones:

- Revisar la consola.
- Comprobar la carga del mapa principal.
- Verificar los recursos utilizados.
- Revisar los errores de red.

### 5.2. Las capas no funcionan

Posibles causas:

- Datos no disponibles.
- Error al procesar una capa.
- Problemas de configuración.
- Fallos en una fuente externa.

El fallo de una capa no debería impedir que las demás capas independientes funcionen.

### 5.3. Los marcadores no aparecen

Se debe comprobar:

- La disponibilidad de los datos.
- Las coordenadas.
- El formato recibido.
- El proceso de creación de marcadores.
- La visibilidad de la capa correspondiente.

## 6. Problemas de alertas meteorológicas

### 6.1. No aparecen alertas

Posibles causas:

- No hay alertas disponibles.
- La fuente no responde.
- La consulta falla.
- Los datos no pueden procesarse.

Se debe distinguir entre ausencia de alertas y error de consulta.

### 6.2. La información está desactualizada

Se debe comprobar:

- La fecha de los datos.
- La última actualización disponible.
- La respuesta de la fuente.
- El estado de la conexión.

Clima G no debe presentar información antigua como si fuera actual.

## 7. Problemas de Notificaciones Push

### 7.1. No llegan notificaciones

Posibles causas:

- Permiso de notificaciones denegado.
- Suscripción inexistente.
- Service Worker no registrado.
- Error de Netlify Functions.
- Problemas de almacenamiento.
- Error del servicio Push del navegador.

Comprobaciones:

1. Revisar los permisos del navegador.
2. Comprobar el registro del Service Worker.
3. Verificar la suscripción.
4. Revisar los registros de Netlify.
5. Comprobar las variables de entorno necesarias.

### 7.2. Error de VAPID

Se debe comprobar:

- Existencia de las claves.
- Configuración de las variables de entorno.
- Correspondencia entre clave pública y privada.
- Configuración de `web-push`.

Nunca se debe publicar la clave privada para solucionar un error.

### 7.3. Notificaciones duplicadas

Se debe revisar:

- Identificación de las alertas.
- Registro de eventos procesados.
- Control de reintentos.
- Estado de procesamiento.

## 8. Problemas de Clima G RGB

### 8.1. Clima G RGB no está conectado

Servicio local:

`http://127.0.0.1:8765`

Ruta de clima:

`/clima`

Ruta de estado:

`/estado`

OpenRGB SDK:

`127.0.0.1:6742`

Se debe distinguir entre el servicio local y la conexión con OpenRGB.

### 8.2. Error CORS

Puede aparecer un mensaje indicando que el navegador bloqueó una solicitud al servicio local.

Posibles causas:

- Política de mismo origen.
- Configuración CORS.
- Restricciones de acceso a redes privadas.
- Diferencias entre el origen de la aplicación y el servicio local.

La comunicación desde una aplicación remota hacia `127.0.0.1` también puede estar restringida por las políticas de acceso a redes privadas del navegador.

Este problema requiere una solución compatible con el navegador y la arquitectura del servicio.

### 8.3. OpenRGB no está disponible

El servicio local debe poder arrancar aunque OpenRGB no esté conectado.

En ese caso:

- El servicio debe continuar activo.
- `/estado` debe informar que OpenRGB está desconectado.
- La aplicación no debe declarar que la iluminación está funcionando.
- La desconexión no debe detener Clima G.

## 9. Problemas de robots y GitHub Actions

### 9.1. Un workflow falla

Comprobar:

- El registro de ejecución.
- Los permisos.
- Los archivos utilizados.
- Las dependencias.
- Las variables necesarias.
- El evento que inició el workflow.

### 9.2. Un robot no se ejecuta

Posibles causas:

- Configuración incorrecta del evento.
- Workflow deshabilitado.
- Error en el archivo YAML.
- Permisos insuficientes.
- Restricciones del servicio.

### 9.3. Un análisis encuentra errores

Los resultados deben revisarse individualmente.

No se deben ignorar alertas de seguridad sin comprender su causa.

## 10. Problemas de Netlify

### 10.1. No se pueden publicar cambios

Comprobar:

- Estado del servicio.
- Créditos disponibles.
- Restricciones de la cuenta.
- Estado de los despliegues.
- Registros de publicación.

La disponibilidad de la aplicación publicada no garantiza que se puedan realizar nuevos despliegues.

### 10.2. Una Function falla

Comprobar:

- Registros de ejecución.
- Variables de entorno.
- Dependencias.
- Datos recibidos.
- Configuración de la función.

### 10.3. Netlify Blobs no responde

Se debe comprobar:

- Disponibilidad del servicio.
- Configuración de almacenamiento.
- Permisos.
- Errores de conexión.
- Operaciones de lectura y escritura.

## 11. Problemas de DuckDNS

Si el dominio no dirige correctamente al servicio esperado, comprobar:

- Nombre configurado.
- Estado de actualización.
- Dirección IP asociada.
- Configuración DNS.
- Servicio de alojamiento.

DuckDNS administra el dominio dinámico, pero no sustituye el servicio donde está alojada la aplicación.

## 12. Problemas de rendimiento

Si Clima G funciona lentamente, revisar:

- Tiempo de carga.
- Solicitudes de red.
- Recursos demasiado grandes.
- Operaciones repetidas.
- Errores de JavaScript.
- Cantidad de información procesada.
- Rendimiento de los servicios externos.

Las mejoras deben realizarse después de identificar el cuello de botella.

## 13. Problemas de seguridad

Si se detecta una posible exposición de credenciales:

1. Identificar la credencial afectada.
2. Considerarla comprometida.
3. Revocarla o sustituirla.
4. Revisar los registros.
5. Comprobar posibles usos no autorizados.
6. Corregir la causa de la exposición.

No se deben copiar secretos en Issues ni en documentación pública.

## 14. Registro de problemas conocidos

| Problema | Estado conocido |
|---|---|
| Comunicación remota con Clima G RGB | CORS y acceso a redes privadas pendientes de resolver. |
| Migración de RGB a C#/.NET 8 | Planificada, no verificada como completada. |
| Nuevos despliegues de producción en Netlify | Sujetos a las restricciones de créditos conocidas. |
| Funcionamiento integral de todos los robots | Pendiente de verificación individual. |

Esta tabla debe actualizarse cuando los problemas cambien de estado.

## 15. Registro de incidencias

Cada problema importante debería documentarse con:

- Fecha.
- Módulo afectado.
- Descripción.
- Mensaje de error.
- Causa identificada.
- Solución aplicada.
- Resultado de las pruebas.

Esto permite evitar que un problema ya resuelto vuelva a investigarse desde cero.

## 16. Principios de recuperación

1. No ocultar errores.
2. No declarar éxito sin comprobarlo.
3. Aislar el módulo afectado.
4. Proteger los datos.
5. Evitar modificaciones innecesarias.
6. Verificar las correcciones.
7. Documentar los resultados.
8. Mantener disponibles los módulos independientes.

## 17. Estado de la documentación

Esta página reúne procedimientos generales y problemas conocidos.

Los diagnósticos deben actualizarse cuando se descubran nuevos errores o se verifiquen soluciones.

---

**Clima G — Solución de Problemas**

Documentación de diagnóstico, mantenimiento y recuperación.