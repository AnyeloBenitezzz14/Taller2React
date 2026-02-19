# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.




# MusicStore - Aplicación Web de Tienda Musical

## Descripción

MusicStore es una aplicación web desarrollada con React que permite visualizar y gestionar productos musicales dentro de una tienda virtual. El proyecto simula un entorno de compra online aplicando componentes reutilizables y navegación entre vistas.

---

## Características principales

* Visualización de productos en tarjetas.
* Edición y eliminación de productos.
* Barra de búsqueda y carrito de compras.
* Formulario de datos del cliente y pago digital.
* Diseño responsive y modular.

---

## Interfaz gráfica

La aplicación cuenta con:

* Header: logo, buscador y carrito.
* Sección principal: productos destacados con imagen, precio y acciones (editar/eliminar).
* Panel lateral: formulario de compra y botones de carrito.
* Footer: información del proyecto y autor.

---

## Arquitectura del proyecto

Estructura basada en componentes React:

```
src/
 ├── features/layout/components/
 │   ├── Header.jsx
 │   ├── Content.jsx
 │   ├── Footer.jsx
 │   └── Props.jsx
 ├── shared/styles/
 ├── App.jsx
 └── main.jsx
```

Se aplican conceptos como componentización, uso de props y navegación con React Router DOM.

---

## Datos del autor

**Autor:** Angelo Martinez Benitez, orientado a front end 
**Propósito:** Proyecto académico para practicar desarrollo frontend con React.

---

Proyecto educativo enfocado en buenas prácticas de organización y diseño de interfaces web.
