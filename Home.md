# 1	Descripción de USO

Registrar el uso del dinero en términos sencillos que permitan evidencia quien tiene el dinero y en qué se destinó el dinero que no se tiene.

El sistema funciona con usuarios que debe estar autentificados en la plataforma. Los usuarios pueden realizar tres tipos de movimientos: Entradas, Salidas y Traslados

Para conocer el saldo que se tiene del dinero, se utilizarán para todos los usuarios las cuentas que requiera como: Caja, Bancos, etc. Con cada uno de ellos podrá realizar cualquiera de los tres movimientos.

# 2	Alcance

Modelará únicamente las funciones básicas de gestión del dinero, realizando el registro de las entradas de dinero en sus respectivas cuentas y la salida del dinero en cada cuenta.
Las transferencia o traslado se utiliza para mover el dinero entre las diferentes cuentas, por ejemplo si deseo tener dinero en efectivo, es un traslado de Banco a Caja.

•	No es un gestor de préstamos.
•	No gestiona multimoneda.
•	Las cifras sólo tendrán hasta dos decimales.

# 3	Diccionario

* **Tipo de movimiento**: Entrada	Es un registro de ingreso a una cuenta del usuario
* **Tipo de movimiento**: Salida	Es un registro de egreso a una cuenta del usuario
* **Tipo de movimiento**: Traslado	Es un movimiento de dinero entre cuentas del mismo usuario.
* **Usuario**:	Es la representación de una persona natural o jurídica en la aplicación y que tiene como objetivo hacer control del dinero
* **Cuenta**:	Es un agrupador de las entradas y las salidas, que permiten generar un saldo para indicar dónde está el dinero disponible o si tiene déficit.
* **Cuenta**: Caja	Es el dinero en efectivo que gestiona el usuario
* **Movimiento**:	Es el mayor nivel de detalle del movimiento del dinero. La aplicación no llevará el registro de cada cosa como existe en una factura de un supermercado. El movimiento es definido para llevar el total global de la compra hecha en el supermercado.
Cree tantos movimientos dependiendo de la cantidad de detalle que requiera, según las condiciones de soportes y acciones compartidas sobre la salida del dinero.
* **Saldo**:	El sado debe estar presente en cada cuenta.
* **Entidad**:	Es la persona, negocio, local, sobre el que recae la acción de uso del dinero.
* **Rol**:	Es el compendio de acciones que puede realizar dentro del sistema. El rol “Buyer” es un usuario operativo y sólo tiene acceso a los movimientos y reportes. El rol “Manager” tiene acceso a maestros, movimientos y reportes.



