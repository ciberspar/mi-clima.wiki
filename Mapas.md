# Sistema de mapas de Clima G

## 1. Introducción

El sistema de mapas permite visualizar información geográfica y capas de datos dentro de Clima G.

Su objetivo es reunir información relevante en una interfaz interactiva y facilitar la exploración geográfica.

## 2. Objetivos

- Mostrar información geográfica.
- Permitir navegar por el mapa.
- Incorporar capas independientes.
- Identificar la procedencia de los datos.
- Gestionar errores de carga.
- Adaptarse a pantallas móviles.
- Evitar presentar datos no verificados.

## 3. Componentes

### 3.1. Mapa principal

Es el espacio donde se representa la información geográfica.

Debe permitir las operaciones de navegación que admita la biblioteca utilizada.

### 3.2. Controles

Permiten interactuar con el mapa.

Pueden incluir controles de desplazamiento, zoom y selección de capas, según la implementación.

### 3.3. Capas

Cada capa representa un tipo de información.

Las capas deben poder gestionarse de forma independiente siempre que la arquitectura lo permita.

### 3.4. Marcadores

Representan ubicaciones o eventos geográficos.

Cada marcador debe utilizar información válida y mostrar detalles correspondientes a su fuente.

## 4. Arquitectura

El sistema debe mantener separadas las responsabilidades de:

- Presentación del mapa.
- Obtención de datos.
- Procesamiento de información.
- Representación de capas.
- Gestión de errores.
- Interacción del usuario.

## 5. Capas de información

Cada capa debe tener una definición documentada.

La documentación debe incluir:

| Propiedad | Descripción |
|---|---|
| Nombre | Identificación de la capa |
| Función | Información que representa |
| Fuente | Procedencia de los datos |
| Actualización | Frecuencia disponible |
| Estado | Disponibilidad de la capa |
| Limitaciones | Restricciones conocidas |

## 6. Fuentes

Las fuentes utilizadas deben respetar las decisiones técnicas del proyecto.

No se deben incorporar proveedores meteorológicos nuevos sin aprobación.

La capa de terremotos utiliza USGS como fuente aprobada.

## 7. Carga de información

El proceso de carga debe:

1. Identificar la capa solicitada.
2. Comprobar su disponibilidad.
3. Obtener los datos.
4. Validar la respuesta.
5. Preparar los elementos geográficos.
6. Actualizar la visualización.
7. Informar errores cuando corresponda.

## 8. Errores

Se deben contemplar:

- Error de conexión.
- Tiempo de espera agotado.
- Respuesta inválida.
- Fuente no disponible.
- Datos incompletos.
- Error de representación.

Un fallo de una capa no debería provocar el cierre innecesario del mapa completo.

## 9. Rendimiento

El sistema debe evitar:

- Solicitudes repetidas innecesarias.
- Carga de información que no se necesita.
- Acumulación de marcadores duplicados.
- Bloqueos de la interfaz.
- Actualizaciones excesivamente frecuentes.

## 10. Experiencia de usuario

El mapa debe priorizar:

- Controles comprensibles.
- Información legible.
- Navegación fluida.
- Adaptación móvil.
- Identificación de capas activas.
- Mensajes de error claros.

## 11. Seguridad

Los datos recibidos deben validarse.

No se debe confiar en contenido externo sin comprobarlo.

Las claves privadas nunca deben exponerse en el código público.

## 12. Pruebas

Se deben comprobar:

- Carga inicial.
- Navegación.
- Activación y desactivación de capas.
- Respuestas vacías.
- Errores de fuentes.
- Adaptación a móviles.
- Recuperación después de fallos.

## 13. Estado

En desarrollo. La implementación y disponibilidad de cada capa deben comprobarse individualmente.