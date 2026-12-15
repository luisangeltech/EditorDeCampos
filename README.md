# Editor de campos Intelisis

Aplica cambios configurados a campos de formularios Intelisis y guarda copias.

## Tecnologías relevantes

- **Node.js `>=18`** (CommonJS, `node:fs`, `node:path`) y runner nativo **`node --test`**
- **JavaScript**
- **Ramda `^0.26.1`**
- **iconv-lite `^0.5.2`** y **chardet `^0.8.0`** (manejo de codificación de formularios `.frm`)
- **Expresiones regulares** para localización y reemplazo de propiedades de campos Intelisis

## Requisitos

- Node.js 18 o posterior.
- npm.

## Instalación y uso

```bash
git clone https://github.com/luisangeltech/EditorDeCampos.git
cd EditorDeCampos
npm install
npm start
```

También puedes ejecutar el comando con su nombre descriptivo:

`npm run editar:campos`

Los archivos de entrada se encuentran en `src/EditorCamposIntelisis/Testing/`. Los resultados se escriben en `src/EditorCamposIntelisis/output/`; las entradas no se sobrescriben.

## Pruebas

```bash
npm test
```

Las pruebas usan archivos temporales y verifican que los ejemplos de entrada permanezcan intactos.

## Historia

Este repositorio conserva la historia original de **EditorDeCampos** y ahora incluye una versión ejecutable autónoma. Esta herramienta también forma parte de la [colección HerramientasIntelisis](https://github.com/luisangeltech/HerramientasIntelisis/tree/master/EditorCamposIntelisis).
