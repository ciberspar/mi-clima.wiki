# Fuentes meteorológicas

## 1. Introducción

Las fuentes meteorológicas proporcionan los datos utilizados por Clima G.

La confiabilidad de la aplicación depende de la correcta obtención, validación y presentación de estos datos.

Clima G debe conservar las fuentes que forman parte de su arquitectura y evitar incorporar proveedores nuevos sin aprobación.

## 2. Objetivos

El sistema debe:

- Obtener información meteorológica.
- Validar las respuestas.
- Identificar errores.
- Mantener la procedencia de los datos.
- Evitar duplicaciones.
- Diferenciar información actual de información antigua.
- Permitir la recuperación cuando una fuente vuelva a estar disponible.

## 3. Tipos de información

Según las capacidades de las fuentes configuradas, Clima G puede gestionar:

### 3.1. Temperatura

Información relacionada con la temperatura registrada o estimada.

### 3.2. Condiciones meteorológicas

Información sobre nubosidad, precipitaciones y otras condiciones.

### 3.3. Viento

Información relativa a la velocidad y dirección del viento, cuando esté disponible.

### 3.4. Humedad

Información sobre la humedad atmosférica.

### 3.5. Pronósticos

Información meteorológica correspondiente a períodos futuros.

### 3.6. Alertas

Avisos meteorológicos emitidos por las fuentes correspondientes.

No todas las fuentes proporcionan necesariamente todos estos datos.

## 4. Recepción de información

El proceso de recepción debe contemplar:

1. Solicitud a la fuente.
2. Recepción de la respuesta.
3. Comprobación del estado HTTP.
4. Validación del formato.
5. Comprobación de los campos necesarios.
6. Identificación de la fecha de los datos.
7. Preparación para su utilización.
8. Comunicación de errores cuando corresponda.

## 5. Validación

Se deben comprobar:

- Formato esperado.
- Campos obligatorios.
- Tipos de datos.
- Valores numéricos.
- Fechas.
- Unidades.
- Identificación de la fuente.

Los valores imposibles o incompletos deben gestionarse sin convertirlos silenciosamente en información real.

## 6. Datos antiguos

Clima G debe diferenciar entre:

- Datos actuales.
- Datos anteriores.
- Datos sin verificar.
- Datos no disponibles.

Una información anterior puede conservarse para referencia si se identifica claramente su antigüedad.

No debe presentarse como una actualización reciente.

## 7. Fallos de conexión

Los fallos pueden producirse por:

- Problemas de red.
- Tiempo de espera agotado.
- Errores del servidor.
- Límites de solicitudes.
- Respuestas inválidas.
- Cambios en la API.

El sistema debe registrar el problema y permitir que los demás componentes continúen funcionando cuando sea posible.

## 8. Reintentos

Los reintentos deben ser controlados.

No se deben realizar solicitudes infinitas ni generar tráfico innecesario.

La estrategia debe considerar el tipo de error, el tiempo de espera, la disponibilidad del servicio y la frecuencia de actualización.

## 9. Integración

Las fuentes meteorológicas pueden alimentar:

- Panel meteorológico.
- Sistema de mapas.
- Sistema de alertas.
- Notificaciones Push.
- Clima G RGB.
- Informes automatizados.

Cada componente debe utilizar información validada.

## 10. Procedencia

La documentación de cada fuente debe incluir:

- Nombre.
- Tipo de información.
- Servicio o API utilizada.
- Formato de respuesta.
- Frecuencia de actualización.
- Limitaciones conocidas.

## 11. Restricciones

No se deben incorporar proveedores nuevos sin aprobación.

Tampoco se debe sustituir una fuente existente automáticamente cuando se produzca un error si eso puede cambiar la procedencia o el significado de los datos.

## 12. Seguridad

Las claves de acceso, cuando existan, deben protegerse y mantenerse fuera del código público.

## 13. Pruebas

Las pruebas deben contemplar:

- Respuesta correcta.
- Respuesta vacía.
- Respuesta incompleta.
- Error HTTP.
- Tiempo de espera.
- Datos antiguos.
- Formatos incorrectos.
- Recuperación después de un fallo.

## 14. Estado

La documentación de proveedores y sus integraciones debe mantenerse sincronizada con las implementaciones reales del repositorio.