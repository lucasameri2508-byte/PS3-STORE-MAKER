# PS3 STORE MAKER

Generador de menús tipo Store para el XMB de PlayStation 3, basado en archivos **XMBML/XML**.

## Abrir desde GitHub Pages

1. Abrí **Settings → Pages** en este repositorio.
2. En **Build and deployment**, seleccioná **Deploy from a branch**.
3. Elegí la rama **main** y la carpeta **/ (root)**.
4. Guardá. GitHub publicará el sitio en:

   https://lucasameri2508-byte.github.io/PS3-STORE-MAKER/

El editor está en `index.html` y funciona desde el navegador. No requiere instalar programas. El borrador se guarda localmente en el navegador para recuperar el XML importado, logo, categorías y paquetes en la misma computadora.

## Flujo de uso

1. Importá tu copia de `category_game.xml`.
2. El editor comprueba que exista `<XMBML>`, `<View id="root">` y `<Items>`.
3. Definí el nombre de la Store y, opcionalmente, subí un logo.
4. Creá categorías y agregá PKG indicando URL directa y Content ID.
5. Descargá el ZIP de salida.

## Qué genera

- `category_game.xml`: copia modificada con un Query que agrega la entrada de la Store.
- `backup/category_game.original.xml`: copia del archivo que importaste.
- `dev_hdd0/game/PS3SMKR01/USRDIR/store.xml` (la carpeta usa el identificador elegido): menú XMBML con categorías y paquetes.
- `logo.png`, `logo.jpg` o `logo.webp` cuando se carga un logo.
- `catalog.json`: catálogo editable.
- `INSTALL.txt`: rutas y notas de instalación.

La entrada del menú usa un Query XMBML que apunta al XML de la Store, en `/dev_hdd0/game/<ID_ELEGIDO>/USRDIR/store.xml`. La estructura usa vistas contenedoras para abrir las carpetas de categorías y sus elementos. Los paquetes se exportan con el mecanismo XMB `net_package_install`, los campos `pkg_src` y `pkg_src_qa`, el Content ID y, cuando está disponible, la ruta de imagen. El link informativo opcional se exporta como una acción de módulo separada.

## Cómo debe ser el enlace de descarga

La URL debe responder directamente al archivo `.pkg`. Un enlace a una página de descarga, una vista previa de Drive, una página con anuncios o un formulario no es una URL directa. El Content ID debe coincidir con el del paquete real; no lo inventes.

## Importante sobre el ZIP

El ZIP **no es un PKG instalable**. Contiene XML y recursos que deben revisarse y colocarse en las rutas indicadas. El generador no escribe en la memoria flash, no modifica la PS3 y no compila paquetes PKG.

`category_game.xml` forma parte de la configuración del XMB. Guardá una copia original y comprobá compatibilidad con firmware, HEN/CFW y tu configuración antes de reemplazarlo. No escribas directamente en `dev_flash` desde el generador.
