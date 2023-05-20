## Documentar cada tabla y sus atributos:
### Cliente
 La tabla cliente contiene todos los datos del cliente que realiza una compra donde:<BR>

•        IdCliente: corresponde al número de identificación del cliente.<BR>
• 	 Nombre: corresponde al nombre del cliente.<BR>
•        Dirección: dirección del cliente.<BR>
•	 Teléfono: teléfono del cliente<BR>
•	 Correo: correo del cliente<BR>

 ![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/e6bbe014-f92d-4261-80bf-e58e7b072f20)

### Pedido
La tabla pedidos almacena toda la información al momento de realizar un pedido donde:<BR>

•	IdPedido: corresponde a un código asignado a cada pedido realizado.<BR>
•	Fecha: corresponde a la fecha de la realización del pedido.<BR>
•	IdProducto: corresponde a un código asignado a cada producto de la tienda.<BR>
•	IdCliente: corresponde al número de identificación del cliente.<BR>
•	Cantidad: corresponde a la cantidad de productos en el pedido.<BR>
•	IdVendedor: corresponde a la identificación del vendedor que realiza la venta.<BR>

![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/1c566a49-7d07-4df5-83b0-f9c6a8abd8be)

### Vendedor

La tabla vendedor almacena toda la información del vendedor al momento de hacer una venta donde:<BR>


•	IdVendedor: corresponde a la identificación del vendedor que realiza la venta.<BR>
•	IdVendedor: corresponde al nombre del vendedor que realiza la venta.<BR>
•	Teléfono: corresponde al teléfono del vendedor que realiza la venta.<BR>
 
![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/e3132d2e-f0de-4428-b290-7d1330feb287)

### Producto

La tabla producto almacena toda la información del producto solicitado en un pedido de venta donde:<BR>
•	IdProducto: corresponde a un código asignado a cada producto de la tienda.<BR>
•	Nombre: corresponde al nombre del producto solicitado en el pedido de venta<BR>
•	Precio: corresponde al precio del producto solicitado en el pedido de venta.<BR>
•	IdProducto: corresponde a un código asignado a cada producto de la tienda.<BR>

![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/21a45f7a-71fe-49ce-bc13-4b6ce0bb45d2)

### Inventario

La tabla inventario almacena toda la información de productos en stock de la tienda.<BR>

•	IdInventario: corresponde a la identificación del inventario.<BR>
•	OrdenPedido: corresponde al código generado a cada pedido de venta cuando se hace una venta.<BR>
•	Cantidad: corresponde ala cantidad que hay por cada producto en existencia de la tienda.<BR>
•	IdProducto: corresponde a un código asignado a cada producto de la tienda.<BR>
•	IdBodega: Identificación de la bodega donde se encuentra alojado el inventario<BR>

![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/e8fc702b-babe-4335-8962-3b68493e6eb3)


### Tipoproducto

La tabla Tipoproducto almacena toda la información de los tipos productos de la tienda.<BR>

•	IdInventario: corresponde a la identificación del inventario.<BR>
•	Nombre: corresponde al nombre del producto.<BR>
•	Nombre: corresponde a la marca del producto.<BR>

![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/02bfdc8c-9f77-445c-aede-7606a1f4ea19)


### Bodega
 
La tabla bodega almacena toda la información de las bodegas con las que cuenta la tienda donde:<BR>

•	Existencia: muestra la cantidad de productos almacenados.<BR>
•	IdDireccion: está asociada a la ubicación de las bodegas de la tienda.<BR>
•	Nombre: corresponde al nombre de las bodegas que tiene la tienda.<BR>

![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/4ac6912b-8056-4f25-90ba-93e56ebc0d72)

### Dirección

La tabla Dirección almacena toda la información de la ubicación de las bodegas de la tienda donde:<BR>
Loa atributos localidad, ciudad y nomenclatura es la ubicación exacta de la bodega.<BR>


![image](https://github.com/fmoreno92/FATLITY-STORE/assets/125757945/61740abd-d674-40ed-abd0-fe052f5506db)







[descricion tablas y atributos.docx](https://github.com/fmoreno92/FATLITY-STORE/files/11130407/descricion.tablas.y.atributos.docx)
