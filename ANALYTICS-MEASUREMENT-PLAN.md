# Plan de medición — Toto Caliente Internacional

Estado: propuesta en rama aislada; no publicada en producción.
Propiedad GA4: totocalienteinternacional (ID de medición configurado en el sitio).

## 1. Eventos específicos de salida

El sitio conserva el Google tag existente y añade medición delegada de clics a enlaces externos:

- `telegram_click`: clic en enlaces de `t.me` o `telegram.me`.
- `whatsapp_click`: clic en enlaces de `whatsapp.com`.

Parámetros enviados: `destination_url`, `destination_host`, `destination_label`, `destination_type` y `outbound`.

La medición no cambia los destinos, no agrega parámetros a los enlaces de invitación y no reemplaza la medición automática de clics de GA4. El evento genérico `click` puede seguir apareciendo por Enhanced Measurement; no se deben sumar ambos tipos como si fueran clics únicos.

## 2. Eventos clave en GA4

Después de validar los eventos en DebugView/Realtime, marcar como eventos clave:
- `telegram_click`
- `whatsapp_click`

La conexión de informes disponible permite lectura de GA4, pero no expone acciones administrativas para marcar eventos clave. Esa activación debe hacerse en GA4 Admin > Data display > Events, cuando los eventos hayan llegado.

No marcar `page_view`, `session_start` ni cada clic social como conversión de negocio.

## 3. Convención UTM para campañas entrantes

Aplicar UTMs a los enlaces que se publiquen en redes, mensajes o anuncios y que apunten al sitio web (no a los enlaces salientes de Telegram/WhatsApp).

Convención:
- `utm_source`: plataforma o comunidad (`telegram`, `instagram`, `facebook`, `whatsapp`).
- `utm_medium`: `social`, `messaging`, `referral` o `paid_social`.
- `utm_campaign`: nombre corto estable (`relanzamiento_canales`, por ejemplo).
- `utm_content`: pieza o ubicación (`bio`, `post_01`, `story`).

Ejemplo: `https://totocaliente-site.vercel.app/?utm_source=telegram&utm_medium=messaging&utm_campaign=relanzamiento_canales&utm_content=mensaje_fijado`

No incluir nombres, teléfonos, identificadores de usuario ni otros datos personales en UTMs.

## 4. Validación y discrepancias

Antes de publicar:
1. Abrir Preview con DebugView/Realtime y probar un enlace Telegram y uno WhatsApp.
2. Confirmar que llega un evento de cada tipo con host y etiqueta correctos.
3. Confirmar que un clic no genera dos eventos personalizados.
4. Comparar los totales sin mezclar métricas no aditivas ni sumar filas desglosadas.
5. Revisar filtros de tráfico interno, zona horaria, consentimiento y posibles bloqueadores.

La diferencia observada entre el total de sesiones y la suma de días puede deberse a límites de rango, actualización de datos, filtros o agregación. Debe repetirse la extracción con el mismo rango exacto y una sola dimensión de fecha antes de declararla un error.

## 5. Google Search Console

El repositorio contiene un archivo de verificación HTML y un sitemap. Esto no demuestra por sí solo que la propiedad esté verificada ni que Google esté indexando correctamente.

El conector Search Console no está conectado a esta sesión. Para revisar clics, impresiones, consultas, páginas e indexación se necesita autorizar la propiedad correcta de Search Console. No se modifica el archivo de verificación existente.

## 6. Informe semanal

Métricas mínimas:
- usuarios activos, sesiones y vistas;
- tasa de interacción y rebote;
- eventos `telegram_click` y `whatsapp_click`;
- destinos principales;
- canal de adquisición, país y dispositivo;
- clics, impresiones y consultas de Search Console cuando esté conectado.

Separar datos observados, hipótesis y recomendaciones. Comparar semana actual con la anterior usando el mismo criterio de fechas y zona horaria.

## 7. Límites de seguridad

- No se modifica producción desde esta rama.
- No se cambian variables de Vercel, MongoDB ni cuentas.
- No se alteran ni se reescriben enlaces oficiales.
- No se marca ningún evento como clave sin validación en GA4.
