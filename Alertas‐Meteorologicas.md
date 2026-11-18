# Alertas meteorológicas

## 1. Introducción

El sistema de alertas meteorológicas permite gestionar información sobre eventos y condiciones meteorológicas importantes.

Su objetivo es presentar alertas verificables y facilitar que los demás componentes de Clima G puedan utilizarlas.

## 2. Objetivos

- Obtener alertas desde fuentes configuradas.
- Validar su contenido.
- Identificar novedades.
- Evitar duplicaciones.
- Detectar alertas vencidas.
- Informar de errores de disponibilidad.

## 3. Información de una alerta

Cuando la fuente proporcione estos campos, una alerta puede incluir:

| Campo | Descripción |
|---|---|
| Identificador | Identificación de la alerta |
| Título | Nombre del evento |
| Descripción | Información disponible |
| Fuente | Organismo o servicio de origen |
| Inicio | Inicio de validez |
| Finalización | Fin de validez |
| Zona | Área geográfica afectada |
| Severidad | Clasificación proporcionada por la fuente |
| Actualización | Fecha de modificación |

No se deben inventar campos que la fuente no proporcione.

## 4. Procesamiento

El proceso debe contemplar:

1. Obtener información de la fuente.
2. Validar la respuesta.
3. Identificar las alertas.
4. Comparar con los registros anteriores.
5. Detectar novedades.
6. Actualizar el estado.
7. Informar a los componentes correspondientes.

## 5. Detección de novedades

Una alerta nueva debe distinguirse de una alerta ya procesada.

El sistema debe utilizar identificadores estables cuando estén disponibles.

Cuando una fuente modifique una alerta existente, debe determinarse si corresponde actualizarla o comunicar una novedad.

## 6. Estados

Una alerta puede encontrarse en diferentes estados:

- Nueva.
- Activa.
- Actualizada.
- Finalizada.
- No disponible.
- Pendiente de validación.

La clasificación debe respetar la información de origen.

## 7. Integración con otros componentes

### Aplicación principal

Muestra la información de las alertas.

### Notificaciones Push

Comunica alertas nuevas cuando se cumplen las condiciones de envío.

### Clima G RGB

Puede utilizar alertas nuevas para activar indicadores luminosos.

### Automatizaciones

Pueden comprobar la disponibilidad y consistencia del sistema.

## 8. Prevención de duplicaciones

El sistema debe evitar:

- Repetir la misma alerta sin cambios.
- Notificar eventos ya procesados.
- Tratar una actualización como una alerta completamente nueva sin comprobarla.
- Generar alertas a partir de datos inválidos.

## 9. Errores

Cuando una fuente no responda:

- No inventar alertas.
- No interpretar una respuesta vacía como prueba de que no existen alertas.
- Registrar el error.
- Mantener diferenciada la información anterior.
- Recuperar el procesamiento cuando vuelva a estar disponible.

## 10. Seguridad

Los datos recibidos deben validarse antes de utilizarlos.

Las solicitudes y respuestas deben manejarse sin exponer credenciales ni información privada.

## 11. Pruebas

Se deben comprobar:

- Alerta nueva.
- Alerta repetida.
- Alerta actualizada.
- Alerta vencida.
- Respuesta vacía.
- Error de conexión.
- Datos incompletos.
- Recuperación del servicio.

## 12. Estado

En desarrollo. La disponibilidad debe comprobarse con las fuentes y funciones reales del repositorio.