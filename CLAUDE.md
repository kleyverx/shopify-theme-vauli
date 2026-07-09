# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Las respuestas a este proyecto se dan en **español**.

## Qué es este repositorio

Tema de Shopify para la marca **VAULI** (productos de cocina, p. ej. la "Plancha para Arepas" / `budare`). Está basado en el tema comercial **Kalles v4.3.7** de The4 (`config/settings_schema.json`). No es un tema desde cero: la mayor parte del código es de The4 y nuestro trabajo consiste en **personalizaciones puntuales** encima de él.

Vende en dos mercados con flujos distintos:
- **Venezuela (ISO `VE`)** — tienda con carrito/checkout estándar de Shopify.
- **Colombia (`market: colombia`)** — flujo de **pago contra entrega (COD)** mediante la app **Releasit COD Form**; el carrito de Shopify se oculta y el pedido se toma con un formulario en la página de producto.

## Comandos

No hay build, lint ni tests — es un tema Liquid puro (sin `package.json`, sin paso de compilación). El desarrollo se hace con **Shopify CLI**:

```bash
shopify theme dev      # servidor local con hot-reload contra la tienda de desarrollo
shopify theme pull     # traer cambios hechos en el editor de temas de Shopify
shopify theme push     # subir el tema a la tienda
shopify theme push --unpublished   # subir como tema borrador (recomendado para probar)
```

`config.yml` y `.shopify/` están en `.gitignore`: las credenciales/autenticación de la tienda son locales y nunca se versionan.

## Convenciones del tema (Kalles / The4)

- **Prefijo `t4s_` / `t4s-`**: todo lo de The4 lleva ese prefijo — snippets (`t4s_group_btns.liquid`), clases CSS (`t4s-site-nav__cart`), IDs de drawer (`#t4s-mini_cart`), atributos `data-*`. No reinventes utilidades; reutiliza las clases `t4s-` existentes (sistema tipo Bootstrap propio: `t4s-d-none`, `t4s-d-lg-block`, etc.).
- **Un archivo CSS/JS por componente** en `assets/` (≈177 assets, ≈160 secciones, ≈107 snippets). Al tocar una sección, busca su `.css`/`.js` homónimo en `assets/` antes de añadir estilos nuevos.
- **CSS personalizable por el merchant** vive en `assets/custom.css.liquid`, que interpola `settings.global_css`, `settings.desktop_css` y `settings.tablet_mobile_css` desde el editor de temas. Liquid **sí** se renderiza ahí (extensión `.css.liquid`), pero **no** dentro de bloques `{% stylesheet %}`/`{% javascript %}`.
- `layout/theme.liquid` es el wrapper principal; `layout/password.liquid` la página de contraseña.

## Arquitectura de mercados (lo más importante para editar)

Hay **dos mecanismos** que conviven, no los confundas:

### 1. Localización por país en Liquid (Venezuela)
Las personalizaciones por país se hacen condicionando sobre `localization.country.iso_code`. Ejemplo real (oculta el carrito en Venezuela) en `snippets/t4s_group_btns.liquid` y `snippets/t4s_group_btns_split.liquid`:

```liquid
{%- unless localization.country.iso_code == 'VE' -%}
  {%- if se_stts.cart_des != '0' -%}
    ... icono del carrito ...
  {%- endif -%}
{%- endunless -%}
```

> Existen **dos** snippets de botones de cabecera (`t4s_group_btns.liquid` y `t4s_group_btns_split.liquid`, layout "split"). Si cambias el comportamiento de un icono de cabecera por país, casi siempre hay que tocar **ambos**.

### 2. Plantillas contextuales de Shopify (Colombia)
Colombia usa **contextual templates** nativas de Shopify: archivos `*.context.colombia.json` que heredan de su plantilla base vía `"parent"` y solo sobreescriben settings/bloques:

- `templates/index.context.colombia.json` → `parent: index.json`
- `templates/product.budare.context.colombia.json` → `parent: product.budare.json`

Estas plantillas:
- Reemplazan textos por copy colombiano (arepas, envío contra entrega, etc.).
- **Desactivan** bloques con `"disabled": true` y reordenan con `block_order` en vez de borrarlos.
- Insertan el bloque de la app `releasit-cod-form` (botón COD) en el producto y desactivan el formulario/checkout estándar.

Regla práctica: para cambiar Colombia, edita la plantilla `.context.colombia.json`; para cambiar la base (resto de mercados), edita la plantilla sin sufijo. El mercado se asigna en el editor de temas de Shopify (Markets), no en código.

## Internacionalización

- Hay 17 archivos en `locales/`, pero **`es.json` está vacío**. El storefront en español **no** usa el sistema `{{ 'key' | t }}` para el contenido de la tienda — los textos en español están escritos directamente en las plantillas JSON (settings de secciones/bloques) y en algunos snippets. Al traducir/cambiar copy, edita la plantilla correspondiente, no `locales/`.
- `config/markets.json` está vacío (`{"markets":{}}`): la configuración de mercados se gestiona en el admin de Shopify, no en este archivo.

## Al modificar código

- Es un tema comercial con licencia: cambia lo mínimo necesario y mantén el estilo `t4s-`/The4 del archivo que editas. Evita reescrituras grandes que dificulten futuras actualizaciones del tema.
- Liquid clásico de Shopify (sin paréntesis en condiciones, sin operador ternario, `for` máx. 50 iteraciones → usa `{% paginate %}`). El skill `shopify-plugin:shopify-liquid` está disponible para generar/validar Liquid nuevo.
- El precio según moneda se controla con `cur_code_enabled` (ver `snippets/cart-item.liquid`, `snippets/currencies.liquid`): usa `money_with_currency` cuando está activo, `money` si no.

## Puntero al Cerebro (bóveda Obsidian)

Este proyecto también está documentado en el **Cerebro**, un wiki de todos los proyectos del
escritorio (bóveda de Obsidian). Para contexto de negocio, arquitectura resumida, conexiones y
mejoras sugeridas, lee su página:

- `C:/Users/Kley Marg/Documents/Obsidian Vault/Cerebro/proyectos/vauli-tema.md`
- Panorama general: `C:/Users/Kley Marg/Documents/Obsidian Vault/Cerebro/index.md` y
  `C:/Users/Kley Marg/Documents/Obsidian Vault/Cerebro/conexiones/mapa-general.md`

El Cerebro se mantiene desde su propia bóveda, no desde este repo. Tras cambios relevantes aquí,
abre Claude Code en la bóveda y pide: "re-analiza vauli-tema".

> Nota de negocio: vendor bajo NQLN, con checkout de varios productos redirigido a nqlnstore.com.
