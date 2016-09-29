Problema y alcance (Mapa conceptual o infografía)



Objetivo general

Construir una sitio web publicitaria e informativa, adaptable a múltiples dispositivos para su visualización, que permita a centros comerciales y sus locales exhibir sus productos y servicios y en la cual los clientes puedan hacer búsquedas intuitivas y eficientes, con el fin de obtener información que facilite su decisión entre centros comerciales, locales, productos y/o servicios.

Objetivos específicos

Analizar las necesidades del los usuario de marketplaces!
Definir la información relevante sobre centros comerciales, locales, productos, servicios y eventos para informar al cliente.
Construir Base de Datos para el almacenamiento y gestión de la información.
Diseñar la estructura de la Sitio web, para que sea intuitiva.
Construir sitio web.
Probar la funcionalidad del sitio web.

Roles

Id Rol
Nombre de rol
Descripción del rol
R-01
SYSADMIN
Administración del sistema
R-02
CCADMIN
Administrador de centro comercial
R-03
LOCALADMIN
Administrador de local
R-04
Cliente
Cliente registrado en el sistema
R-05
Visitante
Visitante del sitio web sin usuario registrado

Requisitos funcionales

Id Requisito
Nombre requisito
Descripción del requisito
Rol
RF-001
Acceso
El sitio web podrá ser accedido tanto por usuarios registrados como por aquellos que no lo están (estos accederán bajo el rol de visitante).
Todos
RF-002
Gestión Usuarios
El sistema debe permitir gestionar usuarios y asignarle un rol dentro del sistema. Debe tener la siguiente información:
Usuario
Contraseña
Nombres
Apellidos
Correo electrónico
*Teléfono celular
*Teléfono fijo
** Preferencias (de búsqueda)
Tipo de productos
Precios
Promociones
Descuentos
Forma de pago
Marcas
Servicios
***Información del centro comercial
Nombre
****Información del local
Nombre
Tipo de local
Número de local

*      Opcional
**    Campos exclusivos para clientes
***  Campos exclusivos para administradores de centro comercial
***  Campos exclusivos para administradores de locales
Usuarios
/Administrador
RF-003
Inicio de sesión.
El sistema debe permitir inicio y cierre de sesión a usuarios registrados.
Todos
RF-004
Gestionar Centros Comerciales
El sistema debe permitir gestionar la información de centros comerciales, con la siguiente información:
Nombre
Dirección

Todos los campos son obligatorios


RF-005
Gestionar Locales
El sistema debe permitir gestionar los locales de cada uno de los centros comerciales, con la siguiente información:
Nombre
Tipo de local
Número del local
Descripción

Todos los campos son obligatorios


RF-006
Gestionar Productos
El sistema debe permitir gestionar los productos de cada uno de los locales, con la siguiente información:
Nombre
Tipo de producto
Marca
Color
Forma de pago
Precio
Estado
Imagen
Descripción
Porcentaje de Descuento

Todos los campos son obligatorios, a excepción de la descripción.


RF-007
Gestionar Servicios
El sistema debe permitir gestionar los servicios de cada uno de los centros comerciales o locales, con la siguiente información:
Nombre
Tipo de servicio
Precio
Descripción

Todos los campos son obligatorios, a excepción de la descripción.


RF-008
Gestionar eventos
El sistema debe permitir gestionar los eventos que promociona cada de los centros comerciales, con la siguiente información:
Nombre 
Descripción
Fecha
Hora
Duración

 Todos los campos son obligatorios


RF-009
Gestionar promociones
El sistema debe permitir gestionar las promociones que dispone cada uno de los locales sobre los productos o servicios ofrecidos, con la siguiente información:
Nombre
Descripción
Porcentaje de descuento
Fecha de inicio
Fecha de finalización

Todos los campos son obligatorios


RF-010
Consultar centros comerciales
El sistema debe permitir consultar la información acerca de los centros comerciales por medio de:
Nombre
Ubicación
Servicios
Eventos



RF-011
Consultar locales
El sistema debe permitir consultar la información acerca de los locales registrados en los diferentes centros comerciales, por medio de:
Nombre
Tipo de local
Tipo de productos ofrecidos
Promociones activas



RF-012
Consultar productos
El sistema debe permitir consultas personalizadas  de productos  de acuerdo a las preferencias del cliente, por medio de:
Tipo de producto
Marca
Color
Precio
Forma de pago
Estado



RF-013
Consultar promociones
El sistema debe permitir consultas personalizadas de  promociones de acuerdo a las preferencias del cliente, por medio de:
Tipo de producto
Precios
Promociones
Descuentos
Forma de pago
Marcas
Servicios



RF-014
Consultar servicios
El sistema debe permitir consultas personalizadas de  servicios de acuerdo a las preferencias del cliente, por medio de:
Tipo de servicio
Precio



RF-015
Consultar eventos
El sistema debe permitir consultas personalizadas de eventos de acuerdo a las preferencias del cliente, por medio de:
Porcentaje de descuento
Fecha de inicio
Fecha de finalización



RF-016
Calificación
El sistema debe permitir la calificación de los productos, servicios, eventos y promociones por parte de los usuarios registrados, de acuerdo a su experiencia.




Requisitos no funcionales


Id Requisito
Nombre requisito
Descripción del requisito
RNF-001
Usabilidad
El diseño y el funcionamiento del sitio web de ser intuitivo, eficiente y adaptable a dispositivos móviles.
RNF-002
Requerimientos mínimos de hardware y software
El sistema debe ejecutarse con facilidad en un computador que tenga como minimo 1 giga de memoria RAM, un navegador compatible y acceso a internet igual o superior a 3 MB de descarga. Asimismo dispositivos móviles con navegadores compatible y acceso a Internet.
RNF-003
Consultas
Los procesos de las consultas al sistema no deben durar más de 1 minuto.
RNF-004
Disponibilidad.
El sistema debe estar disponible las 24 horas del día, excepto cuando se estén realizando labores de mantenimiento o actualización.
RNF-005
Protección de la información
La información debe estar protegida de tal manera que no sea alterada en caso de presentarse un error en el aplicativo o en la red.
RNF-006
Visualización por roles
El sistema no debe permitir visualizar ni realizar acciones que no le corresponden a determinado rol.

Cronograma 

Recolección de la información (Proyectos Similares)

Prototipo Sucio

Validación con usuarios


