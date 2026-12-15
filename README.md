# Ruta con Historia: Asturias y Cantabria

Una web app (PWA) para el móvil que, mientras viajas en coche, sigue tu posición por GPS y te cuenta en voz alta curiosidades y efemérides de cada lugar por el que pasas. Incluye 45 lugares de Asturias y Cantabria, un registro del viaje con mapa y una ruta de prueba para ensayar en casa.

## Ponerla en el móvil (Android)

El GPS solo funciona desde una dirección `https`. Este repositorio ya está listo para **GitHub Pages**: en el repositorio, Settings, Pages, Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`. En un par de minutos la app estará en `https://infanteeric03-spec.github.io/efem-rides/`.

Otras opciones:

- **Netlify Drop**: entra en app.netlify.com/drop y arrastra esta carpeta ya descomprimida. Puede pedirte crear una cuenta gratuita para que el sitio no caduque.
- **Cloudflare Pages**: crea un proyecto y sube la carpeta.

Después, en el móvil:

1. Abre la dirección en Chrome, con cobertura.
2. Menú de Chrome (los tres puntos), **Instalar app** o **Añadir a la pantalla de inicio**.
3. Abre la app instalada una vez con datos para que guarde todo. A partir de ahí abre sin cobertura.
4. Al pulsar **Empezar viaje**, concede el permiso de ubicación.

## En el coche

- Móvil en el soporte y conectado al cargador. La pantalla debe seguir encendida: si se apaga, Chrome suspende el GPS y la voz. La app pide que no se apague y tiene un modo de pantalla tenue en Ajustes.
- Configura todo antes de arrancar. Está pensada para escucharla, no para mirarla.
- Si el móvil está en el modo de ahorro de batería, puede cortar el GPS. Desactívalo para Chrome durante el viaje.

## Probar en casa

En Ajustes, bajo **Probar sin salir de casa**, hay cuatro rutas simuladas (por ejemplo, Ribadesella a Santander, que cruza de Asturias a Cantabria). La prueba no se guarda en tu viaje.

## Qué hace

- **Memoria entre viajes**: la app recuerda qué datos de cada lugar te ha contado y en el siguiente viaje sigue por el siguiente. Cuando ha contado todos los de un lugar, no los repite por su cuenta hasta pasados 30 días (con Otro dato sí). Si un mismo sitio aparece dos veces (lugar de la app y de Wikipedia, o en dos rutas), solo se cuenta una vez por viaje. En **Ajustes, Durante el viaje, Datos ya contados** puedes empezar de cero.
- **Tu localidad**: en Ajustes puedes indicar dónde vives (o usar tu ubicación actual). Al salir o llegar a casa no te cuenta nada de ella, o solo un dato por semana si lo prefieres. Tampoco te avisa de que "se acerca" tu localidad.
- En la pantalla de inicio, la señal muestra la **provincia y la localidad** donde está el móvil (por GPS y OpenStreetMap; sin conexión, el lugar conocido más cercano). La tarjeta de efemérides muestra varias de esa provincia, con **Anterior** y **Siguiente** o deslizando el dedo: primero las de hoy en Wikipedia que mencionan la provincia o la localidad, después las propias de Asturias y Cantabria más cercanas en el calendario y, si hacen falta, las de hoy en España.
- Al abrir la app con un viaje sin terminar (de menos de 12 horas), elige **Continuar** para seguirlo o **Nuevo viaje** para empezar de cero. Mientras no hay viaje en marcha, los contadores de la pestaña Ruta están a cero; el viaje guardado se ve en la pestaña Viaje.
- Al empezar el viaje se abre la **vista de conducción**, dividida en zonas de altura fija para que los botones no se muevan nunca durante el viaje: arriba la señal con el lugar, el próximo lugar y la distancia (el nombre se encoge si es largo), la radio y **Mostrar contenido**; abajo, los botones grandes. **Mostrar contenido** y **Parar viaje** piden un segundo toque. El texto se abre en una ventana sobre la señal que se cierra sola a los 30 segundos o al llegar a otro lugar. En Ajustes se puede ocultar el texto durante el viaje (la voz sigue contando los datos) o desactivar la vista de conducción.
- Avisa al entrar en cada lugar y cuenta un dato; si sigues dentro, cuenta más (hasta tres).
- Avisa del siguiente lugar cuando te acercas a uno que aún no has visto.
- Dice "Entrando en Cantabria" o "Entrando en Asturias" al cruzar.
- Al empezar, cuenta la efeméride del día, o una del mes si no hay del día.
- Modo ahorro en Ajustes: atiende una posición cada 3 o 5 segundos (por defecto, todas, que suele ser una por segundo). Reduce el trabajo del móvil, pero el GPS sigue encendido, así que la batería mejora poco. Lo que más gasta es la pantalla.
- Guarda el recorrido, calcula distancia y velocidades, y lo exporta como GPX.

## Editar los lugares

En la pestaña **Lugares**:

- Abre un lugar y pulsa **Editar** para corregir sus datos, borrarlos, cambiarlos de orden (↑ ↓) o añadir otros. **Ocultar este lugar** hace que no se cuente en los viajes, y **Restaurar el original** deshace tus cambios.
- **+ Nuevo lugar** crea uno tuyo: nombre, provincia, posición (tu ubicación actual o tocando en el mapa), tamaño de la zona y sus datos.
- **El navegador manda** (solo app Android): si Google Maps u otro navegador da un aviso de voz mientras la app lee un dato, la app se calla (pierde el foco de audio) y el aviso se oye solo. Se puede elegir en Ajustes → Voz entre callarse o bajar el volumen (del 20 al 90 %; al bajar, repite lo que queda de la frase con menos volumen y lo restaura al terminar el aviso). Orden: navegador, luego la voz de la app (que baja a Spotify o similar) y, de base, la multimedia externa.
- **Órdenes del coche con la app cerrada**: si desde Android Auto pulsas Iniciar ruta, play o una emisora y la app no está abierta, la orden se guarda 10 minutos y se ejecuta al abrir la app. La pantalla del coche pregunta «¿Forzar el inicio?» (Sí / No) con una cuenta atrás de 10 s (barra en pantalla): si no contestas se asume Sí y, con Sí, intenta abrir la app, sobre la pantalla de bloqueo si el móvil está bloqueado; si Android no lo permite, avisa y la orden queda guardada.
- **Fuera de Asturias y Cantabria**: la efeméride del día del inicio del viaje espera a la primera posición del GPS y es la de ese sitio (provincia, localidad o país, desde Wikipedia); las efemérides propias solo se cuentan a menos de 80 km de algún lugar de la app.
- **Viaje a cualquier país por tierra**: «Desde» se rellena solo con la ubicación actual; el destino se busca en todo el mundo (prefiriendo lo cercano) y se rechaza si la ruta necesita barco (ferry) o no hay carretera.
- **Destino entre los lugares de la app** (pestaña Lugares → Viaje a un nuevo destino): «Desde» y «Hasta» reconocen los lugares de la app (sugerencias al escribir y lista completa); si el nombre coincide se usan sus coordenadas sin buscar en internet. Con la ruta preparada, «Validar e iniciar ruta» empieza el viaje. El cálculo de la ruta sigue necesitando conexión (OSRM).
- **Desplegables propios** (`dropdown.js`): todos los `<select>` se muestran como una lista con el aspecto de la app (teclado, lectores de pantalla y cambio de valor por código incluidos); el `<select>` sigue existiendo, oculto, y manda.
- **Bluetooth del coche** (solo app Android): en Ajustes → Coche activas el interruptor y eliges tu coche en una lista de dispositivos emparejados; el viaje empieza al conectarse y se para 20 s después de desconectarse.
- **Android Auto** (solo app Android): la app aparece en la pantalla del coche como app de medios (la sesión de medios solo se activa mientras suena la radio de la app, para no quitar el control a Spotify) con el lugar y el dato actuales y un botón **Iniciar ruta / Parar ruta** (también al principio de la lista de la app), los botones de siguiente y anterior (cambian de emisora mientras suena la radio de la app, también con los botones del volante; sin radio, siguiente cuenta otro dato), «Otro dato» y los de Repetir y Silencio, con el nombre del sitio y, en lugar de la descripción, el próximo lugar con su distancia (con la radio de la app sonando, arriba alterna cada 30 s «Ahora» y «Próximo» y abajo va la emisora), un fondo muy tenue a elegir en Ajustes → Coche (costa, montañas, mapa, camino, arcos o ninguno) y la lista de tus emisoras favoritas para elegir la radio desde el coche. Una app instalada fuera de Google Play exige activar «Fuentes desconocidas» en los ajustes de desarrollador de Android Auto (tocar diez veces en la versión de Android Auto).
- **Tema**: por defecto sigue al móvil (claro u oscuro); se puede fijar en Ajustes → Tema.
- **Voces en Android**: Ajustes → Voz lista las voces en español del móvil y permite elegir una; «Instalar más voces» abre los ajustes de texto a voz de Android para descargar otras (Google, Samsung…).
- **iPhone**: durante el viaje la web pide a Safari la sesión de audio «transient» (con la radio, «playback»), para que suene con el interruptor de silencio y salga por altavoces y CarPlay (iOS 16.4 o superior).
- **Distintivo APP**: la aplicación Android muestra «APP» junto al título de la cabecera y su icono lleva una pastilla «APP» en la esquina inferior derecha; la web no lleva ninguno.
- **Novedades**: al actualizar, la app muestra una vez la lista de cambios (`novedades.js`; hay que añadir una entrada por versión, y una prueba lo comprueba). También en Ajustes → Ayuda → Novedades.
- **Resumen del viaje**: al parar un viaje aparece un resumen (km, tiempo, lugares y datos escuchados) que se puede compartir como texto.
- **Este dato está mal**: botón bajo el dato en pantalla; lo anota y sale en «Exportar cambios» para revisarlo.
- **Exportar cambios** guarda tus cambios en un archivo (en la app Android, se copian al portapapeles para pegarlos en una nota o un mensaje) e **Importar cambios** los recupera en este u otro móvil.

Los cambios se guardan solo en ese móvil. Para incorporarlos a la app para todos, basta con enviar el archivo exportado.

## Destinos nuevos

Para viajar fuera de los lugares que trae la app (por ejemplo, Oviedo–León):

1. En la pestaña **Lugares**, debajo del buscador, pulsa **+ Viaje a un nuevo destino**, escribe el destino (y el origen si no sales de donde estás) y pulsa **Preparar viaje**. Hazlo con cobertura, mejor con wifi.
2. La app calcula la ruta con OSRM (sobre OpenStreetMap), busca en Wikipedia los pueblos y lugares a menos de unos 4 km de la carretera, se queda con los más relevantes (uno cada 3 km como mucho) y guarda su resumen en el móvil. En el coche funciona sin conexión.
3. Indica también la **fecha de salida**. La app busca efemérides de ese día (en Wikipedia y en sus datos propios) que mencionen los pueblos del camino y las muestra en el resumen. Si viajas ese día, al entrar en cada uno de esos pueblos te cuenta primero su efeméride ("Un día como hoy…"). Las efemérides propias con fecha (por ejemplo, Severo Ochoa en Luarca el 24 de septiembre) se cuentan siempre que pases por el lugar ese día, prepares ruta o no.
4. Debajo del resumen aparece un **mapa de la ruta** con los lugares de los que te hablaré: marrones los de la app, amarillos los de Wikipedia y naranjas los que tienen efeméride ese día. Al tocar uno puedes escucharlo, **quitarlo de este viaje** o editarlo. El mapa necesita conexión para dibujar las calles.
5. Para probarla antes de salir: **Ajustes, Probar sin salir de casa**, elige **Ruta preparada**.

Además, con **Buscar lugares sobre la marcha** activado y cobertura, la app consulta Wikipedia unos 7 km por delante cuando no le quedan lugares por contar en esa dirección (si estás parado o despacio, busca alrededor del sitio donde estás; cuenta solo los lugares que aún no ha contado en el viaje, así que si cambias de ruta o ya has pasado por los de delante, busca otros nuevos).

Los lugares propios de Asturias y Cantabria tienen prioridad: no se añade ningún pueblo de Wikipedia a menos de 3 km de uno de ellos. Los textos de Wikipedia se publican con licencia CC BY-SA; cada lugar enlaza a su artículo en la pestaña Lugares.

## App Android

Además de la web, el repositorio genera una **app Android** (carpeta `app/`, hecha con Capacitor a partir de la misma web). Frente a la web tiene tres ventajas:

- **La voz baja la música de otras apps** (Spotify, YouTube Music…) mientras cuenta un dato y la vuelve a subir al terminar, igual que las indicaciones de Google Maps.
- **Sigue funcionando con la pantalla apagada**: el GPS usa un servicio de Android con una notificación fija ("Siguiendo el viaje…").
- Se abre como cualquier app, sin navegador.

### Instalarla

1. En la web, **Ajustes, App, Descargar APK**. O bien, en el móvil, abre la página de **Releases** del repositorio y descarga `ruta-con-historia.apk` de la última versión (o directamente: `https://github.com/infanteeric03-spec/efem-rides/releases/latest/download/ruta-con-historia.apk`).
2. Ábrelo. Android pedirá permitir **instalar apps de origen desconocido** para el navegador o el gestor de archivos: acéptalo solo para esto.
3. Al abrir la app y pulsar Empezar viaje, concede **ubicación** y **notificaciones**.

La app avisa sola cuando hay una versión nueva (lo comprueba en GitHub cada vez que se abre con conexión; si pulsas «Ahora no», te lo vuelve a proponer la siguiente vez que la abras) y en **Ajustes, App** hay un botón **Buscar actualización**. El aviso abre la descarga en Chrome; la instalación siempre la confirmas tú.

Cada noche a las 00:00 (hora de Madrid) el flujo **Comprobación nocturna del APK** mira si hay cambios de la web que no están en el último APK publicado y, si los hay, lanza la compilación. También se puede compilar a mano desde la pestaña **Actions**, flujo **App Android**, botón **Run workflow**. Para actualizar, descarga el APK nuevo e instálalo encima: se conservan tus ajustes y viajes.

La app está firmada con una clave de uso personal incluida en el repositorio (`app/android/app/ruta-con-historia.keystore`). Sirve para instalarla y actualizarla en tus móviles, no para publicarla en Google Play.

## Radio

La pestaña **Radio** reproduce emisoras por internet. Vienen como favoritas Europa FM, COPE, Cadena SER, LOS40 y LOS40 Classic, y con el buscador se puede añadir cualquier otra. Las emisoras se buscan en [Radio Browser](https://www.radio-browser.info), un directorio público y gratuito, así que la app usa siempre el enlace vigente de cada una.

- Mientras la app cuenta un dato, la radio baja (o se pausa, según Ajustes de la pestaña Radio) y vuelve a subir al terminar.
- Si se corta por falta de cobertura, reconecta sola cuando vuelve la señal.
- En la vista de conducción hay dos botones: **Radio** (encender o apagar) y **Otra radio**.
- Al pulsar **Parar viaje** se para también la radio.
- El buscador permite elegir país: España, República Dominicana o todos. Sin escribir nada, muestra las emisoras más escuchadas del país elegido.
- Gasta unos 60 MB de datos por hora.

## Añadir o corregir lugares

Los datos están en `data-asturias.js` y `data-cantabria.js`. Cada lugar tiene este formato:

```js
add("id-unico", "Nombre", latitud, longitud, radioEnKm, [
  "Primer dato (presentación).",
  "Segundo dato.",
]);
```

Las efemérides con fecha están en `data-dias.js`. Escribe las cifras en letra cuando quieras controlar cómo las lee la voz (por ejemplo, "siglo ocho").

## Aviso sobre los datos

Los datos son una selección propia. En octubre de 2026 se revisaron las fechas y cifras con más riesgo de error contrastándolas con fuentes web (Turismo de Asturias y de Cantabria, Wikipedia, RAE, prensa regional) y se corrigieron las que no cuadraban. Hay fechas que la tradición discute, como la batalla de Covadonga (718 o 722) o el lugar de nacimiento de Juan de la Cosa, y así se indica en la propia app. Antes de citar alguna cifra en público, compruébala.

## Guía de uso

La primera vez que se abre cada pestaña aparece una guía corta: la pantalla se oscurece, se ilumina el botón que se explica y una mano dibujada hace el gesto (tocar, tocar dos veces o deslizar). La guía de la pestaña Ruta enseña también la vista de conducción. Nunca aparece con el viaje en marcha y se puede saltar en cualquier momento. Para verla de nuevo: **Ajustes, Ayuda, Ver la guía**.


## Emisoras de partida

Europa FM, COPE, Cadena SER, LOS40 y LOS40 Classic usan primero sus enlaces oficiales y, si fallan, buscan en el directorio Radio Browser. La tarea **Comprobar emisoras** (pestaña Actions) prueba todos los enlaces cada lunes y a petición.
