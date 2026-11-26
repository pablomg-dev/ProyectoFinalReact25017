# 🛒 Tienda Online — Proyecto Final React | Talento Tech BA

Proyecto de tienda online desarrollado como trabajo final para el curso de React de Talento Tech BA. Permite a los usuarios explorar productos, agregarlos al carrito y gestionarlos, mientras que los administradores pueden administrar el inventario.

## 🛠️ Tecnologías utilizadas

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=for-the-badge&logo=styledcomponents&logoColor=white)](https://styled-components.com)
[![React Toastify](https://img.shields.io/badge/React_Toastify-FF6B6B?style=for-the-badge)](https://fkhadra.github.io/react-toastify/)
[![FakeStoreAPI](https://img.shields.io/badge/FakeStoreAPI-4B5563?style=for-the-badge)](https://fakestoreapi.com/)
[![MockAPI](https://img.shields.io/badge/MockAPI-6366F1?style=for-the-badge)](https://mockapi.io/)

## ✨ Características principales

- Catálogo de productos interactivo mediante FakeStoreAPI y MockAPI.
- Carrito de compras con posibilidad de agregar y eliminar productos.
- Panel de administración para agregar, editar y eliminar productos mediante MockAPI.
- Autenticación simple para acceder a las funciones de administración.
- Diseño responsivo con **React-Bootstrap**.
- Iconos modernos con **React-Bootstrap Icons**.
- Modales de confirmación para acciones importantes.
- Notificaciones y feedback visual con **react-toastify**.
- SEO y gestión de metadatos con **react-helmet-async**.
- Estilos personalizados con **styled-components**.

## 🚀 Cómo ejecutar el proyecto

### Requisitos previos

- Node.js
- npm

### Instalación

1. Clona el repositorio:

   ```bash
   git clone https://github.com/pablomg-dev/ProyectoFinalReact25017.git
   ```

2. Ingresa al directorio del proyecto:

   ```bash
   cd ProyectoFinalReact25017
   ```

3. Instala las dependencias:

   ```bash
   npm install
   ```

4. Inicia la aplicación en modo desarrollo:

   ```bash
   npm run dev
   ```

5. Abre la aplicación en tu navegador:

   ```text
   http://localhost:5173
   ```

## 🔌 Uso de MockAPI

El backend ficticio para la gestión de productos del panel de administración utiliza [MockAPI](https://mockapi.io/).

Desde la sección **Admin** puedes:

- Consultar productos.
- Agregar nuevos productos.
- Editar productos existentes.
- Eliminar productos.

Todas las operaciones CRUD se realizan contra la URL de MockAPI configurada en el código fuente.

## 🔐 Credenciales de acceso

Para iniciar sesión como administrador:

| Campo | Credencial |
|---|---|
| Usuario | `admin` |
| Contraseña | `admin123` |

## 📝 Notas adicionales

- Si intentas agregar productos al carrito sin haber iniciado sesión, la aplicación te solicitará que ingreses.
- El proyecto tiene fines educativos y no utiliza un backend real ni almacenamiento persistente propio.
- Puedes personalizar la URL de MockAPI en el código fuente para utilizar tu propia instancia.

---

Desarrollado como proyecto final para el curso de **React — Talento Tech BA**.
