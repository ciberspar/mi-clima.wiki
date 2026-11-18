# Seguridad y Privacidad

## 1. Introducción

La seguridad y la privacidad son componentes fundamentales de Clima G.

La plataforma debe proteger la información que administra, evitar accesos no autorizados y garantizar que sus diferentes módulos funcionen de manera segura.

La seguridad debe aplicarse tanto a la aplicación principal como a los servicios externos, automatizaciones e integraciones locales.

## 2. Objetivos

- Proteger la información de los usuarios.
- Evitar la exposición de credenciales.
- Reducir la superficie de ataque.
- Controlar los permisos de cada componente.
- Validar la información recibida.
- Proteger las comunicaciones.
- Detectar posibles vulnerabilidades.
- Mantener la disponibilidad de los servicios.
- Evitar que un fallo comprometa toda la plataforma.

## 3. Principios de seguridad

Clima G debe seguir estos principios:

1. Privacidad desde el diseño.
2. Permisos mínimos necesarios.
3. Separación entre cliente y servidor.
4. Validación de entradas.
5. Protección de credenciales.
6. Gestión segura de errores.
7. Independencia entre módulos.
8. Transparencia sobre los datos utilizados.

## 4. Protección de credenciales

Las credenciales permiten acceder a servicios y ejecutar operaciones.

Por este motivo, deben mantenerse protegidas.

### 4.1. Secretos de GitHub

Los tokens y otras credenciales utilizadas por GitHub Actions deben almacenarse mediante GitHub Secrets o mecanismos equivalentes.

Nunca deben incluirse directamente en:

- Archivos HTML.
- Archivos JavaScript públicos.
- Archivos CSS.
- Documentación pública.
- Registros de ejecución.
- Commits del repositorio.

### 4.2. Credenciales de Netlify

Las claves privadas utilizadas por Netlify Functions deben permanecer en variables de entorno protegidas.

No deben enviarse al navegador ni publicarse en el repositorio.

### 4.3. Claves VAPID

El sistema Push utiliza claves VAPID.

La clave pública puede utilizarse para registrar suscripciones.

La clave privada debe permanecer exclusivamente en el servidor.

## 5. Seguridad de la aplicación

La aplicación debe validar los datos antes de utilizarlos.

Se deben considerar:

- Entradas del usuario.
- Parámetros de URL.
- Respuestas de servicios externos.
- Archivos recibidos.
- Datos almacenados.
- Configuraciones.

No se debe confiar automáticamente en información externa.

## 6. Seguridad de las comunicaciones

Las comunicaciones entre Clima G y sus servicios deben utilizar mecanismos adecuados de protección.

Se deben considerar:

- HTTPS para servicios remotos.
- Validación de respuestas.
- Control de errores de conexión.
- Restricciones de origen cuando correspondan.
- Protección contra solicitudes no autorizadas.

Las conexiones locales, como la integración con Clima G RGB, deben tratarse de forma diferente a las conexiones remotas.

## 7. Clima G RGB

Clima G RGB utiliza un servicio local.

Direcciones conocidas:

| Servicio | Dirección |
|---|---|
| Servicio local | `127.0.0.1:8765` |
| Ruta meteorológica | `/clima` |
| Ruta de estado | `/estado` |
| OpenRGB SDK | `127.0.0.1:6742` |

El servicio debe limitarse a las operaciones necesarias para su funcionamiento.

No debe exponer innecesariamente su interfaz de control a redes externas.

La disponibilidad de OpenRGB no debe determinar si el servicio local puede arrancar.

## 8. Seguridad de las notificaciones Push

El sistema Push debe proteger las suscripciones y las credenciales utilizadas para enviar notificaciones.

Reglas:

- No publicar endpoints de suscripción.
- No exponer claves privadas.
- Validar las solicitudes recibidas.
- Evitar notificaciones duplicadas.
- No incluir información sensible en los mensajes.
- Eliminar o gestionar suscripciones inválidas.
- Proteger el almacenamiento de Netlify Blobs.

## 9. Privacidad de los usuarios

Clima G debe utilizar únicamente los datos necesarios para proporcionar sus funciones.

Se deben aplicar los siguientes criterios:

- No recopilar información innecesaria.
- No publicar información privada.
- No compartir datos sin una finalidad legítima.
- Explicar qué permisos necesita cada función.
- Permitir que el usuario gestione los permisos del navegador.
- Evitar conservar información durante más tiempo del necesario.

## 10. Ubicación geográfica

Las funciones que utilizan ubicación deben solicitar los permisos correspondientes.

La ubicación debe utilizarse únicamente para las funciones que la necesitan.

El usuario debe poder controlar los permisos desde el navegador o dispositivo.

No debe suponerse que una ubicación está disponible cuando el usuario no la ha proporcionado o autorizado.

## 11. Dependencias externas

Clima G utiliza diferentes servicios y bibliotecas.

Cada dependencia debe evaluarse considerando:

- Su procedencia.
- Su mantenimiento.
- Su compatibilidad.
- Sus permisos.
- Sus posibles vulnerabilidades.
- Su necesidad dentro del proyecto.

No deben incorporarse dependencias innecesarias.

## 12. Seguridad de los robots

Los robots automatizados deben funcionar con permisos mínimos.

Se debe evitar:

- Publicar tokens.
- Mostrar secretos en registros.
- Ejecutar operaciones innecesarias.
- Modificar archivos fuera de su responsabilidad.
- Utilizar permisos administrativos sin justificación.

Los workflows deben revisarse cuando se incorporen nuevas tareas.

## 13. Gestión de errores

Los errores deben gestionarse sin revelar información sensible.

Los mensajes de error pueden indicar:

- Qué operación falló.
- Qué componente presentó el problema.
- Si se puede volver a intentar.
- Qué parte del servicio continúa disponible.

No deben mostrar contraseñas, tokens, claves privadas ni datos personales.

## 14. Análisis de vulnerabilidades

El proyecto contempla el uso de herramientas de análisis de seguridad como CodeQL.

Estas herramientas pueden ayudar a detectar:

- Problemas en el código.
- Patrones inseguros.
- Errores de validación.
- Posibles vulnerabilidades.
- Problemas relacionados con dependencias, según la herramienta utilizada.

Los resultados deben revisarse y corregirse cuando corresponda.

## 15. Gestión de incidentes

Ante un posible incidente de seguridad se debe:

1. Identificar el componente afectado.
2. Determinar el alcance del problema.
3. Evitar que el problema se extienda.
4. Proteger las credenciales comprometidas.
5. Corregir la causa.
6. Verificar la solución.
7. Documentar el incidente.

Si una credencial privada queda expuesta, debe considerarse comprometida y sustituirse mediante el procedimiento correspondiente.

## 16. Disponibilidad y tolerancia a fallos

La seguridad también incluye mantener los servicios disponibles.

Clima G debe evitar que un problema individual provoque la caída de toda la plataforma.

Ejemplos:

| Problema | Comportamiento esperado |
|---|---|
| Servicio meteorológico no disponible | Informar que no se pudieron obtener datos. |
| Error Push | Mantener disponibles las alertas dentro de la aplicación. |
| OpenRGB desconectado | Mantener activo el servicio RGB. |
| Robot fallido | Permitir que otros robots continúen. |
| Error en un módulo | Mantener disponibles los módulos independientes. |

## 17. Auditorías y verificaciones

Las revisiones de seguridad deben realizarse periódicamente y después de cambios importantes.

Se deben comprobar:

- Protección de secretos.
- Permisos de GitHub Actions.
- Variables de entorno.
- Dependencias.
- Validación de entradas.
- Comunicaciones.
- Almacenamiento.
- Gestión de errores.
- Configuración de servicios.

## 18. Estado del desarrollo

Esta página define los criterios de seguridad y privacidad que deben respetar los componentes de Clima G.

La existencia de estas reglas no significa que todas las verificaciones estén completadas.

Cada módulo debe revisarse y probarse individualmente.

## 19. Principios fundamentales

1. La privacidad es una prioridad.
2. Los secretos nunca deben publicarse.
3. Los permisos deben ser mínimos.
4. Los datos deben validarse.
5. Los errores no deben revelar información sensible.
6. Las integraciones deben estar controladas.
7. Los usuarios deben conservar el control de sus permisos.
8. La seguridad debe mantenerse durante todo el desarrollo.

---

**Clima G — Seguridad y Privacidad**

Documentación de protección de datos, servicios e infraestructura.