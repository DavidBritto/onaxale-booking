# Onaxale - Recordatorios automáticos de turnos por WhatsApp

Sistema de **recordatorios automáticos diarios de turnos** para **ONAXALE - Piel Sana** (Av. Brown 877), de Dámaris Adriana Mosconi.

Una vez por día, el sistema lee los turnos del día siguiente, arma el recordatorio con la imagen oficial del horario y lo envía por **WhatsApp Cloud API (Meta)**. Es un envío de una sola vía: **no espera respuesta del cliente**.

## Qué hace

1. Todos los días, a una hora programada, se ejecuta el flujo.
2. Lee en **Google Calendar** los turnos del día siguiente. El título del evento tiene el formato `HH:MMhs nombre`, por ejemplo `19:00hs maira`.
3. Separa la hora (`19:00hs`) y el nombre del cliente (`maira`).
4. Busca el nombre en la agenda de contactos y obtiene el teléfono en formato internacional **E.164** (ejemplo genérico: `+54 9 3725 XX-XXXX`).
5. Busca en **Google Drive**, carpeta `horarios recordatorios`, la imagen oficial del horario exacto (`19:00hs.png`).
6. Envía por WhatsApp Cloud API la plantilla de Utilidad `recordatorio_turno` (idioma `es_AR`) con la imagen oficial en el encabezado.
7. Registra el resultado de cada envío y los errores, sin esperar respuesta del cliente.

## Arquitectura: flujo híbrido con n8n + WhatsApp Cloud API

El flujo es **híbrido** porque combina nodos nativos de n8n (Schedule Trigger, Google Calendar, Google Drive) con llamadas directas por **HTTP Request** y lógica en nodos **Code** para las partes que los nodos nativos no cubren (parseo del título, normalización de nombres y teléfonos, armado del payload de la plantilla y subida de la imagen a Meta).

| Componente | Rol en el flujo |
| --- | --- |
| **n8n** | Orquestador. Un **Schedule Trigger** dispara el flujo una vez por día. Coordina la lógica híbrida con nodos nativos, HTTP Request y Code. |
| **Google Calendar** | Fuente de los turnos del día siguiente (título ej. `19:00hs maira`). |
| **Google Contacts** (o agenda de contactos) | Resuelve el nombre del cliente al teléfono en formato E.164. |
| **Google Drive** | Carpeta `horarios recordatorios`: contiene la imagen oficial de cada horario (`HH:MMhs.png`). |
| **WhatsApp Cloud API (Meta)** | Sube la imagen (`POST /{phone-number-id}/media`) y envía la plantilla `recordatorio_turno` (`es_AR`, categoría Utilidad) con header de imagen. |
| **Registro de ejecución** | Guarda enviados, omitidos y errores (historial de ejecuciones de n8n o una planilla de log). |

### Diagrama del flujo

```mermaid
flowchart TD
    A["Schedule Trigger (n8n)<br/>1 vez por día"] --> B["Google Calendar<br/>Leer turnos del día siguiente"]
    B --> C{"¿Hay turnos<br/>para mañana?"}
    C -- No --> Z["Fin: nada para enviar"]
    C -- Sí --> D["Por cada turno:<br/>parsear título 'HH:MMhs nombre'<br/>ej. '19:00hs maira'"]
    D --> E{"¿Formato de título<br/>válido?"}
    E -- No --> W1["Registrar advertencia<br/>y omitir turno"]
    E -- Sí --> F["Google Contacts / agenda<br/>Buscar cliente por nombre"]
    F --> G{"¿Contacto encontrado<br/>con teléfono?"}
    G -- No --> W2["Registrar advertencia<br/>y omitir turno"]
    G -- Sí --> H["Normalizar teléfono<br/>a E.164 (+54 9 ...)"]
    H --> I["Google Drive<br/>Carpeta 'horarios recordatorios'<br/>Buscar 'HH:MMhs.png'"]
    I --> J{"¿Existe la imagen<br/>del horario?"}
    J -- No --> W3["Registrar error<br/>y omitir turno"]
    J -- Sí --> K["Descargar imagen oficial"]
    K --> L["WhatsApp Cloud API<br/>Subir imagen a /media"]
    L --> M["WhatsApp Cloud API<br/>Enviar plantilla recordatorio_turno (es_AR)<br/>header: imagen oficial"]
    M --> N{"¿Meta aceptó<br/>el envío?"}
    N -- Sí --> O["Registrar envío OK"]
    N -- No --> W4["Registrar error<br/>con detalle de Meta"]
    O --> P["Cliente recibe el recordatorio<br/>de ONAXALE - Piel Sana<br/>(no se espera respuesta)"]
    W1 --> Q["Siguiente turno"]
    W2 --> Q
    W3 --> Q
    W4 --> Q
    O --> Q
    Q --> R{"¿Quedan turnos?"}
    R -- Sí --> D
    R -- No --> S["Resumen de la ejecución"]
```

### Secuencia

```mermaid
sequenceDiagram
    autonumber
    participant S as Schedule Trigger (n8n)
    participant N as n8n (flujo híbrido)
    participant C as Google Calendar
    participant K as Google Contacts / agenda
    participant D as Google Drive
    participant W as WhatsApp Cloud API
    participant U as Cliente

    S->>N: Disparo diario
    N->>C: Turnos del día siguiente
    C-->>N: Eventos (ej. "19:00hs maira")
    loop Por cada turno
        N->>N: Parsear hora y nombre
        N->>K: Buscar teléfono por nombre
        K-->>N: Teléfono (E.164)
        N->>D: Buscar "19:00hs.png" en "horarios recordatorios"
        D-->>N: Imagen oficial
        N->>W: Subir imagen (/media)
        W-->>N: media id
        N->>W: Plantilla recordatorio_turno (es_AR) con header de imagen
        W-->>U: Recordatorio con la imagen del horario
        W-->>N: Estado del envío
        N->>N: Registrar resultado
    end
```

## Imágenes oficiales de horarios

Las 20 imágenes oficiales están en [`assets/horarios/`](assets/horarios/). En Google Drive se llaman `HH:MMhs.png` (con dos puntos). En el repositorio se usa un guion para que los nombres sean portables entre sistemas operativos: `HH-MMhs.png`.

| Horario | Nombre en Drive | Archivo en el repo |
| --- | --- | --- |
| 08:00 | `08:00hs.png` | [`08-00hs.png`](assets/horarios/08-00hs.png) |
| 08:30 | `08:30hs.png` | [`08-30hs.png`](assets/horarios/08-30hs.png) |
| 09:00 | `09:00hs.png` | [`09-00hs.png`](assets/horarios/09-00hs.png) |
| 09:30 | `09:30hs.png` | [`09-30hs.png`](assets/horarios/09-30hs.png) |
| 10:00 | `10:00hs.png` | [`10-00hs.png`](assets/horarios/10-00hs.png) |
| 10:30 | `10:30hs.png` | [`10-30hs.png`](assets/horarios/10-30hs.png) |
| 11:00 | `11:00hs.png` | [`11-00hs.png`](assets/horarios/11-00hs.png) |
| 11:30 | `11:30hs.png` | [`11-30hs.png`](assets/horarios/11-30hs.png) |
| 12:00 | `12:00hs.png` | [`12-00hs.png`](assets/horarios/12-00hs.png) |
| 14:00 | `14:00hs.png` | [`14-00hs.png`](assets/horarios/14-00hs.png) |
| 14:30 | `14:30hs.png` | [`14-30hs.png`](assets/horarios/14-30hs.png) |
| 15:00 | `15:00hs.png` | [`15-00hs.png`](assets/horarios/15-00hs.png) |
| 15:30 | `15:30hs.png` | [`15-30hs.png`](assets/horarios/15-30hs.png) |
| 16:00 | `16:00hs.png` | [`16-00hs.png`](assets/horarios/16-00hs.png) |
| 16:30 | `16:30hs.png` | [`16-30hs.png`](assets/horarios/16-30hs.png) |
| 17:00 | `17:00hs.png` | [`17-00hs.png`](assets/horarios/17-00hs.png) |
| 17:30 | `17:30hs.png` | [`17-30hs.png`](assets/horarios/17-30hs.png) |
| 18:00 | `18:00hs.png` | [`18-00hs.png`](assets/horarios/18-00hs.png) |
| 18:30 | `18:30hs.png` | [`18-30hs.png`](assets/horarios/18-30hs.png) |
| 19:00 | `19:00hs.png` | [`19-00hs.png`](assets/horarios/19-00hs.png) |

Los horarios van de `08:00hs` a `12:00hs` y de `14:00hs` a `19:00hs`, cada 30 minutos.

## Demo: celular recibiendo el recordatorio

Video vertical (9:16, sin sonido) de un celular recibiendo el recordatorio de **ONAXALE - Piel Sana** con la imagen oficial de las 19:00 hs: [`assets/demo/recordatorio-celular.mp4`](assets/demo/recordatorio-celular.mp4).

### Ejemplo: recordatorio de las 19:00 hs

![Recordatorio oficial de las 19:00 hs de ONAXALE - Piel Sana](assets/horarios/19-00hs.png)

## Estructura del repositorio

```text
onaxale-booking/
├── README.md              # Este documento
├── .env.example           # Variables de entorno de referencia (sin valores reales)
├── .gitignore
├── workflows/
│   └── onaxale-recordatorios-turnos.json   # Workflow de n8n listo para importar
└── assets/
    ├── horarios/          # 20 imágenes oficiales (08-00hs.png ... 19-00hs.png)
    └── demo/
        └── recordatorio-celular.mp4        # Video demo del celular recibiendo el recordatorio (sin sonido)
```

## Workflow de n8n

El archivo [`workflows/onaxale-recordatorios-turnos.json`](workflows/onaxale-recordatorios-turnos.json) es el flujo híbrido completo, listo para importar. Viene **inactivo** (`active: false`) y con zona horaria `America/Argentina/Cordoba`.

### Nodos

| # | Nodo | Tipo | Qué hace |
| --- | --- | --- | --- |
| 1 | `Schedule Trigger — Diario 18:00` | Schedule Trigger | Dispara el flujo una vez por día a las 18:00. |
| 2 | `Code — Calcular Ventana de Mañana` | Code | Calcula `fechaMañana`, `timeMin` (`00:00:00-03:00`) y `timeMax` (`23:59:59-03:00`) del día siguiente. |
| 3 | `Google Calendar — Leer Turnos de Mañana` | Google Calendar | Lee los eventos entre `timeMin` y `timeMax` (`getAll`, `singleEvents: true`). |
| 4 | `Code — Parsear Turno (Hora y Cliente)` | Code | Parsea títulos como `19:00hs maira`, `19:00 hs maira` o `9:00hs maira`. Devuelve `horario` (`HH:MMhs`), `archivoDrive` (`HH:MMhs.png`) y `nombreCliente`. Descarta eventos que no son turnos. |
| 5 | `Google Contacts — Buscar Contacto` | Google Contacts | Busca `nombreCliente` (`getAll` con query). Si falla o no hay resultados, continúa sin cortar el lote. |
| 6 | `Code — Normalizar Teléfono E.164 (AR)` | Code | Elige el mejor contacto y normaliza el teléfono a `549` + característica + número, sin `0` ni `15`. Devuelve `telefonoValido`, `telefonoE164` y `motivoError`. |
| 7 | `IF — ¿Teléfono Válido?` | IF | **True**: sigue al envío. **False**: va a `Set — Registrar Turno Omitido`. |
| 8 | `Set — Registrar Turno Omitido` | Set | Registra el turno omitido con su motivo, sin frenar el resto del lote. |
| 9 | `Google Drive — Buscar Imagen del Horario` | Google Drive | Busca el archivo exacto `archivoDrive` dentro de la carpeta `horarios recordatorios`. |
| 10 | `IF — ¿Imagen Encontrada?` | IF | **True**: descarga y envía. **False**: va a `Set — Registrar Imagen Faltante`. |
| 11 | `Set — Registrar Imagen Faltante` | Set | Registra el turno omitido por falta de imagen. |
| 12 | `Google Drive — Descargar Imagen PNG` | Google Drive | Descarga el PNG como binario `data`. |
| 13 | `HTTP Request — Subir Imagen a WhatsApp Cloud API` | HTTP Request | `POST /{phone-number-id}/media` con `multipart-form-data` (`messaging_product=whatsapp`, `type=image/png`, `file`). Devuelve el `id` de la imagen. |
| 14 | `HTTP Request — Enviar Plantilla recordatorio_turno` | HTTP Request | `POST /{phone-number-id}/messages` con la plantilla `recordatorio_turno` (`es_AR`) y la imagen en el encabezado (`image.id`). No espera respuesta del cliente. |
| 15 | `Code — Resumen Diario de Envíos` | Code | Consolida turnos válidos, enviados, omitidos por teléfono, omitidos por imagen y errores de envío. |
| — | `Nota — Flujo y advertencia` | Sticky Note | Explica el flujo y advierte no conectar el número real de WhatsApp Business del celular sin Coexistencia o migración. |

Como cada rama final llega al resumen, n8n puede ejecutar el nodo de resumen una vez por rama; la última ejecución es la que tiene todas las métricas.

### Cómo importarlo

1. En n8n: **Workflows → Import from File** y elegir `workflows/onaxale-recordatorios-turnos.json` (o pegar el JSON con **Import from URL/Clipboard**).
2. Cargar las credenciales de Google (OAuth2) en los nodos de Google Calendar, Google Contacts y Google Drive.
3. Definir en el entorno de n8n las variables de `.env.example`, en especial `GOOGLE_CALENDAR_ID`, `GOOGLE_DRIVE_HORARIOS_FOLDER_ID`, `WHATSAPP_PHONE_NUMBER_ID` y `WHATSAPP_ACCESS_TOKEN`. El workflow no tiene IDs ni tokens escritos: todo sale de `$env.*`.
4. Si n8n bloquea el acceso a `$env` desde expresiones, configurar `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`.
5. Probar con una ejecución manual usando el **número de prueba** de Meta y revisar el resumen.
6. Activar el workflow recién cuando las pruebas estén OK.

## Variables de entorno

Configurar como credenciales en n8n o como variables de entorno. **Nunca** subir valores reales al repositorio.

| Variable | Descripción |
| --- | --- |
| `GOOGLE_CALENDAR_ID` | ID del calendario donde se cargan los turnos. |
| `GOOGLE_DRIVE_FOLDER_ID` | ID de la carpeta `horarios recordatorios` en Drive. |
| `GOOGLE_DRIVE_HORARIOS_FOLDER_ID` | ID de la carpeta `horarios recordatorios` en Drive, usado por el workflow de n8n (`$env.GOOGLE_DRIVE_HORARIOS_FOLDER_ID`). |
| `GOOGLE_CONTACTS_SOURCE` | Origen de la agenda de contactos (Google Contacts u otro listado). |
| `GOOGLE_OAUTH_CLIENT_ID` | Client ID de OAuth de Google para n8n. |
| `GOOGLE_OAUTH_CLIENT_SECRET` | Client secret de OAuth de Google para n8n. |
| `WHATSAPP_ACCESS_TOKEN` | Token de acceso de la app de Meta (idealmente token permanente de usuario del sistema). |
| `WHATSAPP_PHONE_NUMBER_ID` | Phone Number ID del número emisor en WhatsApp Cloud API. |
| `WHATSAPP_WABA_ID` | ID de la cuenta de WhatsApp Business (WABA). |
| `WHATSAPP_TEMPLATE_NAME` | Nombre de la plantilla. Valor esperado: `recordatorio_turno`. |
| `WHATSAPP_TEMPLATE_LANG` | Idioma de la plantilla. Valor esperado: `es_AR`. |
| `WHATSAPP_GRAPH_API_VERSION` | Versión de Graph API, por ejemplo `vXX.X`. |
| `TIMEZONE` | Zona horaria del flujo. Valor esperado: `America/Argentina/Cordoba`. |
| `SEND_HOUR` | Hora diaria de ejecución del Schedule Trigger. |

## Manejo de errores

- **Título de evento con formato inesperado**: se omite el turno y se registra una advertencia.
- **Cliente no encontrado o sin teléfono**: se omite el turno y se registra una advertencia para que se cargue el contacto.
- **Nombre ambiguo** (más de un contacto coincide): no se envía y se registra para revisión manual.
- **Imagen del horario inexistente en Drive**: se omite el turno y se registra un error.
- **Error de Meta** (token vencido, plantilla no aprobada, número no habilitado, límite de envíos): se registra el código y el mensaje devuelto por la API.
- Al final de cada ejecución se genera un resumen con enviados, omitidos y errores.

## Convivencia con WhatsApp Business en el celular

> **Importante:** no conectar el número real de WhatsApp Business de la estética a WhatsApp Cloud API sin una migración planificada o sin tener habilitada la **Coexistencia** (uso del mismo número en la app móvil y en Cloud API). Registrar un número en Cloud API de la forma tradicional puede desconectarlo de la app de WhatsApp Business del celular.
>
> Mientras tanto, el desarrollo y las pruebas se hacen con el **número de prueba** que provee Meta.

## Privacidad

Este repositorio no incluye tokens, credenciales ni teléfonos reales. Los ejemplos usan datos genéricos como `19:00hs maira` y `+54 9 3725 XX-XXXX`.
