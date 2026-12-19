---
title: Política de privacidad — MoneyTracker
lang: es
---

# Política de privacidad — MoneyTracker

**Responsable:** Didier Cruz
**Aplicación:** MoneyTracker (`com.melo.moneytracker`)
**Última actualización:** 18 de diciembre de 2026 (versión 1.19 de la app)

---

## Resumen

**Tus datos financieros se guardan en tu teléfono.** Toda la información que
registras —cuentas, movimientos, categorías, metas, presupuestos, compras a
cuotas, préstamos y fotos de comprobantes— se guarda en el **almacenamiento
privado de tu dispositivo**. MoneyTracker no tiene servidor: la aplicación no
tiene cuentas de usuario y no requiere registro. Solo salen del teléfono si
**tú** decides hacer un respaldo: en un archivo que guardas donde quieras o,
de forma opcional, en tu propio Google Drive, cifrado con tu contraseña (ver
«Respaldo en Google Drive»).

**Desde la versión 1.7, la aplicación muestra anuncios** de Google AdMob al
pie de la pantalla Balance (en versiones anteriores, también en Análisis). Para eso usa internet, y el SDK de anuncios de
Google recopila algunos datos técnicos del dispositivo (no tus finanzas), como
se explica abajo. Quienes ya usaban la aplicación con movimientos registrados
antes de la versión 1.7 no ven anuncios, y en su caso la aplicación no se
comunica con Google.

**Desde la versión 1.9 puedes escanear un ticket o dictar un movimiento.** Las
dos funciones son opcionales y procesan la imagen y la voz **dentro de tu
teléfono**: la foto del ticket, el audio y el texto que se reconoce no se envían
a nadie. Para funcionar, el escaneo usa componentes de Google Play services que
envían a Google métricas técnicas de uso, y el dictado descarga una sola vez un
modelo de reconocimiento de voz desde Hugging Face. Los detalles están abajo.

**Desde la versión 1.11 puedes activar la captura automática.** Es opcional:
si le das a MoneyTracker acceso a las notificaciones, lee **solo** los avisos de
compra de Google Wallet y los avisos de tu banco por SMS o por Gmail, y los deja
en «Por confirmar» para que no tengas que escribirlos. Todo ocurre **dentro de tu
teléfono**; nada de lo que lee se envía a nadie. Los detalles están abajo.

## Qué datos se recopilan

**Datos financieros: ninguno.** Tus montos, cuentas, categorías, descripciones
y fotos no se envían a nadie, tampoco a la red de anuncios. La aplicación no le
pasa a Google palabras clave ni contenido de tus pantallas para elegir anuncios.

**Datos que recopila el SDK de anuncios de Google** (Google Mobile Ads),
automáticamente, para mostrar anuncios, medirlos (analítica) y prevenir el
fraude:

| Dato | Para qué |
|---|---|
| Dirección IP, de la que se puede deducir la **ubicación aproximada** del dispositivo (ciudad o región, nunca la ubicación exacta) | Elegir anuncios para tu zona y cumplir las leyes de cada país |
| **ID de publicidad** de Android e ID de conjunto de apps | Mostrar anuncios relevantes, limitar cuántas veces ves el mismo y detectar fraude |
| **Interacciones con los anuncios** (si se mostraron o se tocaron) y con la app (por ejemplo, que se abrió) | Medir los anuncios y pagar al desarrollador |
| **Diagnósticos** del rendimiento de la app y del SDK | Que los anuncios funcionen bien y no gasten batería de más |

Google los recibe cifrados en tránsito (TLS) y los trata según su propia
política: [Cómo usa Google la información de los sitios o aplicaciones que
utilizan sus servicios](https://policies.google.com/technologies/partner-sites).
El desarrollador de MoneyTracker **no recibe esos datos**: solo ve en AdMob
totales anónimos, como cuántos anuncios se mostraron y cuánto generaron.

**Datos técnicos del escaneo de tickets (Google ML Kit).** Cuando escaneas un
ticket, la cámara, el recorte del documento y la lectura del texto los hacen
componentes de Google Play services (ML Kit) **dentro de tu teléfono**. La foto
y el texto leído **no se envían a Google ni a nadie**. ML Kit sí envía a Google
métricas de rendimiento y uso de esas funciones: tiempos de respuesta, el
nombre y la versión de la app, códigos de error y la configuración usada. Viajan
cifradas, Google las usa para medir, depurar y mejorar ML Kit y no las comparte
con terceros
([divulgación de datos de ML Kit](https://developers.google.com/ml-kit/android-data-disclosure)).

**Descarga del modelo de dictado (Hugging Face).** La primera vez que usas
«Dictar», la aplicación te avisa del tamaño (unos 57 MB) y, si aceptas, descarga
el modelo de reconocimiento de voz Whisper desde **huggingface.co**. Como en
cualquier descarga, Hugging Face ve tu dirección IP y datos técnicos de la
petición, según su [política de privacidad](https://huggingface.co/privacy).
La descarga no lleva ningún dato tuyo, y después el dictado funciona sin
internet.

**Permisos que declara la aplicación:**

- **Internet y estado de la red:** solo para los anuncios. Sin conexión, la
  app funciona igual y no muestra ningún anuncio.
- **ID de publicidad** (y los permisos de anuncios de Privacy Sandbox de
  Android): para los anuncios, como se explica arriba.
- **Notificaciones:** para los recordatorios de pago que tú activas. Se pide
  solo cuando tiene sentido y puedes negarlo; la app funciona igual.
- **Recibir el aviso de arranque del teléfono:** para que esos recordatorios
  sigan programados tras reiniciarlo. Los recordatorios son **locales**: se
  crean y se muestran en tu teléfono, sin internet.
- **Micrófono:** solo para «Dictar». Se pide la primera vez que tocas «Dictar»,
  después de explicarte para qué, y puedes negarlo; la app funciona igual. El
  audio se guarda unos segundos en un archivo temporal privado, se convierte en
  texto en tu teléfono y **se borra** al terminar. No se graba de forma
  permanente ni se envía a ningún sitio.

La aplicación **no pide acceso a tu ubicación precisa, contactos, cámara ni
almacenamiento externo**. El escaneo de tickets no necesita el permiso de
cámara: la abre el escáner de documentos de Google Play services y la app solo
recibe la imagen escaneada. Puedes comprobar los permisos en la sección
«Permisos de la aplicación» dentro de Google Play.

## Tus opciones sobre los anuncios

- **Si vives en el Espacio Económico Europeo, el Reino Unido o Suiza**, la
  primera vez que abras la aplicación verás el formulario de consentimiento de
  Google. Puedes aceptar o rechazar los anuncios personalizados. Si los
  rechazas, seguirás viendo anuncios, pero sin personalizar. Puedes cambiar tu
  decisión cuando quieras desde el menú lateral, en **«Privacidad de
  anuncios»**.
- **En cualquier país** puedes restablecer o eliminar tu ID de publicidad en
  los ajustes de Android (*Ajustes → Privacidad → Anuncios* o *Google →
  Anuncios*, según el teléfono). Sin ID de publicidad, los anuncios no se
  personalizan.
- **Bloqueamos categorías sensibles** en AdMob: citas, «gane dinero rápido» y
  juegos de casino. Revisamos además los anuncios de apuestas y criptomonedas y
  los bloqueamos cuando aparecen.

Cuando adjuntas la foto de un comprobante, la aplicación no usa la cámara
directamente: le pide a Android que abra **tu aplicación de cámara** o **el
selector de fotos del sistema**, y solo recibe la foto que tú tomas o eliges.
Al escanear un ticket, la aplicación solo recibe la imagen ya escaneada; la
guarda como comprobante del movimiento si tú lo guardas. Lo mismo ocurre con el
respaldo: el archivo se guarda o se abre a través del
**selector de archivos de Android**, en la ubicación que tú escoges. En ningún
caso la aplicación puede ver tus demás fotos ni tus demás archivos.

## Qué datos guarda la aplicación, y dónde

Los datos que tú introduces se almacenan en estos lugares, **todos privados de la
aplicación y dentro de tu propio dispositivo**:

| Qué | Dónde | Contenido |
|---|---|---|
| Tus finanzas | Base de datos local `moneytracker.db` | Cuentas, saldos iniciales, movimientos, categorías, metas, presupuestos, compras a cuotas, préstamos (tasa, cuotas, seguros y cargos), la fecha de tu último respaldo, tus ajustes de recordatorios (hora y tipos de aviso, incluido el recordatorio de respaldo) y si ya completaste la bienvenida |
| Recordatorios programados | Almacenamiento privado de la app | La fecha y el texto de los próximos avisos, para volver a programarlos si reinicias el teléfono |
| Fotos de comprobantes | Carpeta privada de la app | Las fotos que adjuntas a tus movimientos (hasta 6 por movimiento), incluidas las de tickets escaneados |
| Modelo de dictado | Carpeta privada de la app | El modelo de reconocimiento de voz (unos 57 MB), solo si usaste «Dictar». No contiene datos tuyos; se borra al borrar los datos de la app o desinstalarla |
| Archivos temporales | Caché privada de la app | La grabación de un dictado (se borra al convertirla en texto) y la copia de trabajo de un escaneo (se borra al volver a escanear si tiene más de 24 horas, al borrar los datos de la app o cuando Android limpia la caché) |
| Captura automática | Base de datos local y almacenamiento privado de la app | Los avisos «Por confirmar» (monto, comercio, tarjeta, últimos 4 dígitos y hora), qué cuenta va con cada tarjeta y, por un momento, el texto del aviso hasta que la app lo interpreta. Solo si activaste la captura |
| Configuración de la captura | Almacenamiento local de la app | La última copia del archivo público de configuración |
| Tu preferencia de idioma | Almacenamiento local de la app | Únicamente si elegiste español o inglés |
| Tu decisión sobre anuncios personalizados | Almacenamiento local de la app (lo guarda el SDK de Google) | Solo si te tocó el formulario de consentimiento (Europa, Reino Unido, Suiza) |

Ese almacenamiento es privado: el sistema operativo Android impide que otras
aplicaciones accedan a él. Nadie más puede leerlo, y nosotros tampoco — no
tenemos forma técnica de hacerlo, porque no tenemos servidor y esa información
no se nos envía.

La aplicación tiene además desactivada la copia de seguridad automática de
Android (`allowBackup="false"`), de modo que tus datos financieros tampoco se
copian a los servidores de Google.

## Captura automática por notificaciones

Desde la versión 1.11, en *Ajustes → Captura automática* puedes activar que
MoneyTracker lea los avisos de tus compras. Es **opcional** y está apagada
hasta que tú la activas.

- **Solo en El Salvador.** La captura reconoce únicamente avisos de bancos
  salvadoreños, así que solo se ofrece en teléfonos de El Salvador. Para saberlo,
  la app mira en el propio teléfono el país de la SIM y el de la red móvil (sin
  pedir permisos), o la zona horaria si no hay SIM. Ese dato no se guarda ni se
  envía a nadie. Fuera de El Salvador la opción no aparece y, si estaba
  activada, se apaga.
- **Qué permiso usa.** El acceso a notificaciones de Android. Al activarlo,
  Android avisa que la app podrá leer «todas tus notificaciones»: es el permiso
  general del sistema, pero MoneyTracker **solo usa lo que dice esta sección**.
  Puedes quitarlo cuando quieras desde la misma pantalla o desde los ajustes de
  Android.
- **Qué lee.** Únicamente las notificaciones de compra de **Google Wallet**; de
  la app **Google Mensajes**, solo los SMS cuyo remitente es un banco de una
  lista cerrada (hoy, Banco Agrícola y Banco Cuscatlán); y de **Gmail**, solo la
  notificación de los correos cuyo remitente es un banco de esa lista (hoy,
  Banco Promerica). De un correo, la notificación trae el asunto y el inicio del
  mensaje; la app no abre tu buzón ni lee el correo completo.
- **Qué no lee.** Cualquier otra notificación se descarta **sin abrirla**: chats,
  redes sociales y demás apps. De Mensajes y de Gmail, la app primero mira quién
  envía; si no es uno de esos bancos, **no lee el mensaje ni el correo**. Tus SMS
  y correos personales nunca se leen, se guardan ni se cuentan.
- **Qué guarda.** De cada aviso reconocido: monto, comercio, nombre de la
  tarjeta, últimos 4 dígitos (si el aviso los trae) y hora. El texto original se guarda un momento en
  el almacenamiento privado de la app hasta que la app lo interpreta, y después
  se borra. Si guardas una compra, la app recuerda en qué cuenta va esa tarjeta
  (por sus últimos 4 dígitos); puedes olvidarlo desde la misma pantalla.
- **Nada se guarda como movimiento por su cuenta.** Lo leído queda en «Por
  confirmar»: tú revisas y decides qué guardar o descartar. Lo que no confirmas
  se borra solo a los 90 días.
- **Nada sale de tu teléfono.** La lectura y la interpretación se hacen en el
  dispositivo. Ningún aviso, monto ni comercio se envía al desarrollador, a
  Google ni a nadie más.

**Configuración remota de la captura.** Para poder pausar la captura si falla
con un banco o con un modelo de teléfono, la app descarga cada pocas horas un
archivo público de configuración desde `didier-cruz.github.io` (GitHub Pages).
Es una descarga sin datos tuyos: no envía identificadores, montos ni nada de tus
notificaciones. Como cualquier conexión a internet, GitHub recibe la dirección
IP del teléfono y la trata según su [declaración de
privacidad](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
Solo ocurre en versiones que incluyen la captura.

## Respaldo de tus datos

Desde la versión 1.2 puedes crear un **archivo de respaldo** con todos tus datos y
tus fotos de comprobantes. Funciona así:

- **Solo se crea cuando tú lo pides**, desde la pantalla Respaldo. La aplicación
  nunca hace respaldos automáticos ni los envía a ningún sitio por su cuenta.
- **Tú decides adónde va.** Puedes guardarlo en una carpeta de tu teléfono o
  compartirlo con la aplicación que elijas (por ejemplo, tu correo o tu servicio
  de almacenamiento en la nube). A partir de ese momento, el archivo queda sujeto
  a las condiciones y la política de privacidad de **esa** aplicación o servicio,
  no de MoneyTracker. Nosotros no recibimos ninguna copia.
- **Contraseña opcional.** Si activas «Proteger con contraseña», el archivo se
  cifra con AES-256 y no se puede abrir sin ella. La contraseña no se guarda en
  ningún lugar: si la olvidas, **nadie puede recuperar ese respaldo**, tampoco
  nosotros. Si no activas la contraseña, cualquiera que obtenga el archivo podrá
  leer su contenido, así que guárdalo en un lugar de confianza.
- **Restaurar** reemplaza los datos de la aplicación por los del archivo que
  elijas. El archivo se lee en tu teléfono; nada se envía a ningún servidor.

### Respaldo en Google Drive

En las versiones que lo incluyen, puedes guardar el respaldo en **tu propio
Google Drive** en vez de guardarlo o compartirlo a mano. Es **opcional** y
funciona así:

- **Tú lo conectas.** La primera vez, Google te muestra su pantalla de permiso
  y eliges la cuenta. MoneyTracker pide **un solo permiso**: ver, crear y borrar
  **sus propios archivos** en una carpeta oculta de tu Drive (la «carpeta de
  datos de la aplicación»). **No puede ver, abrir ni modificar ningún otro
  archivo** de tu Drive, y tú no ves esa carpeta en la app de Drive.
- **Qué sube.** Solo el archivo de respaldo, **siempre cifrado con tu
  contraseña** (en Drive la contraseña es obligatoria), y estos datos técnicos
  para listarlo: fecha, versión de la app y modelo del teléfono. Google guarda
  el archivo cifrado; sin tu contraseña, ni Google ni nosotros podemos leerlo.
- **Cuántas copias.** Se guardan las 2 más nuevas; al subir una nueva, la app
  borra las más viejas de esa carpeta. Ocupan espacio de **tu** cuenta de Google.
- **Restaurar** descarga el respaldo a tu teléfono, lo descifra ahí con tu
  contraseña y reemplaza los datos de la app.
- **Nosotros no recibimos nada.** El archivo va directo de tu teléfono a tu
  Google Drive. No hay ningún servidor de MoneyTracker en medio, y el acceso a
  Drive se usa **solo** para guardar, listar, descargar y borrar tus respaldos.
- **Desconectar.** En la pantalla Respaldo, «Desconectar Google Drive» retira el
  permiso. También puedes quitarlo desde
  [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
  Los respaldos que ya estén en Drive no se borran al desconectar ni al
  desinstalar la app; puedes eliminarlos desde la configuración de Google Drive
  (*Administrar apps → MoneyTracker → Borrar datos ocultos de la app*).

El uso y la transferencia a cualquier otra aplicación de la información
recibida de las APIs de Google cumplirá la [Política de datos de usuario de los
servicios de las APIs de Google](https://developers.google.com/terms/api-services-user-data-policy),
incluidos los requisitos de uso limitado.

## Con quién se comparten tus datos

**Tus datos financieros, con nadie.** Solo salen de la aplicación si tú lo
decides: al compartir un archivo de respaldo o subirlo cifrado a tu Google
Drive, como se explica arriba, o si
adjuntas a un reporte de problema una captura que los muestre.

**Los datos técnicos de la sección anterior los recibe Google** (Google LLC),
como proveedor de anuncios, y pueden procesarse en servidores fuera de tu país.
Google puede compartirlos con los anunciantes y redes de anuncios con los que
trabaja, según su política y, en Europa, según lo que aceptes en el formulario
de consentimiento.

**Las métricas técnicas de ML Kit** las recibe Google solo si usas el escaneo de
tickets, y **la descarga del modelo de dictado** la atiende Hugging Face solo si
usas «Dictar», como se explica arriba. Ninguna de las dos lleva tus datos
financieros, tus fotos ni tu voz.

**Los reportes de problemas y los mensajes de «Contáctanos»** los recibe el
desarrollador a través de Google Forms, solo si tú envías uno (ver las
secciones siguientes).

Fuera de eso, MoneyTracker no incorpora otros servicios de analítica, informes
automáticos de errores ni redes sociales.

## Reportar un problema

En *Ajustes → Acerca de → Reportar un problema* puedes avisarnos de un fallo.
Es opcional y funciona así:

- **La aplicación solo abre un formulario de Google Forms en tu navegador.** No
  envía nada por su cuenta: tú escribes el reporte y decides si lo envías.
- **La aplicación prellena cinco datos técnicos** para ayudarnos a reproducir el
  fallo: la versión de la app, el modelo del teléfono, la versión de Android, el
  tema (claro u oscuro) y el idioma. Los ves en el formulario antes de enviarlo
  y puedes cambiarlos o borrarlos. **Nunca incluye tus datos financieros.**
- **El formulario te pide iniciar sesión con tu cuenta de Google**, porque
  permite adjuntar capturas de pantalla o videos como evidencia. Al subir un
  archivo, Google registra el nombre y la foto de tu cuenta de Google, y el
  desarrollador puede verlos junto al archivo.
- **Los adjuntos son opcionales y se guardan en el Google Drive del
  desarrollador.** Una captura de la app puede mostrar montos, cuentas o
  movimientos: si no quieres compartirlos, tápalos antes de subirla. Lo que
  adjuntes solo se usa para resolver tu reporte.
- **Tu correo es opcional:** déjalo solo si quieres que te respondamos.

Recibimos únicamente lo que envías en el formulario. Lo usamos para encontrar y
arreglar el problema y lo borramos cuando ya no hace falta; si quieres que lo
borremos antes, escríbenos desde «Contáctanos». Google procesa el formulario
según su [política de privacidad](https://policies.google.com/privacy).

## Contáctanos

En *Ajustes → Acerca de → Contáctanos* (o desde el
[formulario de contacto](https://didier-cruz.github.io/moneytracker/contacto.html)) puedes escribirnos dudas, sugerencias o
pedidos sobre tus datos. Es opcional y funciona así:

- **La aplicación solo abre un formulario de Google Forms en tu navegador.** No
  envía nada por su cuenta: tú escribes el mensaje y decides si lo envías.
- **No hace falta iniciar sesión** ni tener cuenta de Google, y el formulario no
  permite adjuntar archivos.
- **Recibimos el motivo y tu mensaje**, y la versión de la app y el idioma, que
  la aplicación prellena para entender tu caso. **Nunca incluye tus datos
  financieros**; no escribas en el mensaje saldos, números de cuenta ni
  contraseñas: no los necesitamos.
- **Tu correo y tu nombre son opcionales:** déjalos solo si quieres que te
  respondamos.

Usamos tu mensaje solo para responderte o atender lo que pides, y lo borramos
cuando ya no hace falta; puedes pedirnos que lo borremos antes desde el mismo
formulario. Google procesa el formulario según su
[política de privacidad](https://policies.google.com/privacy).

## Cuánto tiempo se conservan tus datos, y cómo eliminarlos

Tus datos permanecen en tu dispositivo mientras tú quieras. Como no existe copia
remota en nuestro poder, tienes control completo sobre ellos:

- **Borrar un dato concreto:** elimínalo desde la propia aplicación.
- **Borrar todo de una vez:** Ajustes de Android → Aplicaciones → MoneyTracker →
  Almacenamiento → *Borrar datos*.
- **Desinstalar la aplicación:** Android elimina automáticamente toda la
  información asociada.

Cualquiera de las tres opciones es definitiva e irreversible. **No conservamos
ninguna copia**, así que no hay nada que solicitarnos para que lo borremos.

Los datos técnicos que recibe Google por los anuncios los conserva y elimina
Google según su política. Puedes restablecer o eliminar tu ID de publicidad en
los ajustes de Android, y gestionar tus datos con Google en
[myaccount.google.com](https://myaccount.google.com).

Los **archivos de respaldo** que hayas creado no forman parte de la aplicación:
están donde tú los guardaste o enviaste, y desinstalar la aplicación **no los
borra**. Si quieres eliminarlos, hazlo desde esa carpeta o ese servicio.

## Advertencia importante sobre tus datos

Precisamente porque nada se envía a la nube por sí solo, **si pierdes el
dispositivo, lo restableces de fábrica o desinstalas la app, solo podrás
recuperar tu información si antes creaste un archivo de respaldo y lo guardaste
fuera del teléfono**. La aplicación te muestra la fecha de tu último respaldo
para que sepas qué tan reciente es.

## Menores de edad

MoneyTracker no está dirigida a menores de 13 años. No recopilamos a sabiendas
datos de menores, y los anuncios no están pensados para ellos.

## Tus derechos

Normativas como el RGPD europeo o la CCPA de California reconocen derechos de
acceso, rectificación, eliminación y portabilidad sobre tus datos personales. En
MoneyTracker esos derechos se cumplen por diseño para tus datos financieros: **tú
ya posees todos tus datos, en tu dispositivo, y solo tú puedes consultarlos,
modificarlos o borrarlos.**

Si nos enviaste un reporte de problema o un mensaje, puedes pedirnos que te
digamos qué recibimos o que lo borremos, junto con sus adjuntos, desde
«Contáctanos».

Para los datos de anuncios, el responsable es Google: puedes ejercer tus
derechos con Google, retirar o cambiar tu consentimiento desde «Privacidad de
anuncios» (en Europa) y restablecer tu ID de publicidad en los ajustes de
Android. Si tienes dudas, escríbenos y te orientamos.

## Cambios en esta política

Si en el futuro alguna versión de la aplicación modificara su comportamiento —por
ejemplo, incorporando una copia de seguridad automática en la nube o una nueva
red de anuncios—, esta política
se actualizará **antes** de publicar esa versión, y el cambio se indicará de forma
destacada en la descripción de la actualización en Google Play.

**Historial:** 6 de noviembre de 2026 — se añaden las fotos de comprobantes
(versión 1.1), las compras a cuotas y el archivo de respaldo con contraseña
opcional (versión 1.2). 13 de noviembre de 2026 — se añaden los préstamos y
los recordatorios locales de pago, con los permisos de notificaciones y de aviso
de arranque del teléfono (versión 1.6). 18 de noviembre de 2026 — la aplicación
muestra anuncios de Google AdMob y, solo para ellos, usa internet y el ID de
publicidad; tus datos financieros siguen sin salir del teléfono (versión 1.7).
22 de noviembre de 2026 — se añaden el escaneo de tickets y el dictado por voz,
procesados en el teléfono, con el permiso de micrófono, las métricas técnicas de
Google ML Kit y la descarga del modelo de dictado desde Hugging Face; y el
recordatorio local de respaldo (versión 1.9). 23 de noviembre de 2026 — se
añade «Reportar un problema»: abre un formulario de Google Forms prellenado con
datos técnicos, que pide iniciar sesión con Google y permite adjuntar capturas o
videos (versión 1.10). 29 de noviembre de 2026 — se añade la captura
automática por notificaciones, opcional, con el acceso a notificaciones de
Android, que solo lee avisos de Google Wallet y de bancos por SMS o Gmail y los
procesa en el teléfono; y la descarga de su archivo público de configuración desde GitHub
Pages (versión 1.11). 2 de diciembre de 2026 — el anuncio queda
solo en Balance: la pantalla Análisis se retira y sus gráficos pasan a otras
pantallas; no cambia qué datos se recopilan. 2 de diciembre de 2026 — se añade
el respaldo opcional en tu propio Google Drive, siempre cifrado con tu
contraseña y en la carpeta privada de la app, con la declaración de uso
limitado de las APIs de Google (versión 1.14). 2 de diciembre de 2026 — la
captura automática queda limitada a El Salvador, según el país de la SIM o de la
red, que se consulta solo en el teléfono (versión 1.15). 18 de diciembre de
2026 — se añade «Contáctanos», un formulario de Google Forms sin inicio de
sesión, que reemplaza al correo de contacto (versión 1.19).

## Contacto

Para cualquier duda sobre esta política, escríbenos desde *Ajustes → Acerca de
→ Contáctanos* en la aplicación o desde el
**[formulario de contacto](https://didier-cruz.github.io/moneytracker/contacto.html)**, sin iniciar sesión.

---

*Esta política describe el comportamiento real de la versión publicada de
MoneyTracker. Los permisos que la aplicación declara pueden revisarse en Google
Play.*
