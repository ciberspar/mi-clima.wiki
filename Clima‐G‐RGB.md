# Clima G RGB

Clima G RGB es el módulo de Clima G que permite utilizar información meteorológica para controlar la iluminación RGB de dispositivos compatibles.

Su objetivo es conectar las condiciones meteorológicas con la iluminación del equipo, manteniendo el funcionamiento independiente de Clima G y del sistema RGB.

## Objetivos

- Integrar la información meteorológica de Clima G con la iluminación RGB.
- Utilizar OpenRGB para comunicarse con dispositivos compatibles.
- Permitir que el servicio RGB funcione aunque OpenRGB no esté disponible.
- Informar el estado de conexión del sistema.
- Mantener una arquitectura modular que permita futuras mejoras.

## Arquitectura

Clima G RGB utiliza los siguientes componentes:

| Componente | Función |
|---|---|
| Clima G | Proporciona la información meteorológica. |
| Clima G RGB | Interpreta la información y gestiona la integración RGB. |
| Servicio local | Recibe las solicitudes de Clima G. |
| OpenRGB | Permite comunicarse con los dispositivos RGB compatibles. |

## Servicio local

El servicio local utiliza la dirección:

`127.0.0.1:8765`

Rutas disponibles:

| Ruta | Función |
|---|---|
| `/clima` | Gestiona las solicitudes relacionadas con la información meteorológica y RGB. |
| `/estado` | Informa el estado del servicio y de la conexión con OpenRGB. |

El servicio debe poder iniciarse aunque OpenRGB no esté disponible.

Si OpenRGB no responde, Clima G RGB debe informar que el sistema RGB está desconectado, sin detener el servicio.

## OpenRGB

Clima G RGB utiliza OpenRGB SDK para comunicarse con los dispositivos compatibles.

Dirección local del SDK:

`127.0.0.1:6742`

La disponibilidad de OpenRGB no debe ser un requisito para iniciar el servicio local.

## Estado del sistema

Clima G RGB debe distinguir entre:

- Servicio iniciado.
- OpenRGB conectado.
- OpenRGB desconectado.
- Error de comunicación.
- Información meteorológica no disponible.

Un problema con OpenRGB no debe impedir que Clima G continúe funcionando.

## Tecnologías

- Python: implementación actual.
- OpenRGB SDK: comunicación con dispositivos RGB.
- C# y .NET 8: migración planificada, todavía pendiente de completar y verificar.

## Archivos relacionados

- `scripts/generar_rgb.py`
- `docs/clima_rgb.py`
- `.github/workflows/update_rgb.yml`

## Guía de uso

La documentación y las instrucciones de configuración de Clima G RGB se mantienen en esta Wiki.

El servicio local no debe abrir automáticamente la guía.

## Estado del desarrollo

Clima G RGB continúa en desarrollo.

La migración de Python a C#/.NET 8 está planificada. La implementación actual en Python debe mantenerse hasta que la nueva versión esté compilada y probada.

También queda pendiente resolver y verificar la comunicación entre el sitio web y el servicio local, incluyendo las restricciones CORS y Private Network Access de los navegadores.

## Principios de diseño

1. Independencia entre Clima G y OpenRGB.
2. Servicio local resistente a desconexiones.
3. Información de estado clara.
4. Arquitectura modular.
5. Compatibilidad con dispositivos admitidos por OpenRGB.
6. No introducir proveedores meteorológicos adicionales.