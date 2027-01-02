# Protorke

ERP contable web, hecho a la medida para una empresa comercial mexicana. Su usuaria principal es
una contadora, y el primer módulo cubre la contabilidad y los estados financieros.

[English version](README.en.md)

> Este repositorio es una vitrina: describe el proyecto y no incluye el código, que es privado.
> Las pantallas son de una instalación local con datos de ejemplo.
> Se ocultaron algunas etiquetas internas de las pantallas.

**Video:**
[recorrido de 1 minuto 46 segundos](https://aaronfloresdotnet.github.io/protorke-vitrina/).
Son las pantallas de abajo en diapositivas, con subtítulos; no es una grabación en vivo. La voz es
sintética y no lleva música. También están el
[archivo](video/protorke-demo.mp4) (7 MB) y su [guion](guion-de-video.md).

## El problema

La contabilidad partía de un concentrado en Excel y de facturas electrónicas (CFDI, en XML) que
había que cruzar con los bancos y con los impuestos del mes. Protorke lleva ese trabajo a un solo
sistema: cada factura, pago y movimiento bancario termina en una póliza que cuadra, y los reportes
salen de esas pólizas.

## Qué hace

- **Pólizas:** captura, borradores, adjuntos y cancelación con contrapóliza. Una póliza
  contabilizada no se borra ni se edita en su lugar.
- **Facturas CFDI:** importación de XML en lote, detección de duplicados y propuesta de borrador.
- **Provisiones y pagos:** facturas por pagar, vencimientos, pagos parciales y retenciones.
- **Bancos:** movimientos, conciliación mensual y posición bancaria.
- **Periodos:** saldos iniciales, pólizas recurrentes, cierre mensual y cierre anual.
- **Estados financieros:** balanza, auxiliares, balance general, estado de resultados, flujo de
  efectivo, origen y aplicación, y consolidación entre empresas.
- **Impuestos:** IVA por flujo en tres vías (contabilidad, XML y SAT), retenciones, impuestos del
  mes y archivo de la DIOT (la declaración de operaciones con proveedores).
- **Carga inicial:** lectura del Excel, revisión fila por fila y aplicación mes a mes.
- **Administración:** usuarios, roles y bóveda de auditoría.

Los reportes se exportan a Excel y PDF.

## Cómo está construido

Es un monolito modular con Clean Architecture: un solo despliegue, con módulos separados y
dependencias entre capas que una prueba automática vigila.

```mermaid
flowchart TD
    N[Navegador: HTMX y Tabulator] --> W[Web: Razor Pages]
    W --> A[Aplicación: casos de uso]
    W --> I[Infraestructura: EF Core]
    W --> S[Identidad, Auditoría y Reportes]
    I --> A
    A --> D[Dominio contable]
    A --> F[Fiscal: lectura de CFDI]
    I --> B[(SQL Server con seguridad por fila)]
```

- **Pila:** .NET 10, Razor Pages, HTMX, Tabulator, EF Core 10 y SQL Server. Las pruebas usan
  xUnit y Playwright.
- **Separación de clientes (multi-tenant):** se aplica en tres lugares: filtros de EF Core, una
  guarda al guardar y la seguridad por fila de SQL Server.
- **Seguridad:** segundo factor obligatorio para todos los usuarios, permisos por operación,
  política de contenido sin scripts en línea y lectura de PDF en un proceso aislado.
- **Auditoría:** la bóveda solo permite agregar, y cada evento se encadena al anterior con un hash.
- **Azure:** App Service, Azure SQL, Key Vault y Blob Storage, descritos en Bicep y conectados con
  identidad administrada, sin contraseñas. Solo existió el ambiente de pruebas.
- **Automatizaciones:** búsqueda de secretos en cada commit, compuerta de pruebas, recorrido de
  pantallas con capturas y manual en PDF. Todo corrió en una máquina local.

Detalle técnico: [pila, patrones de diseño, Azure, automatizaciones y seguridad](ARQUITECTURA.md).

## Cómo se trabajó

1. **Specs antes que código.** Cada pieza empezó con una especificación escrita. Solo Aarón podía
   aprobarla.
2. **Agentes de IA coordinados.** Un agente coordinador repartía encargos acotados; otros
   escribían código, leían los cambios y recorrían las pantallas.
3. **Pruebas en tres capas.** Lógica y arquitectura, integración contra SQL Server, y pantalla en
   un navegador real. Cada cambio debía llevar su prueba.
4. **Revisión de seguridad y de datos.** Auditoría interna contra OWASP ASVS 5.0, niveles 1 y 2, y
   revisiones de diseño basadas en *Designing Data-Intensive Applications* (DDIA).
5. **Registro de decisiones.** Cada decisión quedó escrita con su fecha y su autor.

Las pruebas corrieron en una máquina local; no había integración continua en la nube.

## Cifras

Medidas el 2027-01-01 sobre la rama principal del repositorio privado.

| Qué | Cifra |
|---|---|
| Periodo de trabajo | del 2026-10-27 al 2027-01-01 |
| Commits en la rama principal | 7,197 |
| Proyectos de la solución | 14 (10 de producto y 4 de pruebas) |
| C# de producto, sin migraciones | 493 archivos, 102,667 líneas |
| C# de migraciones, casi todo generado | 191 archivos, 207,591 líneas |
| C# de pruebas | 1,486 archivos, 248,608 líneas |
| Migraciones de base de datos | 94 |
| Páginas Razor con ruta propia | 55 |
| Specs implementadas | 20 de 21 |
| Revisiones de diseño DDIA | 22 |

Última corrida completa de pruebas, del 2027-01-01. Ninguna falló; 36 de 8,977 se omitieron.

| Grupo | Pasan |
|---|---|
| Arquitectura | 1,035 de 1,036 |
| Unitarias | 3,167 de 3,171 |
| Integración | 4,051 de 4,082 |
| Pantalla | 584 de 584 |
| Humos (recorridos cortos de extremo a extremo) | 104 de 104 |
| **Total** | **8,941 de 8,977** |

Esa corrida no incluye pruebas de mutación ni una prueba en cuarentena, que no se corre. Se hizo en
una máquina local, no en el ambiente de pruebas de Azure.

Auditoría interna ASVS 5.0: de 253 requisitos revisados, 186 aplican al sistema. De esos 186, 144
se cumplen, 17 no se cumplen y 25 quedaron sin verificar. No es una certificación externa.

## Pantallas

**Inicio de sesión.** Correo y contraseña, el primer paso de la entrada.

![Inicio de sesión](pantallas/01-inicio-de-sesion.jpg)

**Segundo factor.** Código temporal, obligatorio para todos los usuarios.

![Segundo factor](pantallas/02-segundo-factor.jpg)

**Tablero.** Pendientes del mes: borradores, vencimientos, conciliación y cuadre.

![Tablero](pantallas/03-tablero.jpg)

**Póliza de pago.** Pago de honorarios con retenciones de ISR e IVA y su desglose para la DIOT.

![Póliza de pago con retenciones](pantallas/04-poliza-de-pago-con-retenciones.jpg)

**Importación de XML.** Resultado de un lote, con el borrador de póliza propuesto.

![Importación de facturas XML](pantallas/05-importar-facturas-xml.jpg)

**Provisiones.** Facturas por pagar, con su saldo y su vencimiento.

![Provisiones por pagar](pantallas/06-provisiones-por-pagar.jpg)

**Conciliación bancaria.** Partidas del sistema frente a las del banco, con diferencia en cero.

![Conciliación bancaria](pantallas/07-conciliacion-bancaria.jpg)

**Cierre de periodo.** Avisos de lo que falta y cuadre del mes antes de cerrar.

![Cierre de periodo](pantallas/08-cierre-de-periodo.jpg)

**Balanza de comprobación.** Saldos y movimientos por cuenta.

![Balanza de comprobación](pantallas/09-balanza-de-comprobacion.jpg)

**Balance general.** Activo, pasivo y capital.

![Balance general](pantallas/10-balance-general.jpg)

**Estado de resultados.** Ingresos, costos y gastos, con gráfica.

![Estado de resultados](pantallas/11-estado-de-resultados.jpg)

**Flujo de efectivo.** Entradas y salidas de bancos y cajas.

![Flujo de efectivo](pantallas/12-flujo-de-efectivo.jpg)

**IVA en tres vías.** Compara contabilidad, XML y SAT; aquí la columna del SAT está sin capturar.

![IVA en tres vías](pantallas/13-iva-tres-vias.jpg)

**Impuestos del mes.** IVA, retenciones e ISR provisional, mes por mes.

![Impuestos del mes](pantallas/14-impuestos-del-mes.jpg)

**Carga desde Excel.** Cada fila se clasifica y se explica antes de aplicar el mes.

![Carga desde Excel](pantallas/15-carga-desde-excel.jpg)

**Bóveda de auditoría.** Quién hizo qué y cuándo; nadie edita ni borra lo registrado.

![Bóveda de auditoría](pantallas/16-boveda-de-auditoria.jpg)

## Estado

El proyecto está suspendido. El MVP quedó terminado en un ambiente de pruebas en Azure, con datos
sembrados. Ese ambiente se dio de baja el 2027-01-01, al suspender el proyecto. La contadora no
alcanzó a validarlo.

La spec sin implementar, de 21, es la de despliegue y observabilidad. Al cierre no quedaban
defectos abiertos de nivel alto; sí quedaban pendientes de nivel medio y bajo.

## Qué hizo Aarón

Aarón dirigió el proyecto: definió el alcance y las reglas de trabajo, decidió la arquitectura,
aprobó las specs, resolvió las dudas de negocio y revisó los resultados. Los agentes de IA
escribieron el código y las pruebas bajo esas reglas.
