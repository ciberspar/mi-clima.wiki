# Instalación y Despliegue

## 1. Introducción

Clima G utiliza una infraestructura basada en GitHub y Netlify para mantener su código, ejecutar automatizaciones y publicar la aplicación.

Esta página documenta la organización del despliegue, los servicios utilizados y los procedimientos necesarios para mantener el proyecto.

## 2. Objetivos

- Documentar cómo se publica Clima G.
- Mantener organizado el proceso de despliegue.
- Separar desarrollo y producción.
- Proteger las credenciales.
- Facilitar futuras actualizaciones.
- Detectar errores durante las publicaciones.
- Evitar interrupciones innecesarias.

## 3. Infraestructura

Los servicios principales conocidos son:

| Servicio | Responsabilidad |
|---|---|
| GitHub | Código fuente, historial y automatizaciones. |
| GitHub Actions | Ejecución de workflows. |
| Netlify | Alojamiento y funciones de servidor. |
| DuckDNS | Gestión del dominio dinámico configurado. |

Cada servicio cumple una función específica dentro de la infraestructura.

## 4. Repositorio

Repositorio principal:

`https://github.com/ciberspar/mi-clima`

El repositorio contiene el código de Clima G, sus recursos, scripts y configuraciones.

La estructura conocida incluye:

- `docs/`
- `.github/workflows/`
- `scripts/`
- `netlify/functions/`

La estructura puede ampliarse cuando se incorporen nuevos módulos.

## 5. GitHub

GitHub es el centro de desarrollo del proyecto.

Se utiliza para:

- Almacenar el código.
- Administrar cambios.
- Mantener documentación.
- Revisar modificaciones.
- Gestionar incidencias.
- Ejecutar automatizaciones.

Los cambios importantes deben revisarse antes de incorporarse a la versión de producción.

## 6. GitHub Actions

GitHub Actions permite ejecutar tareas automatizadas.

Puede utilizarse para:

- Ejecutar pruebas.
- Analizar el código.
- Comprobar archivos.
- Generar informes.
- Ejecutar scripts.
- Realizar tareas programadas.

Los resultados deben revisarse en el historial de ejecuciones.

Una ejecución correcta no garantiza por sí sola que toda la aplicación funcione correctamente.

## 7. Netlify

Netlify proporciona infraestructura para alojar la aplicación y ejecutar funciones de servidor.

En Clima G se utiliza para:

- Publicación de la aplicación.
- Ejecución de Netlify Functions.
- Gestión de variables de entorno.
- Almacenamiento mediante Netlify Blobs.
- Envío de notificaciones Push.

La configuración de cada función debe mantenerse separada de los archivos públicos del sitio.

## 8. Netlify Functions

Las funciones de Netlify ejecutan operaciones que necesitan infraestructura de servidor.

Entre sus responsabilidades previstas se encuentran:

- Gestión de suscripciones Push.
- Procesamiento de alertas.
- Comunicación con servicios de almacenamiento.
- Envío de notificaciones mediante `web-push`.

Las claves privadas y otros secretos deben permanecer en variables de entorno protegidas.

## 9. DuckDNS

DuckDNS se utiliza para gestionar el dominio dinámico configurado para Clima G.

Su función es facilitar el acceso mediante un nombre de dominio que puede actualizarse cuando cambia la dirección IP correspondiente.

DuckDNS no sustituye el alojamiento de la aplicación ni ejecuta las funciones de Netlify.

## 10. Proceso de despliegue

El procedimiento general de publicación contempla:

1. Preparar los cambios.
2. Revisar los archivos modificados.
3. Comprobar que no se incluyeron secretos.
4. Ejecutar las pruebas disponibles.
5. Revisar los resultados de GitHub Actions.
6. Incorporar los cambios al repositorio.
7. Comprobar el estado del servicio de alojamiento.
8. Publicar cuando el servicio permita nuevos despliegues.
9. Verificar la aplicación publicada.

No debe considerarse terminada una publicación hasta comprobar el resultado.

## 11. Desarrollo y producción

Es importante distinguir entre el entorno de desarrollo y el entorno de producción.

### 11.1. Desarrollo

Se utiliza para:

- Crear nuevas funciones.
- Corregir errores.
- Probar modificaciones.
- Revisar integraciones.
- Preparar actualizaciones.

### 11.2. Producción

Es la versión disponible para los usuarios.

Debe mantenerse estable y no recibir modificaciones sin las comprobaciones necesarias.

## 12. Variables de entorno

Las variables de entorno permiten configurar servicios sin incorporar credenciales directamente al código.

Pueden contener:

- Claves privadas.
- Tokens.
- Configuración de servicios.
- Parámetros de funcionamiento.

Los valores sensibles deben almacenarse mediante los mecanismos seguros de cada plataforma.

## 13. Verificación posterior

Después de un despliegue deben comprobarse:

- Acceso a la aplicación.
- Carga de recursos.
- Navegación.
- Funcionamiento de los mapas.
- Consulta de alertas.
- Servicios disponibles.
- Funciones de servidor.
- Registro de errores.

También deben revisarse las funciones que dependen de servicios externos.

## 14. Gestión de errores

Los problemas de despliegue pueden producirse por:

- Errores de compilación.
- Configuración incorrecta.
- Archivos faltantes.
- Dependencias incompatibles.
- Variables de entorno ausentes.
- Problemas de infraestructura.
- Límites del servicio de alojamiento.

Los errores deben investigarse antes de volver a publicar.

## 15. Disponibilidad de Netlify

La capacidad de publicar nuevas versiones depende del estado de la cuenta y de los límites de infraestructura.

Durante el estado operativo conocido del proyecto, Netlify informó que los créditos operativos estaban activos, pero las publicaciones de producción y los Agent Runners estaban pausados.

Por lo tanto, no debe suponerse que una actualización puede publicarse mientras esa restricción continúe.

La disponibilidad debe comprobarse antes de planificar un nuevo despliegue.

## 16. Seguridad del despliegue

Antes de publicar una actualización se debe comprobar:

- Que no existan credenciales en el código.
- Que las variables sensibles estén protegidas.
- Que las dependencias sean necesarias.
- Que los permisos sean adecuados.
- Que los archivos públicos no contengan información privada.
- Que las funciones de servidor validen sus solicitudes.

## 17. Recuperación ante errores

Si una actualización presenta problemas:

1. Identificar la versión afectada.
2. Consultar los registros disponibles.
3. Determinar qué componente falló.
4. Corregir el problema.
5. Comprobar nuevamente los cambios.
6. Recuperar una versión estable cuando sea necesario y posible.
7. Verificar el funcionamiento posterior.

La recuperación debe evitar la pérdida de configuraciones y datos importantes.

## 18. Estado del desarrollo

La infraestructura conocida utiliza GitHub, GitHub Actions, Netlify y DuckDNS.

La disponibilidad de los despliegues depende de las condiciones actuales de los servicios.

Los procedimientos de esta página describen el proceso general y deben actualizarse cuando cambie la infraestructura.

## 19. Principios fundamentales

1. GitHub mantiene el código fuente.
2. GitHub Actions ejecuta automatizaciones.
3. Netlify proporciona alojamiento y funciones de servidor.
4. DuckDNS gestiona el dominio dinámico configurado.
5. Los secretos nunca deben publicarse.
6. Cada actualización debe verificarse.
7. Los errores deben investigarse antes de repetir un despliegue.
8. La producción debe mantenerse estable.

---

**Clima G — Instalación y Despliegue**

Documentación técnica de infraestructura y publicación.