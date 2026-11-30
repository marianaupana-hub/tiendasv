# Seven Roses
Punto de venta, inventario y tickets para tienda (celular y computadora).

## Ejecutar en tu computadora
`node server.js` y abre http://localhost:3000 (la página está en la carpeta `docs`).

## Publicar en GitHub Pages (HTTPS, necesario para la cámara del iPhone)
Desde la carpeta del proyecto, sube el código al repositorio:

```sh
git init
git branch -M main
git remote add origin https://github.com/marianaupana-hub/tiendasv.git
git add .
git commit -m "Publicar Seven Roses"
git push -u origin main
```

En GitHub, abre Settings > Pages y selecciona la rama `main` y la carpeta `/docs`.
La página estará en https://marianaupana-hub.github.io/tiendasv/

## Firebase
La app inicia sesión con Google y valida el rol en `admins/{uid}`. En Firebase
Console, habilita Google en Authentication > Sign-in method y agrega
`marianaupana-hub.github.io` en Authentication > Settings > Authorized domains.

Los datos compartidos de Seven Roses se guardan en
`facturasUsers/CebhzopoNTX70krUuVqv7aELAew2/records/sevenroses_v1_*`; la app conserva
los demás registros. Las reglas permiten al propietario acceder a sus registros y
al UID autorizado `bl2RfPTMp5h7opLSoPQh5MgdpM72` compartirlos con rol `manager`.
Las reglas de Firestore se mantienen en `firestore.rules` y se publican junto con
`firebase.json`.

La propietaria y Angie pueden administrar por separado los permisos de cada cuenta
desde **Equipo y permisos**. Las secciones se mantienen visibles para el personal;
las que no tengan permiso aparecen deshabilitadas. Se pueden autorizar Dashboard,
Punto de Venta, pedidos propios, entradas de stock, Reportes, Finanzas, Productos,
Categorías, Clientes y Sucursales. **Equipo y permisos**, exportaciones, retiros,
cierre de caja y cobro de deudas siguen reservados para administración.
El historial muestra y permite filtrar las ventas por quien inició sesión al
registrarlas; solo la propietaria y Angie pueden borrar ventas, no el personal.
Al borrar una venta, el sistema devuelve sus unidades al inventario y, si el efectivo
pertenece a la caja abierta, lo descuenta del saldo esperado. En Finanzas, solo la
propietaria y Angie pueden borrar movimientos; los retiros y cobros de deuda de la
caja abierta corrigen el saldo, y borrar un cobro de deuda restaura la deuda pendiente.
Las cuentas de personal autorizadas son Interfer (`interferusuario@gmail.com`) y
Cuyaneimi (`cuyaneimi@gmail.com`); ambas comienzan con acceso a Punto de Venta y
pedidos. Qsucely ya no está autorizada.

Los permisos de Productos y Reportes incluyen acceso a los costos de compra; Finanzas
incluye datos de ventas y caja; Dashboard muestra resumen de ventas y caja; Clientes
incluye sus nombres y teléfonos. Habilítalos solo para cuentas de confianza. Punto
de Venta y Entradas de stock usan un catálogo sin costo de compra. Las reglas de
Firestore aplican los permisos también a los datos, no solo al menú.

### Avisos de ventas por correo
Las ventas nuevas se envían a Angie desde una función privada de Firebase. El aviso
incluye número, fecha, sucursal, forma de pago, total y productos; no incluye nombre
ni teléfono del cliente. No se envían avisos retroactivos de ventas anteriores.

Para activar el envío, habilita el plan Blaze de Firebase y configura un proveedor
SMTP (por ejemplo, Gmail con contraseña de aplicación o un proveedor de correo).
No uses la contraseña normal de Gmail ni guardes secretos en Git. Desde la carpeta
del proyecto, crea estos secretos; Firebase CLI solicitará cada valor:

```sh
firebase functions:secrets:set SMTP_HOST --project tienda-3d54d
firebase functions:secrets:set SMTP_PORT --project tienda-3d54d
firebase functions:secrets:set SMTP_USER --project tienda-3d54d
firebase functions:secrets:set SMTP_PASSWORD --project tienda-3d54d
firebase functions:secrets:set SALES_NOTIFICATION_TO --project tienda-3d54d
```

Para Gmail normalmente se usa `smtp.gmail.com`, puerto `465` o `587`, el correo
emisor y una contraseña de aplicación. Para el último secreto, usa el correo de Angie
que recibirá los avisos. Después publica las reglas y la función:

```sh
firebase deploy --only firestore:rules,functions --project tienda-3d54d
```

## Datos
Se guardan en el navegador y se sincronizan con Firebase al iniciar sesión. Respalda
con los botones CSV del Historial.

En Reportes puedes consultar las unidades y ventas de hoy, los últimos 7 días o 30
días, elegir una fecha específica y ver el total de cada día; toca un día para revisar
sus ventas. También muestra el valor estimado del inventario actual a costo y a precio de venta.
El costo se calcula con el costo registrado por producto y las existencias actuales;
no representa un historial de los pagos reales de cada compra.

En Punto de Venta puedes cobrar una venta con un solo método o elegir **Pago mixto**
y repartir el total entre efectivo, transferencia, tarjeta y/o crédito. El sistema
valida que la suma coincida con el total, registra en caja solo la parte en efectivo
y deja como deuda únicamente la parte a crédito. Los métodos y sus importes aparecen
en tickets, facturas, WhatsApp, historial y reportes. Está disponible para toda cuenta
con permiso de Punto de Venta, incluido el personal de Interfer.

Finanzas calcula una retención del 1.5% solo sobre el importe pagado con tarjeta; no
aumenta el total de la clienta. Muestra el neto esperado de esos pagos, el costo de
los artículos vendidos y una ganancia bruta estimada después de la comisión. Al
registrar productos o entradas de stock, se guarda el costo unitario disponible para
estimar las compras. Las ventas y compras antiguas que no tengan un costo histórico
se estiman con el costo actual del producto. Estas cifras no incluyen otros gastos.
Los costos históricos y de compras se guardan en registros privados y no se comparten
con las cuentas de Punto de Venta o Entradas de stock.

En el carrito se puede aplicar un descuento por porcentaje o por monto en quetzales.
El total, los pagos y el cambio se calculan sobre el precio rebajado; el descuento
queda guardado y aparece en el historial, los tickets, las facturas, WhatsApp y el CSV
de ventas.

Desde **Productos > Imprimir etiquetas / Guardar PDF** puedes imprimir todas las
etiquetas o elegir productos específicos y la cantidad por producto. La cantidad no
puede superar las existencias actuales; la impresión y el PDF usan la misma selección.

En **Productos**, el inventario está separado en **En stock** y **Agotados**. Puedes
usar los filtros visibles **Todos**, **En stock** y **Agotados** para ir directamente
a cada lista, buscar productos en ella y usar **Reponer / editar** para actualizar las
existencias de un artículo agotado.
