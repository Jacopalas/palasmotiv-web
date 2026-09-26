# Continuidad

## Ubicación local actualizada · 26/09/2026

Traslado autorizado completado a `productos/palasmotiv-web` dentro de la carpeta
Jacopalas. El enlace de la ruta anterior `palasmotiv-web` ya se retiró; usar la ubicación canónica.
Se conservaron los archivos, la rama, los commits y los cambios locales existentes.
No se desplegó ni modificó comportamiento del producto durante el traslado.

Abrir este proyecto desde su ubicación canónica. Las referencias operativas se
actualizaron y verificaron antes de retirar los enlaces temporales. El índice general está
en `INDICE.md` de Jacopalas y el registro en `~/Backups/reorganizacion-2026-09-26/`.
Las menciones anteriores a un traslado pendiente son antecedentes; los pendientes
de producto y las verificaciones históricas de abajo conservan sus propios límites.


## Preflight de reorganización · 2026-09-25

Sitio público estático de Palasmotiv con landing, textos legales y página de retorno de autenticación.

Rama `main`; commit `2cc0f8b`. El árbol estaba limpio al comenzar esta preparación; el tracking local indicaba `origin/main`, sin consultar aquí cambios remotos.

[README.md](README.md) identifica este repositorio como la web pública del proyecto Palasmotiv y enlaza su dirección GitHub Pages. Los archivos principales son [index.html](index.html), [terms.html](terms.html), [privacy.html](privacy.html) y [callback.html](callback.html). Existe además un archivo de verificación TikTok que se conserva sin cambios.

El último commit, `2cc0f8b`, añadió ese archivo de verificación el 12 de marzo. El anterior cambió los colores a negro, blanco y rojo. No se encontraron instrucciones propias de agente, continuidad previa o un backlog con tareas abiertas. El historial permite describir qué se preparó para la presencia pública; no confirma el resultado de la revisión de TikTok ni que todas las páginas estén sirviéndose ahora.

La lectura de `callback.html` muestra una página estática con el mensaje de autenticación completada y una invitación a regresar a Palasmotiv. No contiene un intercambio de tokens ni prueba que un flujo OAuth completo haya concluido. Para retomar una integración de autenticación habría que identificar qué componente procesa realmente la respuesta y verificar el comportamiento con la plataforma en una tarea separada.

El siguiente paso de preparación es conservar las rutas de las páginas y registrar cualquier dependencia externa antes de cambiar nombre, ubicación publicada o callback. Una reorganización local no debe alterar por accidente las URLs que estén registradas en cuentas externas. La disponibilidad de Pages y la configuración de TikTok no se han consultado; el README es evidencia documental de la dirección prevista.

El alcance de este repositorio sigue siendo la web pública. No se ha traído aquí el pipeline privado de generación de vídeos ni se han fusionado copias de páginas existentes en otros checkouts. No hay un pendiente de desarrollo confirmado más preciso que comprobar la publicación y las dependencias cuando se autorice retomarlo. Se conserva también la necesidad de revisar los textos legales en su contexto real antes de nuevas entregas; esta entrada no evalúa su adecuación jurídica.

### Verificación de esta preparación

Se revisaron archivos locales y metadatos disponibles. Solo se escribe continuidad; no se han movido carpetas, reparado Git, modificado producto, ejecutado builds o tests, ni hecho commit o push. La sincronización documental se coordina por separado en una rama remota de preparación, manteniendo main sin integrar estos cambios.
