JOFSAC - SISTEMA WEB DE GESTIÓN Y SEGUIMIENTO DE COBRANZAS
===========================================================

CONTENIDO DEL PROYECTO
- index.html: estructura de la aplicación y pantalla de acceso.
- styles.css: diseño adaptable a escritorio y dispositivos móviles.
- app.js: navegación, permisos de interfaz, reglas de negocio y almacenamiento local.

CÓMO EJECUTAR EN VISUAL STUDIO CODE
1. Descomprime el archivo ZIP.
2. Abre Visual Studio Code.
3. Selecciona File > Open Folder y abre la carpeta JOFSAC.
4. Instala la extensión Live Server (Ritwick Dey), si aún no está instalada.
5. Haz clic derecho en index.html y selecciona Open with Live Server.
6. El sistema se abrirá en el navegador. Se recomienda usar localhost mediante Live Server; no abras el HTML directamente como archivo local porque el inicio de sesión utiliza Web Crypto.

CUENTAS DE DEMOSTRACIÓN

ADMINISTRADOR - acceso general
  Usuario: admin@jofsac.com
  Contraseña: 123456

RESPONSABLE DE COBRANZAS - acceso operativo limitado a su cartera asignada
  Usuario: mlopez@jofsac.pe
  Contraseña: Cobranzas123

JEFATURA - acceso de consulta
  Usuario: crojas@jofsac.pe
  Contraseña: Jefatura123

En la pantalla de inicio de sesión también se puede seleccionar el perfil de demostración para completar sus credenciales.

MÓDULOS INCLUIDOS
1. Dashboard y alertas de vencimiento.
2. Gestión de clientes: persona natural (DNI o carné de extranjería) y persona jurídica (RUC).
3. Documentos por cobrar: facturas, boletas y notas de pedido.
4. Seguimiento de cobranzas.
5. Avisos de cobranza.
6. Registro, verificación, observación y anulación de pagos.
7. Compromisos de pago.
8. Historial y bitácora de actividad.
9. Reportes y analítica.
10. Gestión de usuarios y roles.

ROLES DE DEMOSTRACIÓN
- Administrador: acceso general a todos los módulos y operaciones administrativas.
- Responsable de cobranzas: consulta la cartera asignada y registra gestiones, avisos, pagos y compromisos. No verifica ni anula pagos, no administra usuarios y no modifica los datos maestros de clientes o documentos.
- Jefatura: consulta dashboard, cartera, documentos, pagos, compromisos, historial y reportes; no realiza operaciones de escritura.

REGLAS PRINCIPALES
- El saldo de cada documento se calcula restando únicamente pagos verificados.
- Los pagos pendientes no reducen el saldo; reservan disponibilidad para evitar registrar importes por encima del saldo libre.
- Solo el Administrador puede verificar, observar o anular pagos en esta versión.
- La anulación de un pago verificado restaura el saldo y revierte su aplicación a los compromisos.
- Los compromisos se consideran cumplidos según los pagos verificados aplicados.
- Las alertas se generan 3 días antes, 1 día antes, el día del vencimiento y en hitos posteriores de mora, siempre que exista saldo pendiente.
- Abrir WhatsApp o correo no confirma un envío. El usuario debe registrar expresamente la confirmación.
- Una nota de pedido es un documento comercial y no equivale por sí sola a una factura o boleta.
- DNI, RUC y carné de extranjería se validan según tipo de persona y formato; no se consulta en línea la existencia de esos documentos ante RENIEC o SUNAT.
- El CSV usa separador punto y coma y codificación UTF-8 con BOM para facilitar su apertura en Excel.

ALMACENAMIENTO Y RESPALDO
- Los registros se guardan en localStorage del navegador y equipo donde se ejecuta la aplicación.
- El inicio de sesión puede recordar el usuario, pero no almacena la contraseña.
- Desde Gestión de usuarios se puede exportar o importar un respaldo JSON. La importación reemplaza los datos locales actuales; guarda una copia antes de hacerlo.
- No compartas archivos de respaldo: pueden contener datos personales y financieros de demostración o de pruebas.

ALCANCE Y LIMITACIONES IMPORTANTES
Esta entrega es un prototipo funcional académico/local. Está diseñado para demostración y pruebas con datos ficticios. No debe utilizarse para procesar dinero real ni almacenar información sensible de clientes reales.

La aplicación no tiene backend ni base de datos centralizada. Los datos no se sincronizan entre computadoras o usuarios. Los permisos por rol se aplican en la interfaz local y no constituyen una barrera de seguridad empresarial. La bitácora local puede modificarse desde el navegador. WhatsApp y correo se abren como enlaces o borradores; no hay envío automático. Tampoco existe integración bancaria ni conciliación automática.

Para operar realmente en una empresa se debe desarrollar y desplegar un backend seguro, base de datos central, autenticación y autorización validadas en el servidor, sesiones y controles de acceso robustos, auditoría inalterable, copias de seguridad, monitoreo, integración de mensajería, conciliación bancaria, pruebas de seguridad y procedimientos de continuidad.
