# Clima G — Aplicación

## 1. Introducción

Clima G es una aplicación meteorológica cuyo objetivo es centralizar información del tiempo, alertas, mapas y herramientas complementarias en una única plataforma.

El proyecto busca ofrecer una experiencia clara, accesible, modular y compatible con diferentes dispositivos.

La aplicación se desarrolla como un proyecto web y utiliza servicios externos e internos para obtener, procesar y presentar información.

## 2. Objetivos del proyecto

Los objetivos principales son:

- Proporcionar información meteorológica comprensible.
- Facilitar el acceso a alertas meteorológicas.
- Integrar mapas con diferentes capas de información.
- Permitir consultar información desde distintos dispositivos.
- Ofrecer notificaciones para eventos importantes.
- Incorporar servicios complementarios, como Clima G RGB.
- Mantener una arquitectura modular.
- Evitar la dependencia innecesaria de un único componente.
- Facilitar el mantenimiento y las futuras ampliaciones.

## 3. Componentes principales

### 3.1. Interfaz principal

Es el punto de entrada de la aplicación.

Sus responsabilidades incluyen:

- Presentar la información meteorológica.
- Organizar las diferentes secciones.
- Facilitar la navegación.
- Mostrar estados de carga y errores.
- Permitir acceder a las herramientas disponibles.

### 3.2. Sistema meteorológico

Obtiene y organiza los datos meteorológicos procedentes de las fuentes configuradas.

Debe conservar la procedencia de la información y evitar presentar datos inexistentes como valores reales.

### 3.3. Sistema de mapas

Permite visualizar información geográfica mediante una interfaz interactiva.

Puede incorporar diferentes capas, siempre que cada una tenga una fuente identificada y una implementación validada.

### 3.4. Sistema de alertas

Gestiona las alertas meteorológicas recibidas desde las fuentes correspondientes.

Debe identificar novedades y evitar duplicaciones innecesarias.

### 3.5. Sistema de notificaciones

Permite comunicar alertas meteorológicas nuevas mediante notificaciones Push.

La emisión se gestiona mediante la infraestructura de Netlify.

### 3.6. Clima G RGB

Es el componente encargado de conectar las alertas meteorológicas con dispositivos de iluminación compatibles con OpenRGB.

El servicio se ejecuta localmente en el dispositivo del usuario.

## 4. Arquitectura general

La aplicación se organiza en componentes independientes.

```text
                    CLIMA G
                       |
          +------------+------------+
          |            |            |
      Aplicación    Meteorología   Mapas
          |            |            |
          +------------+------------+
                       |
                Sistema de alertas
                       |
          +------------+------------+
          |                         |
    Notificaciones               Clima G RGB
       Push                         |
          |                       OpenRGB
       Netlify                      |
                              Dispositivos RGB