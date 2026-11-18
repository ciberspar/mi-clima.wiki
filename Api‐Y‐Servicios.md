# API y Servicios

## 1. Introducción

Clima G utiliza diferentes servicios para obtener, procesar, almacenar y presentar información.

Las API permiten que los distintos componentes se comuniquen entre sí y con servicios externos.

Esta documentación establece cómo deben organizarse las integraciones, qué responsabilidades tiene cada servicio y cómo deben gestionarse las comunicaciones.

## 2. Objetivos

- Documentar las API utilizadas.
- Identificar los servicios disponibles.
- Separar las comunicaciones locales y remotas.
- Mantener interfaces organizadas.
- Validar las solicitudes y respuestas.
- Gestionar errores de comunicación.
- Evitar dependencias innecesarias.
- Facilitar futuras integraciones.

## 3. Arquitectura de servicios

Los servicios de Clima G se organizan en cuatro categorías:

| Categoría | Función |
|---|---|
| Servicios internos | Comunicación entre módulos de Clima G. |
| Servicios externos | Obtención de información de otros sistemas. |
| Servicios locales | Comunicación con programas instalados en el dispositivo. |
| Servicios de servidor | Operaciones ejecutadas mediante Netlify Functions. |

Cada servicio debe tener una responsabilidad definida.

## 4. Servicios meteorológicos

Clima G utiliza sus fuentes meteorológicas existentes para obtener información.

Los servicios meteorológicos pueden proporcionar:

- Condiciones actuales.
- Información meteorológica.
- Pronósticos.
- Datos necesarios para las alertas.
- Información para los mapas.

Las fuentes deben mantenerse documentadas en la página:

`Fuentes-Meteorogicas`

No deben incorporarse proveedores meteorológicos nuevos sin una decisión explícita del proyecto.

## 5. Servicios geográficos

Los servicios geográficos permiten representar información sobre mapas.

Pueden intervenir en:

- Visualización de ubicaciones.
- Coordenadas.
- Marcadores.
- Regiones.
- Capas geográficas.
- Información de fenómenos naturales.

Cada fuente debe utilizarse únicamente para la información que le corresponde.

### 5.1. USGS

USGS es una fuente externa aprobada para la capa específica de terremotos.

Su utilización debe mantenerse separada de los servicios meteorológicos.

## 6. API de alertas meteorológicas

El sistema de alertas utiliza información meteorológica para presentar advertencias relevantes.

Sus operaciones deben contemplar:

- Consulta de alertas.
- Validación de datos.
- Organización de resultados.
- Identificación de regiones afectadas.
- Presentación de vigencia.
- Gestión de errores.

La disponibilidad de las alertas dentro de Clima G no debe depender de que las notificaciones Push estén funcionando.

## 7. API de Notificaciones Push

El sistema Push utiliza servicios de servidor.

Componentes:

- Netlify Functions.
- Netlify Blobs.
- `web-push`.
- VAPID.
- Service Worker.

Sus responsabilidades incluyen:

- Registrar suscripciones.
- Gestionar suscripciones existentes.
- Procesar nuevas alertas.
- Evitar notificaciones duplicadas.
- Enviar notificaciones.
- Gestionar errores.

Netlify es el único emisor real acordado para las notificaciones Push.

Las rutas concretas deben documentarse a partir de las funciones existentes en el repositorio.

## 8. API de Clima G RGB

Clima G RGB utiliza un servicio local para comunicarse con OpenRGB.

### 8.1. Dirección del servicio

`http://127.0.0.1:8765`

### 8.2. Rutas conocidas

| Ruta | Función |
|---|---|
| `/clima` | Comunicación relacionada con información meteorológica y RGB. |
| `/estado` | Consulta del estado del servicio. |

### 8.3. OpenRGB SDK

Dirección local conocida:

`127.0.0.1:6742`

El servicio debe poder arrancar aunque OpenRGB no esté disponible.

Cuando OpenRGB esté desconectado, `/estado` debe informar esa condición.

### 8.4. Comunicación desde el navegador

La comunicación desde una aplicación remota hacia un servicio local puede verse limitada por:

- CORS.
- Private Network Access.
- Políticas de seguridad del navegador.
- Permisos de conexión.

La compatibilidad debe verificarse en los navegadores utilizados.

## 9. Servicios de Netlify

Netlify proporciona infraestructura para ejecutar operaciones de servidor.

Los componentes conocidos incluyen:

| Componente | Responsabilidad |
|---|---|
| Netlify Functions | Ejecución de operaciones de servidor. |
| Netlify Blobs | Almacenamiento de datos. |
| Variables de entorno | Configuración y protección de secretos. |

Las funciones deben validar las solicitudes y devolver respuestas coherentes.

## 10. Formato de las respuestas

Las API que utilizan JSON deberían mantener estructuras consistentes.

Ejemplo ilustrativo de respuesta correcta:

    {
      "success": true,
      "data": {},
      "error": null
    }

Ejemplo ilustrativo de error:

    {
      "success": false,
      "data": null,
      "error": {
        "code": "SERVICE_UNAVAILABLE",
        "message": "El servicio no está disponible."
      }
    }

Estos ejemplos representan un formato recomendado, no una confirmación de que todos los servicios actuales utilicen exactamente esta estructura.

## 11. Gestión de errores

Cada servicio debe contemplar:

- Tiempo de espera.
- Respuestas inválidas.
- Errores de conexión.
- Servicios no disponibles.
- Datos incompletos.
- Respuestas inesperadas.
- Errores de autenticación.

Los errores deben poder identificarse sin exponer información sensible.

## 12. Seguridad de las API

Las integraciones deben seguir estas reglas:

1. Validar los datos recibidos.
2. Proteger las credenciales.
3. Evitar exponer claves privadas.
4. Utilizar HTTPS en comunicaciones remotas.
5. Limitar los permisos.
6. Controlar las solicitudes.
7. Evitar información sensible en los registros.
8. No confiar automáticamente en servicios externos.

## 13. Rendimiento y disponibilidad

Los servicios deben diseñarse para evitar solicitudes innecesarias.

Se recomienda:

- Reutilizar datos cuando corresponda.
- Evitar consultas repetidas.
- Gestionar tiempos de espera.
- Separar operaciones independientes.
- Controlar los errores.
- Evitar bloquear la interfaz.

La caída de un servicio externo no debería detener toda la aplicación.

## 14. Documentación de endpoints

Cada endpoint debe documentarse con los siguientes datos:

| Campo | Descripción |
|---|---|
| Nombre | Identificación del endpoint. |
| Método | GET, POST, PUT, DELETE u otro. |
| Ruta | Dirección utilizada. |
| Entrada | Parámetros o datos recibidos. |
| Salida | Formato de respuesta. |
| Autenticación | Requisitos de acceso. |
| Errores | Posibles respuestas de error. |
| Estado | Implementado, pendiente o retirado. |

No deben agregarse rutas ficticias al inventario de API.

## 15. Pruebas

Antes de considerar estable una API deben verificarse:

- Solicitudes válidas.
- Solicitudes inválidas.
- Respuestas esperadas.
- Errores de conexión.
- Datos incompletos.
- Seguridad.
- Compatibilidad.
- Comportamiento ante servicios desconectados.

## 16. Estado del desarrollo

Las integraciones conocidas incluyen:

- Servicios meteorológicos existentes.
- Servicios geográficos.
- USGS para terremotos.
- Netlify Functions.
- Netlify Blobs.
- `web-push`.
- Clima G RGB.
- OpenRGB SDK.

La lista no implica que todos los endpoints estén completamente implementados o disponibles.

Las rutas y contratos deben verificarse directamente en el código antes de considerarlos definitivos.

## 17. Principios fundamentales

1. Cada servicio tiene una responsabilidad.
2. Las API deben ser documentadas.
3. Las respuestas deben ser coherentes.
4. Los errores deben gestionarse.
5. Los secretos deben permanecer protegidos.
6. Los servicios deben ser independientes.
7. Las integraciones deben verificarse.
8. No deben inventarse endpoints.
9. Las fuentes deben respetar las decisiones del proyecto.

---

**Clima G — API y Servicios**

Documentación técnica de comunicaciones e integraciones.