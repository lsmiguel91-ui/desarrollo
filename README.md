# Diario · Desarrollo personal

App personal de desarrollo personal: registro del ánimo en 10 segundos, diario mental,
hábitos, detector de patrones, metas y biblioteca. Publicada como PWA instalable en GitHub Pages.

**App:** https://lsmiguel91-ui.github.io/desarrollo/

## Instalar en Android

Abre la dirección en el navegador → menú → **Agregar a pantalla de inicio** (Samsung Internet)
o **Instalar aplicación** (Chrome). Queda con ícono propio y abre a pantalla completa.

## Primer uso

La app necesita una vez por dispositivo la dirección de tu Apps Script publicado. Se configura
abriendo el enlace de configuración (la dirección va en el fragmento `#gas=…`, que no viaja al
servidor) o pegándola en ⚙ «Conectar con Drive». Se guarda solo en ese dispositivo y no viaja
con el código, porque este repositorio es público. Tus datos viven en Drive, no aquí.

Accesos directos: `?registro` o `#hoy` abren directo el registro de 10 segundos.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La app completa, en un solo archivo |
| `sw.js` | Service worker. El caché lleva la versión, así no se queda pegada en una anterior |
| `manifest.webmanifest` | Nombre, íconos y modo pantalla completa |

Al publicar una versión nueva hay que subir `index.html` y la constante `VERSION`
de `sw.js` en el mismo commit, para que el caché viejo se descarte.
