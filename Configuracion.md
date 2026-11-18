# Configuración de Clima G

## 1. Introducción

Esta página documenta los criterios de configuración de Clima G, incluyendo las preferencias de usuario, los permisos del navegador, la ubicación y los servicios complementarios.

La configuración puede variar según la versión de la aplicación.

## 2. Configuración general

La configuración general reúne las preferencias que determinan cómo se presenta y utiliza la aplicación.

Los ajustes deben estar organizados y no deben interferir con el funcionamiento de los componentes meteorológicos.

## 3. Ubicación

Clima G puede utilizar la ubicación del dispositivo para seleccionar información meteorológica correspondiente a la zona del usuario.

### 3.1. Ubicación precisa

Cuando el navegador y el dispositivo lo permiten, se puede solicitar acceso a la ubicación.

El usuario debe autorizar expresamente este permiso.

### 3.2. Ubicación alternativa

Cuando la ubicación precisa no está disponible, se pueden utilizar los mecanismos alternativos que estén implementados.

Una ubicación aproximada nunca debe presentarse como una posición GPS exacta.

### 3.3. Errores de ubicación

Se deben contemplar:

- Permiso denegado.
- Ubicación no disponible.
- Tiempo de espera agotado.
- Error del proveedor.
- Información incompleta.

La aplicación debe continuar ofreciendo las funciones que no dependan de la ubicación.

## 4. Permisos del navegador

Algunas funciones necesitan permisos específicos.

| Permiso | Utilización |
|---|---|
| Ubicación | Selección de zona meteorológica |
| Notificaciones | Recepción de alertas Push |
| Acceso a servicios locales | Comunicación con RGB, cuando corresponda |

Los permisos deben solicitarse únicamente cuando sean necesarios.

## 5. Notificaciones

La configuración de notificaciones debe contemplar:

- Compatibilidad con Push.
- Disponibilidad del Service Worker.
- Existencia de una suscripción válida.
- Comunicación con el servidor.
- Respuesta del servicio de envío.

Las notificaciones no deben activarse de manera engañosa ni enviarse sin una condición válida.

## 6. Servicios locales

Clima G RGB utiliza un servicio local.

| Parámetro | Valor |
|---|---|
| Dirección | 127.0.0.1 |
| Puerto | 8765 |
| Ruta meteorológica | /clima |
| Ruta de estado | /estado |

Los navegadores pueden restringir las solicitudes desde páginas HTTPS hacia servicios locales HTTP.

La compatibilidad debe comprobarse en cada navegador.

## 7. Almacenamiento local

La aplicación puede utilizar almacenamiento del navegador para conservar preferencias.

Los datos almacenados deben:

- Tener una finalidad definida.
- Poder recuperarse correctamente.
- Evitar duplicaciones.
- Mantener formatos compatibles.
- Gestionar valores inexistentes o inválidos.

No se deben almacenar claves privadas ni secretos del servidor en el navegador.

## 8. Publicación

El directorio de publicación utilizado por Netlify es `docs/`.

La configuración de dominios y DNS se documenta en la página correspondiente.

## 9. Recuperación ante errores

Cuando una preferencia no pueda cargarse correctamente, la aplicación debe utilizar valores predeterminados seguros cuando corresponda.

Un error de configuración de una función no debe deshabilitar automáticamente las demás.

## 10. Seguridad

- No almacenar secretos en el navegador.
- No solicitar permisos innecesarios.
- Validar los valores de configuración.
- No confiar en datos modificables por el cliente.
- Utilizar HTTPS para servicios remotos.
- Controlar las conexiones a servicios locales.

## 11. Diagnóstico

Cuando una configuración no funcione, comprobar:

1. La versión de la aplicación.
2. Los permisos del navegador.
3. La conexión a Internet.
4. El estado del servicio relacionado.
5. Los errores de la consola.
6. La respuesta de las solicitudes de red.

## 12. Estado

La configuración debe documentarse a medida que se incorporen y validen nuevas opciones.