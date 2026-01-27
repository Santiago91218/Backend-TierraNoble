#  Bodega Tierra Noble – Backend

**Fecha de desarrollo:** Agosto 2025 - Octubre 2025

Este es el backend del proyecto **Bodega Tierra Noble**, una aplicación eCommerce para una bodega donde los usuarios pueden consultar información sobre productos, pueden registrarse, comprar, gestionar favoritos, entre otras.  
Incluye un panel de administración completo y control de roles (admin y cliente) con Spring Security.

---

## ⚙️ Funcionalidades

- CRUD de:
    - Productos
    - Categorías
    - Artículos
    - Usuarios
    - Pedidos
    - Descuentos y códigos de descuento
- Registro y login de usuarios
- Seguridad con roles (admin / cliente)
- Panel de administración para gestionar todos los elementos del sistema
- Usuarios pueden:
    - Marcar productos como favoritos
    - Agregar productos al carrito
    - Comparar productos
    - Navegar por toda la página
    - Entre otras acciones
- Integraciones externas:
    - Mercado Pago → pagos seguros
    - Cloudinary → subir y almacenar imágenes de productos/artículos
    - SendGrid → envío de correos para:
        - Registro y códigos de verificación
        - Cambios en pedidos
        - Formularios de contacto y reportes de incidencias
- Exposición de API RESTful protegida por roles

---

## 🛠️ Tecnologías utilizadas

- Java
- Spring Boot
- Spring Security
- Spring Data JPA / Hibernate
- MySQL
- Gradle
- Lombok

---

## 🛢️ Base de datos

- Se utiliza MySQL como base de datos relacional.

---

## 🔐 Roles y permisos

- **Administrador**
    - Gestiona productos, categorías, artículos, usuarios, pedidos, descuentos y códigos de descuento
    - Sube imágenes a Cloudinary
    - Controla estados de pedidos y notificaciones

- **Cliente**
    - Se registra, inicia sesión y navega por la página
    - Marca productos como favoritos y agrega al carrito, compara productos, etc
    - Realiza pagos mediante Mercado Pago
    - Consulta historial de pedidos y recibe notificaciones por correo
