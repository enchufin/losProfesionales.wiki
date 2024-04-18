# Roles
1. **Usuario** - Navega sin necesidad de estar logueado
2. **Empleador** - Necesita estar logueado para solicitar un servicio 
* Nombre
*  Apellidos
*  Email
*  Telefono
*  DNI
*  Avatar
*  NickName
* || CIF, Nombre empresa 
3. **Profesional** - Necesita estar loguedao para ofrecer servicios y recibir solicitudes de Empleadores
* Nombre
*  Apellidos
*  Email
*  Telefono
*  DNI
*  Avatar
*  NickName
* || CIF, Nombre empresa 
* Servicios [ ]

# UserHistories

## como Usuario:

**Buscar servicios**. Mediante los botones que agrupan las 3 categorías iniciales (_FrontEnd_, _BackEnd_ y _DevOps_) mostrará todos los servicios listados de cada categoría para ser seleccionados individualmente y acceder a los detalles del servicio. 

**Registrarse como**. El usuario al registrarse ha de seleccionar el rol de Empleador o Profesional y este determinará el tipo de alta. Como Profesional el botón de registro le llevará a dar de alta su primer servicio.

**Buscar Profesionales**. Mediante un botón aparecerá el listado de todos los profesionales con sus categorías de servicios. Al seleccionar un profesional se accederá a la ficha de ese profesional con el listado de todos sus servicios. 


## como Profesional:

### **Registrar Servicio**. Durante el registro como profesional el usuario debe de dar de alta un servicio con: un título, una descripción y seleccionar una tipología

**Editar Servicio** (activo / suspendido). El profesional podrá desactivar y reactivar voluntariamente el servicio sin eliminarlo del listado general para adecuarse a su disponibilidad laboral. 

**Eliminar Servicio**
