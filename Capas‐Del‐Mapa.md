# Capas del mapa

## 1. Introducción

Las capas permiten representar distintos tipos de información sobre el mapa principal de Clima G.

Cada capa debe mantener una función específica y una procedencia identificable.

## 2. Objetivos

- Organizar la información geográfica.
- Separar los distintos tipos de eventos.
- Permitir activar y desactivar capas.
- Evitar duplicaciones.
- Identificar fuentes.
- Gestionar errores de forma independiente.

## 3. Organización

Cada capa debe documentar:

- Nombre.
- Identificador interno.
- Descripción.
- Fuente de datos.
- Formato de información.
- Frecuencia de actualización.
- Cobertura geográfica.
- Estado de disponibilidad.
- Limitaciones.

## 4. Terremotos

La capa de terremotos utiliza USGS como fuente aprobada.

Debe mostrar únicamente eventos que hayan sido obtenidos y validados desde dicha fuente.

Cuando la información esté disponible, puede incluir:

- Ubicación.
- Fecha y hora.
- Magnitud.
- Profundidad.
- Identificador del evento.
- Enlace o referencia de origen.

Los campos no proporcionados por la fuente no deben inventarse.

## 5. Capas meteorológicas

Las capas meteorológicas deben utilizar las fuentes que ya forman parte de Clima G.

No se deben introducir nuevos proveedores sin aprobación.

Cada capa debe conservar la procedencia de los datos y distinguir información actual de información antigua.

## 6. Activación y desactivación

El usuario debe poder gestionar las capas disponibles mediante los controles de la interfaz.

La desactivación de una capa no debe modificar los datos de otras capas.

## 7. Actualización

La actualización debe considerar:

- Disponibilidad de la fuente.
- Frecuencia permitida.
- Fecha de los datos.
- Estado de la capa.
- Posibles errores.

No se deben generar solicitudes innecesarias.

## 8. Errores independientes

Si una capa falla:

- Debe informarse su estado.
- Debe evitarse mostrar datos inválidos.
- Las demás capas deben continuar funcionando cuando sea posible.
- Debe permitirse recuperar la capa cuando vuelva a estar disponible.

## 9. Representación

Los elementos deben ser distinguibles y mantener una presentación coherente.

Los marcadores deben proporcionar información relacionada con el evento que representan.

## 10. Seguridad y validación

Se deben validar las coordenadas, los formatos, las fechas y los campos recibidos.

Los datos externos no deben interpretarse como código ejecutable.

## 11. Pruebas

- Activación de capas.
- Desactivación de capas.
- Carga de eventos.
- Datos incompletos.
- Errores de fuente.
- Duplicación de eventos.
- Actualización.
- Adaptación móvil.

## 12. Estado

En desarrollo. La disponibilidad de cada capa depende de su implementación y fuente correspondiente.