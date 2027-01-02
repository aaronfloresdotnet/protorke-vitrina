# Protorke: detalle técnico

Este documento amplía el [README](README.md) para quien quiera ver qué se implementó y cómo.
Describe el sistema sin incluir su código, que es privado.

[English version](ARQUITECTURA.en.md)

Contenido:

1. [Pila](#1-pila)
2. [Arquitectura](#2-arquitectura)
3. [Patrones de diseño](#3-patrones-de-diseño)
4. [Azure](#4-azure)
5. [Automatizaciones](#5-automatizaciones)
6. [Seguridad](#6-seguridad)
7. [Cómo trabajaron los agentes de IA](#7-cómo-trabajaron-los-agentes-de-ia)
8. [Lo que no tiene](#8-lo-que-no-tiene)

## 1. Pila

Versiones fijadas en el repositorio al 2027-01-01.

| Área | Tecnología | Versión |
|---|---|---|
| Plataforma | SDK de .NET | 10.0.113 |
| Web | ASP.NET Core con Razor Pages | .NET 10 |
| Identidad | ASP.NET Core Identity sobre EF Core | 10.0.16 |
| Datos | Entity Framework Core para SQL Server | 10.0.16 |
| Datos | Microsoft.Data.SqlClient | 7.1.2 |
| Cliente | htmx | 2.0.11 |
| Cliente | Tabulator (cuadrículas) | 6.6.1 |
| Cliente | Apache ECharts (gráficas) | 6.1.0 |
| Cliente | SweetAlert2 (diálogos) | 11.26.25 |
| Cliente | qrcode-generator (alta del segundo factor) | 2.0.4 |
| Lectura de Excel | Open XML SDK | 3.1.1 |
| Escritura de Excel | ClosedXML | 0.105.1 |
| Lectura de PDF | PdfPig | 0.1.16 |
| Escritura de PDF | QuestPDF | 2026.9.1 |
| Azure | Azure.Identity | 1.18.0 |
| Azure | Azure.Storage.Blobs | 12.29.2 |
| Pruebas | xUnit v3 | 3.2.2 |
| Pruebas | Playwright para .NET | 1.63.0 |
| Herramientas | dotnet-ef | 10.0.14 |
| Herramientas | gitleaks (búsqueda de secretos) | 8.30.1 |

Las facturas CFDI se leen con el lector de XML de .NET, sin biblioteca de terceros, y con las
definiciones de tipo y las entidades externas prohibidas.

Reglas de compilación y de dependencias:

- Las advertencias del compilador se tratan como errores y los tipos anulables están activos.
- Los analizadores de .NET corren en cada compilación, en su nivel recomendado.
- Los paquetes de NuGet tienen versión exacta y origen declarado.
- Las bibliotecas del navegador viven en el repositorio, con su huella SHA-256 en un manifiesto que
  una prueba revisa. La página no carga nada de una red externa.

## 2. Arquitectura

Es un monolito modular: un solo despliegue, con la contabilidad como núcleo. Dentro de ese núcleo
se aplica Clean Architecture: el dominio no conoce la base de datos ni la web.

### Proyectos de producto

| Proyecto | Qué hace |
|---|---|
| Compartido | Tipos comunes: resultado, RFC, empresa, sucursal y cliente (tenant) |
| Dominio contable | Pólizas, periodos, bancos y sus reglas |
| Aplicación contable | Casos de uso y las interfaces que necesitan |
| Infraestructura contable | EF Core, migraciones, almacén de adjuntos y lectura del Excel |
| Identidad | Usuarios, roles, segundo factor y políticas de permiso |
| Auditoría | Bóveda de eventos y limpieza de datos en los registros |
| Reportes | Motor genérico de reportes, sin conocer ninguno en particular |
| Fiscal | Lectura de CFDI y de documentos fiscales en PDF |
| Lector aislado | Programa aparte que abre los PDF fuera del proceso web |
| Web | Páginas, puntos JSON y armado de todas las piezas |

Hay además 4 proyectos de pruebas: arquitectura, unitarias, integración y pantalla.

### Dependencias

```mermaid
flowchart TD
    W[Web] --> AP[Aplicación contable]
    W --> IN[Infraestructura contable]
    W --> ID[Identidad]
    W --> LA[Lector aislado]
    IN --> AP
    IN --> DO[Dominio contable]
    AP --> DO
    AP --> AU[Auditoría]
    AP --> FI[Fiscal]
    ID --> AU
    LA --> FI
    AU --> RE[Reportes]
    DO --> CO[Compartido]
    FI --> CO
    RE --> CO
```

El diagrama omite flechas que no cambian la lectura: casi todos usan Compartido, y Web, Aplicación
e Identidad también usan Reportes.

### Cómo se vigilan las reglas

Las reglas de arquitectura no dependen de que alguien las recuerde. Un proyecto de pruebas las
revisa sobre los ensamblados, los archivos de proyecto, el modelo de EF Core y el texto del código.
En la última corrida pasaron 1,035 de 1,036 de esas pruebas; 1 se omitió. Algunos ejemplos:

- Cada proyecto solo puede depender de los que su renglón de una matriz permite.
- Compartido, Dominio, Reportes, Fiscal y Lector aislado no pueden usar EF Core ni ASP.NET Core.
- Toda entidad contable pertenece a un cliente, y todo índice único lo incluye.
- El código no puede pedir la hora directamente al sistema.
- Las vistas no llevan scripts ni estilos en línea.
- El Bicep compila sin advertencias y no abre la base de datos a todo Azure.

### Recorrido de una operación

1. La página recibe el formulario y lo convierte en un comando. No contiene reglas contables.
2. El caso de uso valida, carga las entidades y aplica la regla en el dominio.
3. Si el cambio se audita, un decorador registra la intención en la bóveda. Editar un borrador no.
4. Si la bóveda acepta, se guarda el cambio contable. Si no acepta, no se guarda nada.
5. Si el guardado falla después, se registra un segundo evento que lo dice.

Los dos registros viven en bases distintas y no comparten transacción. Una caída justo entre los
pasos 3 y 4 deja un evento de intención sin desenlace; en ese caso, el libro contable manda.

## 3. Patrones de diseño

Solo aparecen los que están en el código.

### Estructura

- **Casos de uso con comandos y consultas.** Cada escritura es un comando con su caso de uso; los
  reportes y las cuadrículas usan consultas aparte. Las páginas y los puntos JSON comparten los
  mismos casos de uso.
- **Puertos y adaptadores.** La aplicación define interfaces y la infraestructura las cumple. El
  almacén de adjuntos, por ejemplo, es una carpeta en desarrollo y Azure Blob Storage fuera de él.
- **Repositorio y unidad de trabajo.** Cada operación guarda una sola vez. Así un cambio contable
  entra completo o no entra.
- **Decorador.** La auditoría envuelve a los casos de uso de escritura, en lugar de repetirse en
  cada uno.
- **Resultado explícito.** Una regla rechazada regresa como resultado con sus mensajes. Las
  excepciones quedan para las fallas inesperadas.

### Datos

- **Aislamiento entre clientes en tres capas.** EF Core filtra cada lectura, una guarda revisa cada
  guardado y SQL Server aplica seguridad por fila. El cliente se fija al abrir la conexión y no se
  puede cambiar durante la sesión.
- **Concurrencia optimista.** Una versión de fila detecta que alguien más cambió el registro. El
  segundo usuario recibe un aviso y recarga, en vez de sobrescribir.
- **Candados con nombre.** SQL Server serializa las operaciones que no deben cruzarse, como
  encadenar eventos en la bóveda.
- **Idempotencia.**
  - El folio fiscal de cada CFDI es único por cliente, así que una factura no entra dos veces.
  - Una clave por operación evita duplicar un movimiento bancario si se repite el envío.
  - En la carga desde Excel, la huella del archivo avisa si ya se subió, y la de cada fila evita
    aplicarla dos veces.
- **Lectura en instantánea.** Un reporte que necesita varias consultas las hace sobre la misma foto
  de los datos, para que sus totales coincidan.
- **Vigencia en catálogos.** Un catálogo se da de baja con fecha, sin borrar su historia.

### Contabilidad y auditoría

- **Contrapóliza en lugar de borrado.** Una póliza contabilizada se cancela con otra que la
  revierte. También puede regresar a borrador, pero solo con el periodo abierto y con el mismo
  folio.
- **Invariante en el dominio.** Una póliza solo se contabiliza si sus cargos igualan a sus abonos.
  Un borrador sí puede guardarse descuadrado, y muestra su diferencia.
- **Bitácora de solo agregar.** Cada evento guarda un hash SHA-256 calculado con el del anterior.
  Un verificador recorre la cadena y señala dónde se rompe. El hash no lleva secreto: detecta un
  borrado o un cambio aislado, no una reescritura completa de la cadena.
- **Reloj inyectado.** La hora entra como dependencia y se guarda en UTC. Las pruebas pueden fijar
  la fecha de un cierre sin tocar la máquina.

### Reportes y archivos

- **Un solo motor de reportes.** Cada reporte declara sus columnas, filtros, permiso y totales. La
  cuadrícula, el Excel y el PDF salen de esa misma definición.
- **Estrategia de exportación.** Excel y PDF son dos implementaciones de una misma interfaz. Si el
  reporte rebasa el tope de filas, se rechaza antes de empezar el archivo.
- **Proceso aislado para leer PDF.** Sirve para que un archivo dañado o malicioso no tumbe la web.
  El programa hijo no recibe secretos, tiene 15 segundos como máximo y solo corren 2 a la vez.
- **Lectura por flujo del Excel.** El archivo de carga se lee por partes, sin abrir el libro
  entero, para acotar la memoria.

## 4. Azure

Hubo un ambiente de pruebas en Azure, que se dio de baja el 2027-01-01 al suspender el proyecto.
La infraestructura de producción quedó escrita en Bicep y apagada con un parámetro.

```mermaid
flowchart LR
    U[Navegador] -->|HTTPS| A[App Service]
    A -->|identidad administrada| S[(Azure SQL: operación)]
    A -->|identidad administrada| V[(Azure SQL: auditoría)]
    A -->|identidad administrada| B[Blob Storage]
    A -->|identidad administrada| K[Key Vault]
    A -->|registros| L[Log Analytics]
```

### Servicios del ambiente de pruebas

| Servicio | Nivel | Uso |
|---|---|---|
| App Service | B1, Linux | La aplicación web, sin contenedor propio |
| Azure SQL Database | 2 bases S0 | Una para la operación y otra para la auditoría |
| Key Vault | Permisos por rol | La llave que cifra las llaves de sesión |
| Blob Storage | Redundancia local | Adjuntos y llaves de sesión cifradas |
| Log Analytics | 30 días | Registros de la aplicación, con tope diario |
| Application Insights | Creado, sin uso | La aplicación no llegó a mandarle telemetría |
| Presupuesto | Mensual | Avisos al 80 % y 100 % gastado, y al 100 % pronosticado |

### Identidad y secretos

- La aplicación entra a SQL, Blob y Key Vault con una identidad administrada. Las cadenas de
  conexión no llevan contraseña.
- El servidor de SQL solo acepta cuentas de Microsoft Entra. El usuario y la contraseña de SQL
  están apagados.
- La pantalla que lee la bóveda usa una segunda identidad, que solo puede leer.
- Blob Storage no acepta llaves de cuenta ni acceso público.
- Los permisos se dan por contenedor y por llave, no sobre la cuenta completa.
- El cortafuegos de SQL solo admite las direcciones de salida de la aplicación y la de quien
  administra. Esas direcciones se comparten con otros clientes de Azure: acotan, no aíslan.

### Operación

- **Salud.** Una ruta dice si el proceso vive y otra si las dos bases abren. Azure vigila la
  primera: si cae la base, no reinicia la aplicación en círculo.
- **Registros.** Fuera de desarrollo, cada renglón sale en JSON, con hora UTC y un identificador que
  lo une con la respuesta y con el evento de auditoría.
- **Conservación.** Las bases se pueden restaurar a cualquier punto de los últimos 35 días. Los
  archivos borrados se conservan 35 días.

### Infraestructura como código

Todo está en Bicep: un archivo principal y 6 módulos. Antes de crear o cambiar algo se corre la
vista previa de Azure (*what-if*), y el dueño del proyecto autoriza sobre ese resultado. Pruebas
automáticas revisan el Bicep; por ejemplo, que ninguna cadena lleve contraseña y que producción
siga apagada.

### Publicación

1. Se generan los paquetes de migración y el de la aplicación desde un commit.
2. Una identidad de despliegue aplica las migraciones. La aplicación nunca migra al arrancar, y su
   usuario no puede cambiar el esquema.
3. Un guion publica el paquete. Después comprueba el despliegue, el contenedor nuevo, el tamaño del
   archivo principal y la ruta de salud.
4. La vuelta atrás es publicar el paquete anterior. Si hubo migraciones, en producción también
   habría que restaurar la base; en pruebas bastaba con volver a sembrarla.

La publicación se usó en el ambiente de pruebas. La vuelta atrás quedó escrita, pero **no consta
como probada**.

### Qué quedó solo escrito

| Pieza | Estado |
|---|---|
| Ambiente de producción, con plan propio | En Bicep; nunca se desplegó |
| Respaldos mensuales por 12 meses | En Bicep, solo para producción |
| Candados contra borrado de las bases | En Bicep, solo para producción |
| Alertas: 1 de salud y 3 de registros | En Bicep, solo para producción |
| Antivirus al subir archivos | En Bicep, solo para producción |
| Auditoría propia de Azure SQL | En Bicep, apagada |
| Reglas de red de Key Vault | En Bicep, apagadas |
| Telemetría hacia Application Insights | Especificada, sin código |
| Red privada entre servicios | No existe; se descartó por costo |

La spec de despliegue y observabilidad quedó sin terminar. Sí se implementaron algunas de sus
partes: los adjuntos en Blob Storage, las llaves de sesión cifradas con Key Vault y los
registros en JSON.

## 5. Automatizaciones

No hubo integración continua. Todo lo siguiente corrió en una máquina local.

### Al hacer un commit

Un gancho de git detiene el commit si falla alguno de sus pasos:

1. En la rama principal solo entran registros; el código va por rama.
2. gitleaks busca secretos en lo que se va a guardar.
3. Se revisa el formato de espacios de los archivos de C# modificados.
4. Si cambian las herramientas de coordinación o las locales, corren sus propias pruebas.

Otro gancho regenera la documentación y el diagrama de Gantt después de cada fusión.

### Compuerta de pruebas

Antes de fundir un paquete de cambios se corre todo, en serie: compilación sin advertencias,
arquitectura, unitarias, integración contra SQL Server, pantalla y formato. Los recorridos cortos
de extremo a extremo van aparte.

- Las pruebas largas se parten en trozos. Si uno se interrumpe, solo se repite ese, y al final se
  comprueba que la suma de los trozos cubra la lista completa.
- Las pruebas de pantalla no se reintentan. Una prueba intermitente sale a cuarentena con su
  pendiente anotado.
- Un guion falla si aparece una prueba omitida que no esté en la lista permitida.
- Un generador inventa un año contable completo: saldos, XML, movimientos de banco y 30 errores
  sembrados a propósito. Ese año recorre el flujo entero, con 150 y con 900 filas por mes.

La última compuerta completa tardó 2 h 03 min: pasaron 8,941 de 8,977 pruebas, 36 se omitieron y
ninguna falló. No incluyó pruebas de mutación ni la prueba que está en cuarentena.

### Pantallas

- **Recorrido con capturas.** Guiones de Playwright siguen la guía de la usuaria sobre una base
  recién sembrada. El último hizo 113 de 113 pasos sin error y dejó 356 capturas.
- **Manual en PDF.** Otro guion une el texto de la guía con esas capturas, según un mapa que
  asigna cada imagen a su ejercicio.
- **Sondas de navegador.** Guiones cortos comprueban en pantalla si un defecto concreto quedó
  corregido. Corrieron en local y en el ambiente de pruebas. Algunas no concluyen cuando los datos
  sembrados no traen el caso.
- **Paseo en video.** Una herramienta recorre la aplicación, resalta cada paso, lo narra con voz
  sintética y graba la pantalla.

### Datos y publicación

- Guiones para borrar, recrear y sembrar la base local. Se niegan a correr contra otro servidor.
- Un guion que borra y vuelve a sembrar la base del ambiente de pruebas. Tiene modo de simulacro y
  exige escribir una frase de confirmación.
- Un guion que genera los paquetes de migración y se niega si hay cambios sin guardar en git.

### Control de los agentes de IA

- Un gancho revisa cada encargo antes de lanzar a un agente. Lo rechaza si falta, por ejemplo, el
  modelo, los pendientes del módulo o la parte de seguridad.
- Otro impide fundir un cambio de código cuyo resumen no traiga los resultados de seguridad y de
  datos.
- Otros dos anotan las promesas del coordinador y le recuerdan decisiones anteriores.

## 6. Seguridad

### Acceso

- **Segundo factor obligatorio** con códigos temporales (TOTP). Quien no lo tiene solo puede entrar
  a la pantalla para inscribirse.
- **Negar por omisión.** Una página sin permiso declarado exige sesión con segundo factor. Las
  demás usan políticas con nombre, y una prueba busca las que falten.
- **Contraseñas** de 12 caracteres como mínimo. Se comparan con un servicio público de contraseñas
  filtradas, al que solo se le mandan los primeros 5 caracteres del resumen.
- **Bloqueo** de 15 minutos después de 5 intentos fallidos.

### Límite de peticiones

Al rebasar un límite, el sistema responde con el código 429 y deja un evento en la auditoría.

| Petición | Límite | Se cuenta por |
|---|---|---|
| Envíos en las páginas de acceso | 5 por minuto | Dirección IP |
| Administración de usuarios | 10 por minuto | Dirección IP |
| Sin sesión | 300 por minuto | Dirección IP |
| Lecturas | 300 por minuto | Usuario |
| Escrituras | 60 por minuto | Usuario |
| Adjuntos | 20 por minuto | Usuario |
| Exportaciones a Excel | 40 cada 10 minutos | Usuario |

Los contadores viven en la memoria de cada instancia. Con varias instancias, el límite real crece.

### Navegador

- La política de contenido solo permite recursos del propio sitio, sin scripts ni estilos en línea,
  y prohíbe mostrar la aplicación dentro de otra página.
- Todos los formularios llevan protección contra envíos falsificados. Las cookies van marcadas como
  seguras e inaccesibles para los scripts.

### Datos y secretos

- Las llaves que protegen la sesión se guardan fuera del proceso y se cifran con Key Vault.
- Los archivos subidos se revisan por su contenido, no por el tipo que declara el navegador. Se
  guardan fuera de la carpeta pública.
- Los registros técnicos pasan por un filtro que quita datos sensibles.
- La versión publicada no incluye los sembradores ni el documento OpenAPI.

### Auditoría ASVS 5.0

Se auditaron los 17 capítulos, niveles 1 y 2, contra el archivo oficial de OWASP. La hicieron
agentes de IA del propio proyecto: no es una certificación externa.

| Resultado | Requisitos |
|---|---|
| Se cumplen | 144 de 186 aplicables |
| No se cumplen | 17 de 186 aplicables |
| Sin verificar | 25 de 186 aplicables |
| No aplican | 67 de 253 revisados |

Los 17 que no se cumplen se reparten así: criptografía 4, protección de datos 4, autenticación 2,
configuración 2, registros 2, validación 1, archivos 1 y sesión 1.

Además, desde el 2026-10-31 cada spec nueva debía llevar una revisión de diseño basada en
*Designing Data-Intensive Applications*, con siete dimensiones. Se conservan 22 revisiones.

## 7. Cómo trabajaron los agentes de IA

Los agentes escribieron el código y las pruebas. Aarón fijó las reglas, aprobó las specs y decidió
lo que los agentes no podían decidir.

| Papel | Qué hace | Modelo |
|---|---|---|
| Coordinador | Reparte encargos, responde dudas, corre la compuerta y funde | Claude Fable |
| Autor | Escribe specs, código y pruebas en su propia rama | Claude Opus |
| Auditor | Revisa seguridad, datos y cierres de etapa | Claude Opus |
| Lector | Lee el cambio de otro agente y busca defectos | Claude Sonnet |

Reglas de trabajo:

- **Spec aprobada antes del código.** Aplica a cambios de más de 3 archivos, migraciones o
  contratos. Solo Aarón la aprueba. Los cambios chicos usan una ficha corta.
- **Encargo acotado.** Cada uno dice qué archivos toca el agente, qué tiene prohibido y qué debe
  reportar.
- **Prueba junto con el cambio.** En la última ronda, los defectos altos y medios que hallaron los
  lectores en los remates y en el paquete se corrigieron con una prueba que primero se vio fallar.
- **Lectura independiente.** Quien lee un cambio no es quien lo escribió. En esa misma ronda, los
  lectores encontraron 1 defecto alto y 6 medios antes de la compuerta.
- **Registro de decisiones.** Cada decisión queda con fecha y autor. Las que tomó un agente se
  marcan para que Aarón las revise.
- **Fallas a la vista.** El registro también guarda los errores del coordinador. Uno de ellos, en
  la última ronda, fue ordenar un cambio equivocado en la DIOT; un lector lo detectó y se deshizo.

Estas reglas no eliminaron los errores. Al cierre no había defectos altos abiertos conocidos; sí
quedaban medios y bajos.

## 8. Lo que no tiene

Para que nadie lo suponga:

- No hay integración ni despliegue continuos.
- No hay microservicios, cola de mensajes ni caché de datos. El patrón *outbox* se dejó fuera
  hasta que un caso lo pidiera.
- No hay pruebas de mutación en la compuerta.
- No hubo usuarios reales: la contadora no alcanzó a validarlo.
