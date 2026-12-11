# AgroStock — despliegue Carballa para cinco técnicos

## Navegación simplificada — v132 (11 de diciembre de 2026)

- **Barra principal**: Inicio → **Visitas** → Clientes → Productos → Datos y copias.
- **Inicio**: ya no muestra un segundo título «Gestión de clientes» ni los accesos redundantes a Clientes y Productos. Conserva **Nueva visita**, **Nuevo pedido**, entrada rápida plegable y últimos movimientos cuando existan.
- **Pestaña Visitas**, en este orden: **Nueva visita** (formulario primero), **Visitas en curso**, **Buscar visitas anteriores** por agricultor, fecha o parcela. Al crear una visita se abre directamente su cuaderno para añadir notas dictadas/escritas y fotografías. Se permite **Finalizar** y **Reabrir** una visita sin duplicarla. Las visitas anteriores sin estado se muestran como finalizadas, conservando todos sus datos.
- Los cambios de estado de una visita se guardan en `visitStatuses`, **eventos independientes por ID**, para permitir la sincronización entre los dispositivos del técnico sin alterar la visita original. También se incluyen en la exportación e importación de fichas de clientes.
- **Ficha de agricultor**: solo una fila de pestañas principales **Existencias · Historial · Aplicaciones · Visitas · Más**. Se elimina la fila inicial de accesos duplicados. Dentro de **Existencias** queda «Registrar movimiento» (que permite seleccionar compra, aplicación, revisión o salida) y la consulta de existencias por producto. En **Visitas** se puede crear otra visita para ese agricultor. En **Más** se organizan Plan de abonado, Pedidos, Documentos, Alertas y opciones de compartir/archivar.
- No se cambia el modelo de cálculo de existencias, FIFO, asignación de lotes, sincronización habitual ni se borran registros al publicar esta versión.
- Comprobadas sintaxis de JavaScript y pruebas unitarias simuladas de estado de visitas y ficha de cliente; **pendiente verificar flujo completo en móvil/tablet y con Google Drive real**.


## Simplificación y comienzo desde cero — v129 (10 de diciembre de 2026)

- **Inicio**: enlaces a Clientes, Productos, Visitas y Pedidos; formulario de voz/texto plegable y últimos movimientos (solo cuando existan), sin contadores de prueba ni alertas superpuestas.
- **Datos y copias**: solo Google Drive (conectar, elegir cuenta, sincronizar), actualización de AgroStock y descarga de respaldo JSON. Excepcionalmente, hasta completar el primer borrado, un bloque plegado **«Preparar un comienzo desde cero»** permite un reinicio total.
- **Reinicio completo solicitado**: se vacían todos los registros del perfil (clientes, catálogo, directorio, productos, movimientos, visitas, notas y fotos de visitas, documentos, planes, alertas, pedidos, selecciones, etc.), incluidas las visitas anteriormente consideradas reales. La operación pide conexión a Drive, confirma por frase `EMPEZAR DE CERO`, descarga respaldo local, guarda una copia anterior de Drive en appData y reemplaza la copia principal en Drive por una base vacía con nueva generación `syncEpoch`. El bloque desaparece después de completarse. **Publicar esta versión NO borra ningún dato: el reinicio debe activarse en la aplicación conectada a la cuenta correcta.**
- Si el dispositivo secundario tiene datos de la generación anterior, actualizarlo a v129, pulsar «Sincronizar ahora», aceptar el reinicio de esa cuenta y conservar la copia descargada. El modo real antiguo no impide aceptar un reinicio nuevo expresamente confirmado.
- El catálogo y directorio de Carballa también se vacían, por petición de comenzar totalmente desde cero. Para recargarlos después, están los botones **«Cargar catálogo Carballa» en Productos** y **«Cargar directorio Carballa» en Clientes**.
- **Productos**: buscador «Mis productos», cinco referencias usadas recientemente debajo; búsqueda con acciones «Incorporar a cliente», «Editar ficha» y «Retirar». Al incorporar, se elige agricultor y se abre Compra o Revisión física con producto seleccionado, sin crear cantidades ficticias. Debajo queda el buscador del catálogo y la opción de añadir productos externos.
- La función de base maestra compartida y los controles avanzados quedan fuera de «Datos y copias», sin modificar por ahora su código ni conectarla automáticamente.
- Las copias anteriores, tanto JSON descargados como respaldo remoto, se conservan expresamente para recuperación; no equivale a una eliminación irreversible de todos los archivos de respaldo.
- Antes de usar datos reales conviene verificar en móvil y tablet la instalación, sincronización, stock, y copia de seguridad. Las pruebas en este despliegue son de sintaxis/código; no se ha verificado el reinicio real de Drive con la cuenta del usuario.


## Cuaderno de visitas y protección de datos reales — v126 (10 de diciembre de 2026)

- En **Clientes → productor → Visitas**, o **Cuaderno de visitas**, se puede abrir una visita antigua o crear una nueva. **Dentro de cada visita** se añaden notas por escrito, dictados que se guardan como texto, y fotografías comprimidas. Son **elementos separados** `visitEntries` con `visitId`, sincronizados por ID en el mismo Drive del técnico; **no** se crea una visita nueva por cada nota.
- Los elementos nuevos de cada visita viajan también en la exportación/importación JSON de cliente a partir de v126. Los datos antiguos del campo `notes` siguen apareciendo como nota inicial, sin migrarlos ni alterarlos. Las fotos y textos nuevos son parte del JSON de copia completa; se recomienda revisar el espacio de almacenamiento.
- En **Datos y copias → Limpiar registros de prueba**, el botón **«Marcar pruebas excepto visitas de Vázquez Feijóo y Galiñanes Varela»** preselecciona todas las operaciones de stock, pedidos y visitas excepto las de esos dos nombres. **No se modifica nada hasta que se revisen las casillas y se confirme** mediante la frase `LIMPIAR PRUEBAS`, descargando primero un respaldo.
- Si no se encuentran **ambos** productores entre las visitas, **no se preselecciona nada**. Las visitas de esas fichas están protegidas también frente a retirada manual de visita, mientras se mantenga este ajuste.
- La limpieza NO elimina automáticamente clientes, directorio común, catálogo, documentos, planes ni alertas. Este límite es intencional para no perder registros maestros ni información de referencia. Se pueden archivar clientes de prueba por separado después de revisar sus fichas.
- **No se ha borrado ningún registro del móvil o Drive al publicar la versión**. Antes de trabajar en dos dispositivos actualizar ambos a v126, crear un respaldo JSON, abrir las visitas de ambos productores y verificar notas/fotos. El dictado guarda texto transcrito, no audios.


## Limpieza selectiva de pruebas — v122 (10 de diciembre de 2026)

La app no dispone de una etiqueta histórica fiable que distinga automáticamente pruebas de trabajo real. **No se deben eliminar todos los registros por fecha ni reiniciar la cartera:** ya existen visitas reales.

En **Datos y copias → Limpiar registros de prueba — selección segura** puedes revisar y marcar:
- Operaciones de compra, aplicación, revisión y otras salidas (agrupadas por operación); también las asignaciones de lotes relacionadas.
- Visitas antiguas de prueba.
- Pedidos de prueba.

Después de seleccionar, se solicita confirmación escrita **LIMPIAR PRUEBAS**, se descarga una copia completa con nombre único y se guardan marcas de retirada en `deletedRecords`. Esto conserva el original en el JSON bruto pero lo excluye de los listados, exportación habitual de movimientos, existencias, lotes y cálculos de stock. Las marcas se fusionan por ID a través de Google Drive para no recuperar las operaciones retiradas desde el otro dispositivo. Se arrastran asignaciones o regularizaciones que dependan de movimientos retirados y se notifica en la confirmación el número final de líneas afectadas.

**Antes de usar:** actualizar todos los dispositivos del técnico a v122, descargar una copia y revisarla, seleccionar solo pruebas, y después sincronizar en ambos dispositivos. No se ha ejecutado ningún borrado remoto de datos reales por la publicación de la actualización.

**Limitaciones:** No incluye limpieza selectiva de documentos, planes de abonado, alertas, clientes ni productos. No se ha realizado prueba E2E con Drive real; el usuario debe verificar saldos y lotes después. Dispositivos con versión anterior pueden mostrar movimientos retirados o realizar un reinicio incompatible. Los datos brutos retirados permanecen en la copia por trazabilidad: no es una eliminación definitiva de datos personales.


## Paso seguro a uso real — v120 (3 de diciembre de 2026)

**No se ha borrado ni migrado automáticamente ningún dato de usuario.** Las visitas registradas previamente permanecen en la base local y en el Drive privado de su técnico cuando se sincronizan.

1. Abrir la versión **v120** con `?actualizar=120` en los dispositivos que ya tengan datos. En el dispositivo que contiene las visitas reales, ir a **Datos y copias → Descargar copia completa**; guardar el JSON en un lugar seguro y confirmar que existe.
2. En **Datos y copias → Modo de trabajo real**, pulsar «Activar modo real y descargar respaldo». Esta preferencia se guarda en la base de datos del técnico y se combina por sincronización. Bloquea los reinicios masivos de pruebas y la sustitución completa de Drive desde esta versión.
3. **No usar «Reiniciar datos de prueba», «Reiniciar productos» o «Borrar movimientos de prueba»** para limpiar una cartera que contiene visitas o movimientos reales. No podemos identificar automáticamente los datos de prueba.
4. Si hay **visitas o pedidos de prueba**, usar «Eliminar esta visita» o «Eliminar este pedido» en el listado pertinente: se descarga copia y se crea una marca de retirada sincronizable. El registro original permanece en la base como evidencia para recuperación; deja de mostrarse en listados y exportaciones de visitas/pedidos. Los movimientos de stock no se eliminan por este método.
5. Para corregir existencias, entrar en un cliente → **Existencias** → tocar el producto → **Revisar existencias de este producto**; indicar lo observado en almacén y confirmar. También hay accesos directos a «Registrar compra» y «Registrar aplicación». No se sobrescribe retroactivamente la operación anterior.
6. Antes de trabajar en dos dispositivos, actualizar **ambos** a v120, usar la misma cuenta del técnico, comprobar la copia de seguridad y hacer una prueba de sincronización.

**Limitaciones importantes:** el modo real es una protección en el código nuevo, no un control administrativo de servidor. Si un dispositivo sigue usando código antiguo, podría ofrecer los botones antiguos de reinicio: actualizarlo antes de seguir. Las eliminaciones individuales son retiradas lógicas, no borrado irreversible. Una limpieza selectiva compleja de movimientos históricos o lotes de prueba sigue requiriendo revisión manual y copias de seguridad.


**Versión de código: v132 (11 de diciembre de 2026).** PWA en https://tecnicoagroquimicoscarballa-byte.github.io/Agrostock/?actualizar=132

## Arquitectura

1. **Base maestra privada de Carballa** (nuevo, v117/v118): archivo `AgroStock_Carballa_Base_Maestra.json` alojado en Google Drive con las referencias del directorio y del catálogo Carballa. **No se publica en GitHub.** La cuenta administradora crea el archivo una sola vez; concede acceso de lectura a las cuentas de los cinco técnicos desde Google Drive. Cada técnico pega el ID de archivo en «Datos y copias → Base maestra privada Carballa», pulsa «Conectar base maestra Google» y «Consultar novedades». La aplicación incorpora solo las referencias nuevas o actualizaciones de directorio compatibles, y no reemplaza los productos ya existentes usados en movimientos. Con sesión de Drive autorizada, consulta novedades después de sincronizar sus propios datos.
2. **Datos de cada técnico**: base local en IndexedDB, sincronizada con **su propia cuenta de Google Drive** en `appDataFolder`. Dispositivos del mismo técnico deben usar la misma cuenta. No conectes una misma instalación a dos cuentas de técnicos sin procedimiento de migración y copia.
3. **Intercambio puntual entre técnicos** (v116, disponible por JSON): exportar ficha de cliente desde «Datos y copias». Cada importación añade solo IDs no vistos y detecta conflictos; antes de guardar se muestra un resumen y se descarga copia local. **Intercambio directo desde AgroStock todavía NO está implementado**.

## Primera configuración de la base maestra

1. Entrar con la **cuenta de Google que será propietaria de la base de Carballa**, preferiblemente una cuenta administrada por la empresa y distinta de las cuentas personales de los técnicos.
2. Comprobar que la instalación administradora tiene cargado el directorio Carballa y su catálogo; descargar antes copia JSON local en «Datos y copias».
3. Ir a «Datos y copias → Base maestra privada Carballa → Conectar base maestra Google». Consentir acceso `drive.file` si Google lo solicita.
4. Si el campo de ID está vacío, desplegar «Administración de Carballa» y pulsar «Crear base maestra privada». Se creará una sola vez. **Nunca crear una segunda base para un mismo equipo.**
5. En el Drive de la cuenta propietaria buscar `AgroStock_Carballa_Base_Maestra.json`; abrir «Compartir» y añadir los correos de los técnicos con rol **Lector**. No usar acceso «Cualquier persona con el enlace».
6. Entregar a los técnicos **solo el ID** del archivo. Cada técnico se conecta con la cuenta a la que se dio permiso y pulsa «Consultar novedades».
7. Para actualizar las referencias en el futuro, la persona propietaria importa/corrige el catálogo o directorio en su copia, conecta la base maestra y usa «Publicar cambios». Se descarga una copia anterior del archivo maestro y se impide eliminar por accidente códigos de la base previa. Los otros técnicos consultan novedades (o reciben cambios tras su sincronización automática, mientras el acceso a la base maestra permanezca autorizado).

**Alcance de seguridad y pruebas:** no está verificada aún en los cinco dispositivos ni en Google Cloud una autorización real al nuevo permiso `drive.file`. Los técnicos deben estar habilitados como usuarios de prueba del OAuth en Google Cloud si el proyecto sigue en modo de pruebas. Los tokens son temporales y no se guardan en la base. Si expira la sesión maestra, se requiere pulsar «Conectar base maestra Google». **No comenzar aún producción completa sin pruebas con dos cuentas separadas.**

## Instalación

- Android: Chrome → menú → «Instalar aplicación» o «Añadir a pantalla de inicio».
- iPhone/iPad: Safari → Compartir → «Añadir a pantalla de inicio».
- Mac compatible: Safari → Compartir → «Añadir al Dock».
- Windows: Chrome o Edge → instalar aplicación/web app si se ofrece.

## Plan de validación antes de datos reales

- Con la cuenta administradora, crear la base maestra a partir de datos de prueba y compartir con la cuenta de otro técnico solo como lector. Verificar que **no** puede modificar el archivo maestro, pero **sí** importar el directorio y catálogo.
- Verificar que un técnico nuevo recibe referencias idénticas (mismos IDs), pero no movimientos ni clientes activados de otros.
- Registrar dos movimientos diferentes sobre un agricultor de prueba en dos cuentas; intercambiar ficheros JSON y repetir importaciones. Esperar una única copia de cada movimiento y saldo resultante correcto.
- Comprobar que si el mismo ID tiene contenidos incompatibles se detiene el intercambio sin sobrescribirlo.
- Ensayar sin internet, reconexión, autenticación caducada y copias/recuperación.
- Evaluar tamaño de documentos/fotos y la sincronización con Google Drive.
- Crear cuenta propietaria de la base maestra bajo control de Agroquímicos Carballa, no del técnico 1.

## Limitaciones pendientes

- No hay cinco usuarios autenticados por un backend propio ni permisos de aplicación independientes; se usan permisos Google Drive por cuenta.
- **No está implementado el intercambio directo de fichas entre cuentas de técnicos.** El JSON es la vía de intercambio existente.
- Actualizaciones de productos existentes con códigos o unidades diferentes **no se aplican** automáticamente para evitar alteraciones de histórico.
- El sistema no constituye por sí solo un cuaderno reglamentario homologado ni verifica registros oficiales MAPA.
- Los archivos JSON descargados no están cifrados; intercambiarlos solo por canales autorizados.
- GitHub Pages contiene únicamente código estático; nunca subir datos reales ni credenciales al repositorio.
