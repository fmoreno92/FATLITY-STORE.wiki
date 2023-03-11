CREATE DATABASE FATALITY_STORE;

USE FATALITY_STORE;

CREATE TABLE Cliente
(
	IdCliente INT PRIMARY KEY,
    Nombre VARCHAR(150),
	Direccion VARCHAR(100),
    Telefono INT,
    Correo VARCHAR(100)
);

CREATE TABLE Pedido
(
	IdPedido INT PRIMARY KEY,
    Fecha DATETIME,
    IdProducto INT,
    IdCliente INT,
    Cantidad INT
);

CREATE TABLE Vendedor
(
	IdVendedor INT PRIMARY KEY,
    Nombre VARCHAR(150),
    Telefono INT
);
    
CREATE TABLE Producto
(
	IdProducto INT PRIMARY KEY,
    Nombre VARCHAR(150),
    Precio DOUBLE
);

CREATE TABLE TipoProducto
(
	IdTipoProducto INT PRIMARY KEY,
    Nombre VARCHAR(150),
    Marca VARCHAR(150)
);

CREATE TABLE Inventario
(
	IdLote INT PRIMARY KEY,
    OrdenPedido INT,
    Cantidad INT
);

CREATE TABLE Bodega
(
	IdBodega INT PRIMARY KEY,
    IdProducto INT,
    Direccion VARCHAR(100),
    Existencias INT,
    Precio DOUBLE
);