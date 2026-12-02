# Red de Abasto — versión inicial B2B
Vista independiente: docs/abasto/index.html. Los accesos anteriores ahora redirigen al nuevo catálogo, publicaciones o control central. El código anterior se conserva en el historial de Git. El logotipo SVG representa embalaje y cuidado personal.
 
Modo demostración: los datos son ficticios y se guardan en el navegador. Desde Cuenta se alternan dos negocios. No se realizan compras, cobros ni envíos reales.
 
Conexión piloto: crear un proyecto Firebase separado, habilitar Auth correo/contraseña, añadir el dominio GitHub Pages a dominios autorizados y crear Cloud Firestore. Revisar y probar las reglas en firestore.rules (no son reglas de Realtime Database y no deben sustituir las existentes). Introducir la configuración web JSON en Cuenta desde cada dispositivo. No introducir credenciales administrativas. Verificar correo. Se publica un perfil comercial; contacto público opcional.
 
Las cotizaciones son solicitudes estimadas, no órdenes vinculantes. La validación de líneas, mínimos y stock ocurre en el cliente; un entorno productivo requiere validación autoritativa del servidor, límites de solicitudes, moderación/aprobación de negocios, pruebas de reglas y pruebas multiusuario. No hay reserva automática de stock, pagos, facturación ni migración de datos. No se deben usar datos sensibles durante el piloto.

Control central: requiere un usuario verificado y custom claim abastoAdmin=true asignado por un administrador mediante Firebase Admin SDK en un entorno seguro. Permite consultar perfiles y moderar publicaciones. No otorga acceso a cotizaciones de otros usuarios. No es un panel financiero.
