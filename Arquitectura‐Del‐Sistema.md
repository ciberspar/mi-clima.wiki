# Arquitectura del Sistema

## 1. Introducción

Clima G está diseñado como una plataforma meteorológica modular que integra diferentes herramientas, servicios y sistemas de información.

Su arquitectura busca ofrecer una aplicación organizada, escalable, mantenible y resistente a fallos.

Cada módulo tiene responsabilidades específicas y debe poder funcionar de manera independiente siempre que sea posible.

## 2. Objetivos de arquitectura

- Separar las responsabilidades de cada módulo.
- Evitar dependencias innecesarias.
- Facilitar futuras ampliaciones.
- Mantener la estabilidad de la aplicación.
- Proteger los datos y las credenciales.
- Permitir el mantenimiento independiente.
- Facilitar las pruebas y el diagnóstico.
- Evitar que un error individual afecte a toda la plataforma.

## 3. Componentes principales

Clima G se organiza alrededor de los siguientes módulos:

| Módulo | Responsabilidad |
|---|---|
| Aplicación | Interfaz principal y navegación. |
| Mapas | Visualización de información geográfica y meteorológica. |
| Capas | Organización de los datos mostrados en los mapas. |
| Alertas meteorológicas | Consulta y presentación de alertas. |
| Notificaciones Push | Comunicación de nuevas alertas. |
| Clima G RGB | Integración con iluminación RGB compatible. |
| Robots Esclavos | Automatización de tareas. |
| Configuración | Administración de preferencias. |
| Servicios | Comunicación con las fuentes y componentes externos. |

## 4. Arquitectura general

La plataforma se divide en varias capas.

### 4.1. Capa de presentación

Es la parte que utiliza directamente el usuario.

Incluye:

- Pantalla principal.
- Navegación.
- Mapas.
- Paneles meteorológicos.
- Alertas.
- Configuración.
- Controles de la aplicación.

Esta capa debe mostrar información de manera clara y no encargarse directamente de gestionar secretos del servidor.

### 4.2. Capa de lógica

Contiene las reglas necesarias para procesar la información.

Sus responsabilidades incluyen:

- Organizar los datos.
- Validar información.
- Gestionar estados.
- Coordinar módulos.
- Controlar errores.
- Preparar información para su presentación.

### 4.3. Capa de servicios

Permite la comunicación entre Clima G y otros sistemas.

Puede incluir:

- Servicios meteorológicos existentes.
- Servicios geográficos.
- Servicios de alertas.
- Netlify Functions.
- Servicios locales de Clima G RGB.

Cada integración debe tener una función definida y documentada.

### 4.4. Capa de automatización

Está formada por los robots y workflows.

Sus responsabilidades incluyen:

- Ejecutar tareas programadas.
- Analizar el repositorio.
- Comprobar el código.
- Actualizar componentes.
- Generar informes.
- Facilitar el mantenimiento.

## 5. Arquitectura de mapas

El sistema de mapas utiliza módulos independientes para organizar la información geográfica.

Sus componentes principales son:

- Mapa principal.
- Controles.
- Capas.
- Marcadores.
- Fuentes de información.
- Gestión de errores.

El mapa debe reutilizar los datos y servicios que Clima G ya utiliza.

No debe introducir proveedores meteorológicos adicionales sin una decisión explícita del proyecto.

Las fuentes externas aprobadas para capas específicas, como USGS para terremotos, deben mantenerse limitadas a su función correspondiente.

## 6. Arquitectura de alertas

El módulo de alertas permite consultar y presentar información meteorológica relevante.

Debe encargarse de:

- Obtener las alertas disponibles.
- Organizar la información.
- Presentar las regiones afectadas.
- Mostrar los períodos de vigencia disponibles.
- Gestionar errores de consulta.

La consulta de alertas dentro de la aplicación debe seguir siendo independiente del sistema Push.

## 7. Arquitectura de Notificaciones Push

El sistema Push utiliza una infraestructura de servidor.

Componentes previstos:

- Netlify Functions.
- Netlify Blobs.
- Biblioteca web-push.
- Claves VAPID.
- Service Worker.
- Navegador del usuario.

Netlify es el único emisor real acordado para las notificaciones Push.

La clave privada VAPID debe permanecer protegida en el servidor.

## 8. Arquitectura de Clima G RGB

Clima G RGB conecta la aplicación con un servicio local encargado de comunicarse con OpenRGB.

Direcciones conocidas:

| Servicio | Dirección |
|---|---|
| Servicio local | `127.0.0.1:8765` |
| Ruta de clima | `/clima` |
| Ruta de estado | `/estado` |
| OpenRGB SDK | `127.0.0.1:6742` |

El servicio local debe poder arrancar aunque OpenRGB no esté disponible.

En ese caso, debe informar que la conexión RGB no está disponible sin detener el servicio.

La implementación actual utiliza Python. Una migración a C#/.NET 8 es una posibilidad de desarrollo, no una migración que deba considerarse terminada.

## 9. Arquitectura de automatización

Los robots ejecutan tareas independientes mediante los mecanismos configurados en GitHub Actions y otros servicios.

Sus responsabilidades incluyen:

- Análisis de seguridad.
- Comprobaciones de rendimiento.
- Procesamiento de alertas.
- Informes.
- Actualizaciones RGB.
- Gestión de incidencias.

Cada robot debe tener permisos mínimos y una gestión independiente de errores.

## 10. Comunicación entre módulos

Los módulos deben comunicarse mediante interfaces y servicios definidos.

Principios:

1. Evitar dependencias circulares.
2. Validar los datos recibidos.
3. Controlar los errores de comunicación.
4. Evitar bloquear la interfaz.
5. Separar operaciones locales y remotas.
6. Documentar las rutas y formatos utilizados.
7. No compartir secretos con módulos públicos.

## 11. Gestión de fallos

Clima G debe evitar que un error localizado provoque la caída completa de la plataforma.

Ejemplos:

| Fallo | Comportamiento esperado |
|---|---|
| Error del mapa | La navegación principal continúa disponible. |
| Fuente meteorológica no disponible | Informar que los datos no pudieron obtenerse. |
| Error Push | La consulta de alertas continúa funcionando. |
| OpenRGB desconectado | El servicio RGB continúa activo. |
| Robot fallido | Los demás robots pueden continuar. |
| Error de configuración | Informar el problema sin ocultarlo. |

## 12. Seguridad

La arquitectura debe contemplar:

- Validación de entradas.
- Protección de credenciales.
- Permisos mínimos.
- Comunicación segura cuando corresponda.
- Separación entre cliente y servidor.
- Gestión de errores sin revelar información sensible.
- Dependencias controladas.

Los secretos nunca deben almacenarse en archivos públicos del repositorio.

## 13. Rendimiento

La plataforma debe utilizar los recursos de manera eficiente.

Se deben considerar:

- Carga progresiva de módulos.
- Evitar solicitudes innecesarias.
- Reutilización de información cuando sea apropiado.
- Separación de tareas pesadas.
- Gestión de errores de red.
- Reducción de operaciones repetidas.

## 14. Escalabilidad

La arquitectura debe permitir incorporar nuevas funciones sin reconstruir todo el sistema.

Las futuras ampliaciones deben respetar:

- La independencia de los módulos.
- Las interfaces existentes.
- La compatibilidad.
- La seguridad.
- La documentación.
- Las pruebas automatizadas.

## 15. Despliegue

Clima G utiliza diferentes servicios para alojar y mantener sus componentes.

La configuración conocida incluye:

- GitHub para el repositorio y las automatizaciones.
- Netlify para el alojamiento y las funciones del servidor.
- DuckDNS para el dominio configurado.

La disponibilidad de nuevas publicaciones depende del estado y los límites de los servicios utilizados.

## 16. Pruebas de arquitectura

Antes de considerar estable una modificación importante, deben verificarse:

- Comunicación entre módulos.
- Funcionamiento independiente.
- Gestión de errores.
- Protección de secretos.
- Compatibilidad de interfaces.
- Rendimiento.
- Comportamiento ante servicios desconectados.
- Funcionamiento de los despliegues.

## 17. Estado del desarrollo

La arquitectura describe la organización y las decisiones técnicas del proyecto.

No todos los módulos tienen necesariamente el mismo nivel de implementación.

Cada componente debe verificarse individualmente antes de considerarlo terminado.

## 18. Principios fundamentales

1. Modularidad.
2. Independencia.
3. Seguridad.
4. Estabilidad.
5. Escalabilidad.
6. Mantenibilidad.
7. Compatibilidad.
8. Tolerancia a fallos.
9. Documentación.
10. Verificación.

---

**Clima G — Arquitectura del Sistema**

Documentación técnica de la estructura general de la plataforma.