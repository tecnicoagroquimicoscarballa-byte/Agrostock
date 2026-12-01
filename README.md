# AgroStock — despliegue para Agroquímicos Carballa (5 técnicos)

**Estado:** aplicación PWA instalable; pruebas funcionales anteriores con una cuenta, móvil y tablet. **No se ha validado aún un despliegue de producción con cinco técnicos.** El código público en GitHub Pages es el mismo para todos.

## Enlace e instalación

Abrir: https://tecnicoagroquimicoscarballa-byte.github.io/Agrostock/?actualizar=115

- **Android (teléfono o tablet):** abrir en Chrome → menú ⋮ → *Instalar aplicación* o *Añadir a pantalla de inicio*.
- **iPhone o iPad:** abrir en Safari → botón Compartir → *Añadir a pantalla de inicio*.
- **Mac:** abrir en Safari → Compartir → *Añadir al Dock* (en macOS compatible). Alternativamente, utilizar el navegador.
- **Windows:** abrir en Chrome o Edge → menú del navegador → instalar aplicación/web app si se ofrece.

No hace falta instalar un APK ni publicar en una tienda para probar esta PWA.

## Modelo actual de usuarios (IMPORTANTE)

AgroStock **NO implementa hoy cinco cuentas de usuario autenticadas, un panel de administrador ni permisos individuales**. Se guarda una base local en IndexedDB de cada navegador, y su copia se sincroniza con el **Google Drive de la cuenta autorizada** mediante `drive.appdata`.

- **Carteras separadas:** cada técnico debe usar **su propia cuenta de Google** y sus dispositivos deben conectarse a **esa misma cuenta**. Así no se mezclan las bases remotas de cinco técnicos.
- **Móvil + tablet del mismo técnico:** ambos con la misma cuenta de Google para sincronizar sus datos.
- **Visión compartida del equipo:** no está implementada; usar cinco cuentas de Google diferentes NO produce una vista centralizada ni comparte automáticamente clientes entre técnicos.
- **No cambiar de cuenta Google en una misma instalación que ya contiene datos reales**, porque el programa aún no dispone de bloqueo por identidad de usuario y podría mezclar registros locales con la nueva cuenta.
- Si dos técnicos comparten una misma cuenta Google, **compartirán el conjunto de datos y el perfil técnico**, por lo que no equivale a cinco accesos independientes.
- Límite actual: 100 clientes activos por base de datos. No hay un límite global de cinco técnicos aplicado por servidor.

## Antes de registrar clientes y movimientos reales

1. **Guardar copia de los datos de pruebas** desde *Datos y copias → Copia de seguridad*. Verificar el fichero JSON descargado y conservarlo fuera del móvil.
2. **No borrar/resetear la copia de Drive** sin respaldo y revisión; no usar la acción *Usar datos de este dispositivo en Drive* como forma de incorporar técnicos.
3. **Separar pruebas y producción:** para empezar desde una base vacía, definir primero el procedimiento de migración sin sacrificar la copia de pruebas ni las fichas del catálogo; un reinicio de pruebas puede eliminar información.
4. **Comprobar la configuración OAuth de Google Cloud** (audiencia, publicación o usuarios de prueba) con las cinco cuentas previstas. La autorización puede caducar; la sincronización necesita internet y una autorización activa.
5. Con **cada técnico y sus dos dispositivos**, introducir un cliente ficticio, producto, compra, aplicación, revisión, visita y pedido; comprobar en ambos equipos conteos, lotes y movimientos. Probar también el funcionamiento sin conexión y posterior sincronización.
6. Comprobar **conflictos de edición simultánea**: algunas ediciones divergentes detienen la sincronización para proteger la información. No utilizar el botón de sustitución de Drive para resolver conflictos sin respaldos.
7. Definir **responsable de copias**: copia JSON periódica en un lugar seguro y prueba real de restauración.
8. Confirmar con cada técnico que su versión coincide y que se mantiene actualizada **solo hacia versiones superiores**.

## Limitaciones verificadas en el código

- La aplicación es código estático; **GitHub Pages no almacena los datos de los agricultores**. No subir datos de clientes ni contraseñas a un repositorio público.
- La sincronización actual emplea la **carpeta appDataFolder privada por cuenta Google**. No existe un servidor multiusuario ni auditoría centralizada.
- Los permisos de Drive son temporales; después de cerrar la app puede ser necesaria una nueva autorización.
- Las fotografías de documentos pueden incrementar mucho el tamaño de la base JSON; hay que ensayar sincronización con documentos reales antes de incorporarlos masivamente.
- Avisos y alertas se muestran al abrir la aplicación; no son notificaciones remotas garantizadas.
- El dictado por voz depende del dispositivo y navegador.
- La app **no sustituye automáticamente el cuaderno reglamentario** ni acredita obligaciones legales sobre fitosanitarios.

## Recomendación de despliegue

**Fase 1:** un técnico piloto con datos reales limitados y copias de seguridad verificadas.

**Fase 2:** los otros cuatro técnicos, después de comprobar el aislamiento de cuentas, instalación, sincronización entre sus propios dispositivos y procedimiento de recuperación.

**Fase 3 (si se necesita):** autenticación de cinco usuarios y base de datos centralizada con permisos individuales y supervisión de Carballa. Esta funcionalidad requiere desarrollo adicional; no está incluida en la PWA actual.
