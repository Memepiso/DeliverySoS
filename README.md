# DeliverySoS — CotizaMe!

DeliverySoS es una herramienta web para cotizar servicios de entrega desde el celular o una computadora. El cliente selecciona un servicio, indica origen y destino en el mapa, completa los detalles del pedido y puede preparar la información de la cotización para compartirla por WhatsApp.

El proyecto está publicado como sitio estático y puede ejecutarse desde GitHub Pages. No requiere instalar una aplicación.

## Servicios del cotizador

- **Mensajería:** envíos con opciones para indicar carga y paradas.
- **Moto Taxi:** cotización del servicio de transporte.
- **Trámites & Gestiones:** solicitudes de gestiones y trámites.

Las tarjetas del cotizador muestran los precios mínimos configurados: L.50 para Mensajería, L.60 para Moto Taxi y L.80 para Trámites & Gestiones. La cotización también puede incluir los conceptos y detalles que ya ofrece el sistema.

## Agenda

El botón **Agenda** abre el módulo de calendario existente, que incluye calendario de servicios, clientes frecuentes y reportes y cobros. El acceso desde el cotizador solicita un PIN.

- PIN inicial: **7777**.
- Se puede cambiar desde la opción **Cambiar PIN**, validando primero el PIN actual.
- El PIN se guarda en el almacenamiento local (`localStorage`) del navegador. El acceso es local al navegador y no equivale a autenticación de servidor.

## Ubicación

La cabecera intenta mostrar la ciudad y el país del visitante mediante la ubicación del navegador. Si no se concede el permiso o no se puede determinar la ubicación, muestra **San Pedro Sula, Honduras, C.A. 🇭🇳** como respaldo.

## Publicar en GitHub Pages

1. Crea un fork del repositorio o trabaja en una copia propia.
2. En GitHub, abre **Settings → Pages**.
3. Selecciona la rama que contiene el proyecto y la carpeta raíz (`/`) como fuente.
4. Guarda la configuración y espera a que GitHub Pages publique el sitio.

Conserva la estructura del repositorio al publicarlo: `index.html` utiliza recursos del directorio `modulos/moto-taxi/`, donde también se encuentra la página de Agenda y su logo.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML, CSS y JavaScript | Interfaz y lógica del sitio |
| Leaflet | Mapa interactivo |
| OpenStreetMap | Mapa y datos cartográficos |
| Nominatim | Búsqueda y consulta de ubicación |
| Google Fonts | Tipografía Nunito |

## Novedades / Cambios de esta versión

- **Marca y cabecera:** el nombre visible se presenta como **DeliverySoS**. La cabecera utiliza el logo del proyecto a la izquierda y muestra **CotizaMe!** a su derecha, con “Me!” destacado en el color de acento.
- **Acceso a Agenda:** el botón principal de la cabecera se identifica como **Agenda** y solicita el PIN inicial **7777** antes de continuar. Se añadió la opción de cambiarlo tras validar el PIN actual.
- **Calendario y etiquetas:** se conserva el módulo de calendario existente. Sus secciones visibles identifican el calendario como **Calendario & Servicios** y a los clientes recurrentes como **Clientes frecuentes**; el formulario usa **Nuevo Servicio** y **Nuevo Cliente**.
- **Ubicación en cabecera:** se muestra la ubicación detectada del visitante con su bandera cuando está disponible, y se usa San Pedro Sula, Honduras, C.A. como ubicación de respaldo.
- **Presentación de servicios:** el cotizador presenta el titular **CotizaMe!**, conserva las opciones Mensajería, Moto Taxi y Trámites & Gestiones, y muestra sus mínimos configurados de L.50, L.60 y L.80.
- **Terminología de interfaz:** se retiró “Mujer” del nombre visible de Moto Taxi y se actualizaron etiquetas del módulo para referirse a los pasajeros como clientes frecuentes.

## WhatsApp y mapas

El cotizador conserva la opción de generar el resumen del servicio para compartirlo por WhatsApp. El mapa requiere conexión a internet y utiliza Leaflet con datos de OpenStreetMap.

## Contacto

DeliverySoS · San Pedro Sula, Honduras
WhatsApp: [+504 8737-1300](https://wa.me/50487371300)
