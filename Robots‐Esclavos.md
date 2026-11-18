# Robots Esclavos

## 1. Introducción

Los Robots Esclavos son los procesos automatizados que ayudan a mantener, supervisar y actualizar diferentes partes de Clima G.

Su objetivo es reducir las tareas manuales, detectar problemas y mantener el proyecto organizado.

Cada robot tiene una responsabilidad específica y debe funcionar de manera independiente.

## 2. Objetivos

- Automatizar tareas repetitivas.
- Supervisar el estado del proyecto.
- Detectar errores.
- Mantener actualizada la información.
- Ejecutar comprobaciones periódicas.
- Facilitar el mantenimiento.
- Evitar que un fallo individual afecte al resto del sistema.

## 3. Arquitectura general

Los robots utilizan principalmente GitHub Actions y los servicios configurados para Clima G.

| Componente | Responsabilidad |
|---|---|
| GitHub Actions | Ejecutar automatizaciones. |
| Workflows | Definir cuándo y cómo se ejecuta cada robot. |
| Scripts | Realizar tareas específicas. |
| Netlify | Ejecutar las funciones alojadas en su infraestructura. |
| Repositorio | Conservar el código y la configuración. |

Los robots no deben depender unos de otros innecesariamente.

## 4. Organización de los robots

Cada robot debe tener:

- Un nombre identificable.
- Una función definida.
- Una frecuencia de ejecución.
- Entradas y salidas conocidas.
- Gestión de errores.
- Registros de ejecución.
- Permisos mínimos necesarios.

## 5. Robots de mantenimiento

### 5.1. Robot de informes de Baco

Identificador previsto: `baco-report`

Responsabilidades:

- Generar informes automatizados.
- Registrar resultados de las tareas.
- Facilitar la supervisión del repositorio.
- Informar sobre problemas detectados.

Su funcionamiento debe verificarse antes de considerarlo operativo.

### 5.2. Robot de alertas meteorológicas

Identificador previsto: `clima-alerta`

Responsabilidades:

- Comprobar las condiciones necesarias para procesar alertas.
- Identificar nuevas alertas meteorológicas.
- Evitar procesar repetidamente la misma alerta.
- Coordinarse con el sistema de notificaciones Push.

El envío real de notificaciones corresponde a Netlify.

Este robot no debe generar notificaciones de bienvenida, resúmenes diarios ni mensajes de prueba.

### 5.3. Robot de respuestas a Issues

Identificador previsto: `auto-responder-issues`

Responsabilidades:

- Detectar nuevas incidencias.
- Identificar información faltante.
- Facilitar respuestas iniciales.
- Orientar al usuario hacia la documentación.
- Ayudar a organizar los reportes.

No debe cerrar incidencias automáticamente sin una razón válida.

## 6. Robots de seguridad

### 6.1. Robot CodeQL

Identificador previsto: `codeql`

Responsabilidades:

- Analizar el código.
- Detectar posibles vulnerabilidades.
- Identificar patrones de programación inseguros.
- Generar resultados de análisis.

Los resultados deben revisarse antes de realizar cambios en el proyecto.

## 7. Robots de rendimiento

### 7.1. Robot Lighthouse

Identificador previsto: `lighthouse`

Responsabilidades:

- Analizar el rendimiento de la aplicación.
- Comprobar accesibilidad.
- Revisar buenas prácticas.
- Evaluar aspectos relacionados con SEO.
- Ayudar a detectar problemas de experiencia de usuario.

Los resultados sirven como referencia para futuras mejoras.

## 8. Robot Clima G RGB

Identificador conocido: `update_rgb`

Archivos relacionados:

- `scripts/generar_rgb.py`
- `docs/clima_rgb.py`
- `.github/workflows/update_rgb.yml`

Responsabilidades:

- Ejecutar las tareas automatizadas relacionadas con Clima G RGB.
- Generar o actualizar información RGB según la configuración.
- Facilitar el mantenimiento del módulo.

La conexión local con OpenRGB debe distinguirse de las tareas ejecutadas en GitHub Actions.

El servicio local utiliza:

- Dirección: `127.0.0.1:8765`
- Ruta de clima: `/clima`
- Ruta de estado: `/estado`
- OpenRGB SDK: `127.0.0.1:6742`

El servicio local debe poder arrancar aunque OpenRGB no esté disponible.

## 9. Independencia entre robots

Cada robot debe poder ejecutarse sin que los demás tengan que estar funcionando.

Por ejemplo:

- Un error en Lighthouse no debe detener CodeQL.
- Un error en Clima G RGB no debe detener el mapa.
- Un error en el procesamiento de alertas no debe detener la aplicación.
- Un error en un informe no debe impedir el mantenimiento del repositorio.

## 10. Gestión de errores

Todos los robots deben contemplar:

1. Errores de ejecución.
2. Archivos faltantes.
3. Permisos insuficientes.
4. Servicios externos no disponibles.
5. Respuestas inesperadas.
6. Tiempo de ejecución excedido.

Cuando un robot falle, debe registrar información suficiente para investigar el problema.

No debe ocultar errores ni declarar una tarea como exitosa cuando no lo fue.

## 11. Seguridad y permisos

Los robots deben utilizar permisos mínimos.

Reglas:

- No publicar secretos.
- No mostrar tokens en registros.
- No utilizar permisos administrativos innecesarios.
- No modificar archivos fuera de su responsabilidad.
- No ejecutar cambios destructivos sin controles.
- No almacenar credenciales en el código fuente.

Los secretos necesarios deben configurarse mediante los mecanismos seguros de GitHub o del servicio correspondiente.

## 12. Frecuencia de ejecución

Cada robot debe tener una frecuencia adecuada a su función.

Las ejecuciones pueden realizarse mediante:

- Eventos de GitHub.
- Cambios en archivos.
- Apertura de Issues.
- Solicitudes Pull Request.
- Horarios programados.
- Ejecuciones manuales.

La frecuencia definitiva debe documentarse según la configuración real de cada workflow.

## 13. Supervisión

La supervisión debe permitir consultar:

- Última ejecución.
- Estado de ejecución.
- Duración.
- Errores.
- Resultados.
- Historial disponible.

GitHub Actions proporciona el historial de ejecución de los workflows.

## 14. Limitaciones

Los robots dependen de los servicios y permisos disponibles.

Pueden verse afectados por:

- Límites de GitHub Actions.
- Fallos de servicios externos.
- Problemas de red.
- Cambios en las APIs.
- Permisos insuficientes.
- Errores en los scripts.

Una ejecución programada no garantiza que la tarea haya terminado correctamente.

## 15. Estado del desarrollo

Los robots y workflows se encuentran en diferentes etapas de desarrollo.

Los identificadores documentados representan las automatizaciones previstas o conocidas del proyecto. Su presencia en esta documentación no demuestra por sí sola que estén instalados o funcionando correctamente.

Cada robot debe verificarse individualmente en GitHub Actions.

## 16. Principios de diseño

1. Cada robot tiene una responsabilidad concreta.
2. Los robots deben ser independientes.
3. Los errores deben quedar registrados.
4. Los permisos deben ser mínimos.
5. Ningún robot debe exponer secretos.
6. Las tareas importantes deben poder verificarse.
7. Los fallos individuales no deben detener Clima G.
8. Las automatizaciones deben ser mantenibles.

---

**Clima G — Sistema de Robots Esclavos**

Documentación técnica de automatizaciones.