# Pizza Galaxia

![Inicio](https://github.com/Brandzv/pizza-galaxia/blob/main/src/assets/inicio.png)

## Descripción

Este proyecto es una página web interactiva que simula la compra de productos en la página de una pizzería. Utiliza un API para localizar al usuario y usa el almacenamiento local para guardar los productos seleccionados, para ser mostrados posteriormente.

## ⚙️ Tecnologías Utilizadas

[![PNPM][pnpm-badge]][pnpm-url]
[![Astro][astro-badge]][astro-url]
[![TailwindCSS][tailwind-badge]][tailwind-url]

[pnpm-url]: https://pnpm.io/
[pnpm-badge]: https://img.shields.io/badge/PNPM-v10.33.0-orange?style=for-the-badge&logo=pnpm
[astro-url]: https://astro.build/
[astro-badge]: https://img.shields.io/badge/Astro-v4.15.5-blue?style=for-the-badge&logo=astro
[tailwind-url]: https://tailwindcss.com/
[tailwind-badge]: https://img.shields.io/badge/TailwindCSS-v3.4.11-06B6D4?style=for-the-badge&logo=tailwindcss

## 📋 Prerrequisitos

-   Node.js (versión 22.19.0)
-   Pnpm (versión 10.33.0)

## 🛠️ Instalación

1. Clona el repositorio

```
git clone https://github.com/Brandzv/pizza-galaxia.git
cd pizza-galaxia
```

2. Instala las dependencias

```
pnpm install
```

3. Despliega el servidor en local

```
pnpm run dev
```

El proyecto estará disponible en http://localhost:4321/

## 💻 Uso

```
src/pages/
├── index.astro          // Ruta: /
├── menu.astro       // Ruta: /menu
├── choose-combo.astro    // Ruta: /choose-combo
├── choose-menu.astro    // Ruta: /choose-menu
├── about.astro          // Ruta: /about
├── contact.astro        // Ruta: /contact
└── cart.astro           // Ruta: /cart
```

### Descripción de páginas

#### Página principal (`/`)

-   Interfaz principal con dos botones con redirección a las páginas `/choose-combo` y `/choose-menu`.
-   Menú ubicado al final de la página, mostrando las opciones disponibles con su precio.

#### Seleccionar productos (`/menu`, `/choose-combo`, `/choose-menu`)

-   Dirección obtenida medianre el API en la parte superior.
-   Catálogo de productos presentado en cards, cada una mostrando:
    -   Imagen del producto.
    -   Nombre del producto.
    -   Precio.
    -   Botón de "Añadir al carrito" para cada producto.
-   Botón flotante para acceder al carrito ubicado en la esquina inferior derecha.
-   Diseño responsive que se adapta a diferentes tamaños de pantalla.

#### Quienes somos (`/about`)

-   Información acerca de la empresa como:
    -   Misión de la empresa.
    -   Visión de la empresa.
    -   Valores de la empresa.

#### Contacto (`/contact`)

-   Información de contacto de la empresa:
    -   Número telefónico para atención al cliente.
    -   Dirección física del establecimiento.
    -   Enlace a la página oficial de Facebook.

#### Carrito (`/cart`)

-   Productos seleccionados en la página `/choose-menu`.
-   Botón para eliminar productos no deseados.
-   Botón para comprar los productos
