# Sistema de Inventario — Ferretería

## 1. Contexto y alcance
Este sistema de inventario simula la gestión de productos de una ferretería.  
**Usuarios principales:**
- **Administrador**: accede a todas las funciones.  
- **Vendedor**: alta de productos, edición limitada.  
- **Invitado**: solo listado.  

## 2. Objetivos
- Gestionar stock y precios de artículos de ferretería.  
- Facilitar el alta, edición y consulta de productos.  
- Mejorar la usabilidad con formularios accesibles y validados.  

## 3. Secciones y funcionalidades
- **Login**: email + contraseña.  
- **Alta de producto**: registrar nuevo artículo con validaciones.  
- **Edición de producto**: modificar datos existentes. ID interno en `readonly`.  
- **Listado de productos**: tabla con filtros (SKU/nombre, categoría, estado).  
- **Contacto**: formulario de soporte o sugerencias.  

## 4. Campos y validaciones
### Producto
- **SKU**: pattern alfanumérico (`^[A-Za-z0-9-_]{3,20}$`).  
- **Nombre**: requerido, min 2, max 100.  
- **Categoría**: select requerido.  
- **Proveedor**: select requerido.  
- **Precio**: number, step="0.01", min=0.  
- **Stock actual**: number, min=0.  
- **Stock mínimo**: number, min=0.  
- **Estado**: radio/select (Activo/Inactivo).  
- **ID interno**: `readonly` (se envía).  
- **Campo bloqueado**: `disabled` (no se envía).  

### Login
- Email requerido, type=email.  
- Password requerido.  
- “Recordarme” opcional.  

### Contacto
- Nombre: requerido.  
- Email: type=email requerido.  
- Asunto: select requerido.  
- Mensaje: textarea requerido, minlength=10.  

## 5. Flujos de usuario
1. **Login**: validación nativa, acceso simulado.  
2. **Alta**: validar datos, enviar (action dummy).  
3. **Edición**: ID en readonly, otros campos editables. Campos `disabled` no se envían.  
4. **Listado**: filtros simulan búsqueda. Botón “Editar” lleva a edición.  
5. **Contacto**: validación nativa, envío simulado.  

## 6. Accesibilidad
- Uso de `<label for>` asociado a inputs.  
- `<fieldset>` y `<legend>` para agrupar campos.  
- Jerarquía de títulos H1–H3.  
- Mensajes nativos de validación HTML5.  

## 7. Prototipo
Wireframes de baja fidelidad:  
- Login centrado con caja.  
- Formularios con agrupación clara.  
- Listado con filtros arriba y tabla debajo.  
