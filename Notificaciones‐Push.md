# Notificaciones Push

## 1. Introducción

El sistema de Notificaciones Push de Clima G permite enviar alertas meteorológicas a los usuarios incluso cuando la aplicación no está abierta, siempre que el navegador y el dispositivo admitan las notificaciones Push.

Su objetivo es mantener informados a los usuarios sobre nuevas alertas meteorológicas relevantes.

El sistema está diseñado para funcionar mediante servicios de notificaciones web y una infraestructura centralizada en Netlify.

## 2. Objetivos

- Enviar nuevas alertas meteorológicas.
- Permitir que los usuarios administren sus suscripciones.
- Recibir notificaciones aunque Clima G no esté abierto.
- Evitar notificaciones repetidas o innecesarias.
- Mantener protegidas las credenciales del sistema.
- Gestionar errores de entrega.
- Mantener una arquitectura independiente del navegador utilizado.

## 3. Tipos de notificaciones

Clima G utiliza las notificaciones Push para comunicar nuevas alertas meteorológicas.

### 3.1. Alertas meteorológicas

Son el motivo principal del sistema de notificaciones.

Pueden incluir información como:

- Tipo de alerta.
- Región afectada.
- Nivel de advertencia.
- Fecha de emisión.
- Información relevante.
- Vigencia, cuando esté disponible.

### 3.2. Notificaciones no permitidas por diseño

El sistema no debe enviar automáticamente:

- Mensajes de bienvenida.
- Resúmenes meteorológicos diarios.
- Notificaciones de prueba a usuarios.
- Mensajes publicitarios.
- Notificaciones sin información meteorológica relevante.

## 4. Arquitectura

La arquitectura prevista utiliza los siguientes componentes:

| Componente | Función |
|---|---|
| Clima G | Proporciona la información meteorológica. |
| Netlify Functions | Ejecuta la lógica del sistema de notificaciones. |
| Netlify Blobs | Almacena los datos necesarios para gestionar suscripciones y estado. |
| web-push | Gestiona el envío de notificaciones Push. |
| VAPID | Permite autenticar el servidor ante los servicios Push. |
| Service Worker | Recibe y gestiona las notificaciones en el navegador. |
| Navegador | Presenta las notificaciones al usuario. |

## 5. Netlify Functions

Netlify Functions es el componente encargado de ejecutar las operaciones del sistema.

Sus responsabilidades previstas son:

- Gestionar las suscripciones.
- Consultar los datos almacenados.
- Procesar nuevas alertas meteorológicas.
- Preparar los mensajes.
- Enviar las notificaciones.
- Gestionar errores de entrega.
- Actualizar el estado de las suscripciones cuando corresponda.

Netlify es el único emisor real acordado para las notificaciones Push de Clima G.

## 6. Netlify Blobs

Netlify Blobs se utiliza como almacenamiento para los datos necesarios del sistema.

Puede contener:

- Suscripciones Push.
- Identificadores de suscripciones.
- Información de gestión.
- Estado de procesamiento de alertas.
- Datos necesarios para evitar envíos duplicados.

Los datos almacenados deben gestionarse de manera segura.

## 7. web-push

La biblioteca `web-push` permite enviar notificaciones mediante los servicios Push compatibles con los navegadores.

Se utiliza desde el entorno de servidor y no debe ejecutarse exponiendo credenciales privadas al cliente.

Sus responsabilidades incluyen:

- Preparar el mensaje.
- Firmar y autenticar el envío mediante VAPID.
- Enviar la notificación al servicio Push.
- Informar errores de entrega.
- Detectar suscripciones que ya no son válidas.

## 8. Seguridad VAPID

VAPID permite identificar y autenticar al servidor que envía las notificaciones.

El sistema utiliza:

- Clave pública VAPID.
- Clave privada VAPID.
- Información de contacto del servidor, cuando corresponda.

### 8.1. Protección de claves

La clave privada VAPID debe permanecer exclusivamente en el entorno seguro de Netlify.

Nunca debe:

- Incluirse en archivos JavaScript públicos.
- Publicarse en el repositorio.
- Enviarse al navegador.
- Incorporarse en el código HTML.
- Mostrarse en registros públicos.

La clave pública puede utilizarse en el cliente para registrar una suscripción.

## 9. Suscripciones

Para recibir notificaciones, el usuario debe aceptar los permisos correspondientes y registrar una suscripción Push.

El sistema debe contemplar:

1. Comprobar la compatibilidad del navegador.
2. Solicitar permiso cuando corresponda.
3. Registrar el Service Worker.
4. Crear la suscripción Push.
5. Enviar la información necesaria al servidor.
6. Almacenar la suscripción.
7. Gestionar futuras notificaciones.

El usuario debe poder dejar de recibir notificaciones mediante la administración de su suscripción y los permisos del navegador.

## 10. Service Worker

El Service Worker permite gestionar las notificaciones incluso cuando la aplicación no está abierta.

Sus responsabilidades incluyen:

- Recibir eventos Push.
- Procesar el contenido recibido.
- Mostrar la notificación.
- Gestionar la interacción del usuario.
- Abrir Clima G cuando el usuario selecciona una notificación, según la configuración implementada.

El Service Worker debe funcionar de manera independiente de la interfaz principal.

## 11. Flujo de funcionamiento

El flujo general previsto es:

1. Clima G obtiene información meteorológica.
2. El sistema identifica una nueva alerta.
3. Se comprueba si corresponde enviar una notificación.
4. Netlify Functions procesa la alerta.
5. Se consultan las suscripciones almacenadas.
6. `web-push` prepara y envía las notificaciones.
7. El servicio Push del navegador recibe el mensaje.
8. El Service Worker procesa la notificación.
9. El navegador presenta la alerta al usuario.

## 12. Prevención de duplicados

El sistema debe evitar enviar varias notificaciones por una misma alerta.

Para ello, debe contemplar:

- Identificación de alertas.
- Registro de alertas procesadas.
- Control de eventos repetidos.
- Validación del estado de procesamiento.
- Gestión de reintentos.

Una alerta ya procesada no debe volver a notificarse sin una razón válida.

## 13. Gestión de errores

El sistema debe contemplar diferentes situaciones:

| Situación | Comportamiento esperado |
|---|---|
| Permiso denegado | No intentar mostrar notificaciones al usuario. |
| Navegador incompatible | Informar que Push no está disponible. |
| Suscripción inválida | Marcarla para su eliminación o limpieza. |
| Error de envío | Registrar el error y gestionar el reintento cuando corresponda. |
| Netlify no disponible | No declarar el envío como exitoso. |
| Error de almacenamiento | Informar el problema y evitar perder el estado silenciosamente. |

Los errores del sistema de notificaciones no deben detener el funcionamiento general de Clima G.

## 14. Privacidad

Las suscripciones Push contienen información técnica necesaria para entregar notificaciones.

Clima G debe:

- Proteger los datos de suscripción.
- Evitar publicar endpoints privados.
- No almacenar información innecesaria.
- No compartir suscripciones con terceros ajenos al servicio.
- Permitir que el usuario revoque los permisos.
- Evitar incluir información sensible en las notificaciones.

## 15. Independencia del sistema

El sistema de notificaciones debe funcionar como un módulo independiente.

Un error en las notificaciones no debe impedir:

- Consultar el clima.
- Utilizar los mapas.
- Consultar las alertas dentro de la aplicación.
- Utilizar Clima G RGB.
- Acceder a la configuración.

## 16. Pruebas

Antes de considerar terminado el sistema, deben verificarse:

- Registro de suscripciones.
- Almacenamiento de suscripciones.
- Envío de nuevas alertas.
- Recepción con la aplicación abierta.
- Recepción con la aplicación cerrada.
- Gestión de permisos.
- Eliminación de suscripciones inválidas.
- Prevención de duplicados.
- Protección de claves VAPID.
- Gestión de errores de Netlify.

## 17. Estado del desarrollo

El sistema tiene definida una arquitectura basada en Netlify Functions, Netlify Blobs, `web-push` y VAPID.

La implementación y el funcionamiento de cada componente deben verificarse mediante pruebas antes de considerarlos terminados.

Netlify es el único emisor real acordado para las notificaciones Push de Clima G.

## 18. Principios de diseño

1. Las notificaciones deben ser relevantes.
2. Solo se notifican nuevas alertas meteorológicas.
3. La clave privada VAPID nunca se expone al cliente.
4. Los errores Push no deben detener Clima G.
5. Las suscripciones deben gestionarse de forma segura.
6. No deben generarse notificaciones duplicadas.
7. El usuario debe mantener el control de los permisos.
8. El sistema debe ser verificable y mantenible.

---

**Clima G — Sistema de Notificaciones Push**

**Documentación técnica del proyecto.**