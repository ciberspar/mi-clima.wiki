# Desarrollo y Pruebas

## 1. Introducción

El desarrollo de Clima G sigue un proceso de construcción, revisión, pruebas y mantenimiento continuo.

El objetivo es que cada modificación sea verificable y que los cambios no comprometan el funcionamiento de los módulos existentes.

Esta página establece los principios y procedimientos de desarrollo y pruebas del proyecto.

## 2. Objetivos

- Mantener un desarrollo organizado.
- Detectar errores antes de publicar cambios.
- Verificar la compatibilidad entre módulos.
- Mejorar la estabilidad.
- Automatizar comprobaciones.
- Facilitar el mantenimiento.
- Documentar los resultados.
- Evitar regresiones.

## 3. Organización del desarrollo

El desarrollo se organiza mediante el repositorio de GitHub.

Repositorio:

`https://github.com/ciberspar/mi-clima`

Estructura conocida:

| Directorio | Responsabilidad |
|---|---|
| `docs/` | Aplicación y recursos documentados. |
| `.github/workflows/` | Automatizaciones de GitHub Actions. |
| `scripts/` | Scripts auxiliares. |
| `netlify/functions/` | Funciones de servidor de Netlify. |

La estructura puede ampliarse cuando sea necesario.

## 4. Proceso de desarrollo

Cada modificación importante debería seguir estas etapas:

1. Identificar el objetivo.
2. Revisar el código existente.
3. Identificar los módulos afectados.
4. Preparar los cambios.
5. Revisar posibles incompatibilidades.
6. Ejecutar las pruebas disponibles.
7. Corregir los errores.
8. Revisar los resultados.
9. Incorporar los cambios al repositorio.
10. Verificar el funcionamiento posterior.

No se deben reemplazar componentes completos sin revisar primero sus dependencias.

## 5. Control de versiones

GitHub permite conservar el historial de modificaciones.

Se debe utilizar para:

- Registrar cambios.
- Comparar versiones.
- Revisar modificaciones.
- Identificar cuándo apareció un error.
- Recuperar versiones anteriores cuando corresponda.
- Coordinar el desarrollo.

Los cambios importantes deben tener descripciones claras.

## 6. GitHub Actions

GitHub Actions permite ejecutar pruebas y automatizaciones.

Los workflows pueden utilizarse para:

- Validar archivos.
- Ejecutar comprobaciones.
- Analizar código.
- Revisar seguridad.
- Generar informes.
- Ejecutar tareas programadas.

Cada workflow debe tener una responsabilidad definida.

## 7. Tipos de pruebas

### 7.1. Pruebas unitarias

Comprueban componentes individuales.

Ejemplos:

- Funciones de procesamiento.
- Validaciones.
- Transformaciones de datos.
- Operaciones independientes.

### 7.2. Pruebas de integración

Comprueban la comunicación entre módulos.

Ejemplos:

- Aplicación y servicios.
- Mapas y capas.
- Alertas y fuentes.
- Netlify Functions y Netlify Blobs.
- Servicio RGB y OpenRGB.

### 7.3. Pruebas funcionales

Comprueban que una función realiza correctamente su tarea.

Ejemplos:

- Navegación.
- Consulta meteorológica.
- Visualización de alertas.
- Activación de capas.
- Configuración.

### 7.4. Pruebas de rendimiento

Evalúan el comportamiento de la aplicación.

Se pueden analizar:

- Tiempo de carga.
- Uso de recursos.
- Solicitudes de red.
- Respuesta de servicios.
- Fluidez de la interfaz.

### 7.5. Pruebas de seguridad

Comprueban aspectos relacionados con:

- Protección de credenciales.
- Validación de entradas.
- Permisos.
- Dependencias.
- Comunicaciones.
- Gestión de errores.

## 8. Pruebas del mapa

El sistema de mapas debe comprobarse individualmente y en conjunto.

Se deben verificar:

- Inicialización.
- Navegación.
- Controles.
- Capas.
- Marcadores.
- Carga de datos.
- Gestión de errores.
- Compatibilidad.

El fallo de una capa independiente no debe impedir el funcionamiento de las demás.

## 9. Pruebas meteorológicas

Se debe comprobar:

- Recepción de información.
- Validación de datos.
- Actualización.
- Presentación.
- Gestión de errores.
- Disponibilidad de las fuentes.

La información antigua no debe presentarse como actual.

## 10. Pruebas de alertas

El sistema de alertas debe comprobar:

- Consulta de información.
- Identificación de alertas.
- Presentación de regiones.
- Fechas de vigencia.
- Datos incompletos.
- Errores de consulta.

La consulta de alertas debe seguir funcionando independientemente de las notificaciones Push.

## 11. Pruebas de Notificaciones Push

Se deben verificar:

- Registro de suscripciones.
- Permisos del navegador.
- Registro del Service Worker.
- Almacenamiento.
- Procesamiento de nuevas alertas.
- Envío mediante Netlify.
- Recepción.
- Prevención de duplicados.
- Gestión de suscripciones inválidas.
- Protección de claves VAPID.

Las pruebas deben realizarse con suscripciones controladas y sin generar notificaciones innecesarias a usuarios.

## 12. Pruebas de Clima G RGB

El módulo RGB debe comprobarse por separado.

Direcciones conocidas:

| Componente | Dirección |
|---|---|
| Servicio local | `127.0.0.1:8765` |
| Ruta de clima | `/clima` |
| Ruta de estado | `/estado` |
| OpenRGB SDK | `127.0.0.1:6742` |

Se debe verificar:

- Arranque del servicio.
- Respuesta de `/estado`.
- Respuesta de `/clima`.
- Conexión con OpenRGB.
- Comportamiento cuando OpenRGB está desconectado.
- Gestión de errores.
- Comunicación desde el navegador.

El servicio debe poder arrancar aunque OpenRGB no esté disponible.

## 13. Pruebas de robots

Cada robot debe verificarse individualmente.

Se deben comprobar:

- Inicio de ejecución.
- Permisos.
- Entradas.
- Resultados.
- Errores.
- Duración.
- Independencia de otros robots.

La existencia de un workflow no demuestra que todas sus tareas funcionen correctamente.

## 14. Pruebas de compatibilidad

Clima G debe comprobarse en los navegadores y dispositivos que se quieran admitir.

Se deben revisar:

- Diseño adaptable.
- Navegación.
- JavaScript.
- Mapas.
- Notificaciones.
- Permisos.
- Compatibilidad de servicios locales.

Las funciones que dependen de capacidades específicas del navegador deben informar cuando no estén disponibles.

## 15. Lighthouse

Lighthouse puede utilizarse para analizar diferentes aspectos de la aplicación.

Entre ellos:

- Rendimiento.
- Accesibilidad.
- Buenas prácticas.
- SEO.

Los resultados deben utilizarse para identificar oportunidades de mejora.

## 16. CodeQL

CodeQL puede utilizarse para analizar el código y detectar posibles problemas de seguridad.

Los resultados deben revisarse y clasificarse según su importancia.

No se deben ignorar advertencias sin investigar su causa.

## 17. Gestión de errores durante las pruebas

Cuando una prueba falla:

1. Registrar el error.
2. Identificar el módulo afectado.
3. Revisar los resultados.
4. Determinar la causa.
5. Corregir el problema.
6. Ejecutar nuevamente la prueba.
7. Comprobar que no aparezcan regresiones.

Un resultado fallido no debe ocultarse para conseguir una ejecución aparentemente exitosa.

## 18. Regresiones

Una regresión ocurre cuando una modificación rompe una función que anteriormente funcionaba.

Para reducirlas:

- Revisar las dependencias.
- Probar los módulos afectados.
- Comprobar funciones relacionadas.
- Comparar resultados.
- Mantener pruebas repetibles.

Las modificaciones grandes deben dividirse cuando sea posible.

## 19. Criterios de aceptación

Una modificación puede considerarse preparada para su publicación cuando:

- Cumple el objetivo definido.
- No presenta errores conocidos sin evaluar.
- Supera las pruebas correspondientes.
- No expone credenciales.
- Mantiene la compatibilidad prevista.
- No rompe funciones existentes.
- Tiene documentación actualizada cuando corresponde.

## 20. Estado del desarrollo

Clima G utiliza GitHub como centro de desarrollo y dispone de una estructura de automatización mediante GitHub Actions.

Los módulos tienen diferentes niveles de implementación y verificación.

La situación de cada componente debe determinarse mediante pruebas y revisión del código.

## 21. Principios fundamentales

1. Todo cambio importante debe revisarse.
2. Las pruebas deben ser repetibles.
3. Los errores deben registrarse.
4. Las automatizaciones deben verificarse.
5. La seguridad debe formar parte del desarrollo.
6. Los módulos deben probarse individualmente.
7. Las integraciones deben comprobarse.
8. Las regresiones deben evitarse.
9. La documentación debe mantenerse actualizada.
10. No se debe declarar terminado un componente sin verificarlo.

---

**Clima G — Desarrollo y Pruebas**

Documentación técnica de desarrollo, validación y calidad.