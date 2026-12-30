# Política de privacidad de INIBIXA Mail

[English](PRIVACY.md) · [Italiano](PRIVACY.it.md) · Español

Versión del 30 de diciembre de 2026, válida para INIBIXA Mail 1.7.0 y posteriores.

Autor y responsable del tratamiento: Simone Donetto, Italia. Contacto: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

## En resumen

INIBIXA Mail es un programa de correo para Windows. Funciona en tu PC y habla directamente con los servicios de correo que conectas. No tiene servidores propios, no muestra publicidad y no recoge estadísticas. El autor no recibe tu correo, tus contraseñas ni tus direcciones, y no puede leerlos.

## Qué se queda en tu PC

| Dato | Dónde | Cómo se protege |
|---|---|---|
| Mensajes, borradores, direcciones, firmas, configuración | Archivo de la aplicación | Cifrado |
| Archivos adjuntos descargados o por enviar | Carpeta de la aplicación | Cifrados, uno por uno |
| Contraseñas de las cuentas, permisos de acceso, clave de los datos | Administrador de credenciales de Windows | Por Windows, ligados a tu usuario |
| Copias de seguridad de cuentas, borradores y correo por enviar | Carpeta de la aplicación | Cifradas |
| Registro técnico de errores | Carpeta de la aplicación | Sin cifrar, sin textos, direcciones ni contraseñas. Nunca se envía |

El cifrado te protege si alguien se lleva el disco o usa otro usuario del PC. No te protege de quien use tu mismo usuario de Windows, ni de un programa dañino que ejecutes tú.

Quedan fuera del cifrado:

- un **archivo adjunto que abres** con otro programa: está en una carpeta temporal hasta que se cierra la aplicación;
- lo que **guardas, imprimes o copias** tú;
- las **notificaciones**: por defecto solo dicen que hay correo nuevo. Si eliges mostrar remitente y asunto, pasan a Windows, que puede mostrarlos incluso con la pantalla bloqueada y conservarlos en el centro de notificaciones. El texto del mensaje no aparece nunca. Puedes cambiarlo, o desactivarlas, en Configuración › Notificaciones. La elección vale para las notificaciones nuevas: las ya recibidas se quitan desde el centro de notificaciones;
- los archivos de trabajo del **motor web de Windows** (WebView2), que muestra los mensajes en modo privado.

## Con quién se comunica la aplicación

- **Los servicios de correo que conectas** (Apple, Google, Microsoft u otro): para recibir, enviar y ordenar el correo, siempre con una conexión cifrada. Reciben lo mismo que de cualquier programa de correo, incluida tu dirección de red. Mientras escribes, el borrador se guarda también en la carpeta Borradores de tu cuenta, antes de enviarlo.
- **La página de acceso de Microsoft**, si conectas una cuenta de Outlook, Hotmail o Live: entras allí, en tu navegador, donde la dirección que has escrito ya aparece. La aplicación nunca ve tu contraseña: recibe la dirección de la cuenta y un permiso para leer y enviar tu correo, y lo guarda en el Administrador de credenciales de Windows. Puedes retirarlo cuando quieras en la [página de tu cuenta de Microsoft](https://microsoft.com/consent).
- **El dominio de tu dirección**, cuando añades una cuenta de un servicio que la aplicación no conoce todavía: para encontrar los servidores correctos pregunta al servicio DNS que usa tu PC por la parte que va después de la arroba e intenta conectarse a ese dominio, con conexiones cifradas. En esta búsqueda no envía tu dirección completa ni tu contraseña.
- **Los sitios que alojan las imágenes de un mensaje**, solo si eliges mostrarlas. Por defecto están bloqueadas, porque dicen a quien escribe cuándo y desde dónde has abierto el mensaje.
- **Los sitios de los enlaces que abres**: se abren en tu navegador, que sigue sus propias reglas.
- **Microsoft**: la aplicación se descarga y se actualiza desde Microsoft Store. INIBIXA Mail es gratuita: no pide pagos y no comprueba licencias.

Windows, WebView2 y Microsoft Store son de Microsoft y pueden recoger datos por su cuenta, según sus propias políticas. INIBIXA Mail pide a Windows que no informe de sus cierres inesperados y desactiva en el motor web la comprobación de direcciones y el envío de archivos de error.

Si cierras la ventana, la aplicación puede seguir activa junto al reloj y continuar recibiendo correo. Se desactiva en Configuración › Notificaciones. El inicio con Windows está desactivado hasta que tú lo elijas.

## Qué recibe el autor

De la aplicación, nada. De Microsoft Store recibe datos agregados sobre descargas, uso y reseñas. Microsoft puede mostrarle también informes técnicos de error recogidos por Windows, si están activados en tu PC: la aplicación pide a Windows que no los cree.

Si escribes al autor para pedir ayuda, usa tu dirección y lo que le envías solo para responderte. Borra la conversación en un plazo de 12 meses desde la última respuesta, o antes si se lo pides. Escribir es decisión tuya, pero sin una dirección no puede responderte. No envíes contraseñas ni mensajes de otras personas.

El buzón del autor está alojado por Google (Gmail), que trata esos mensajes para prestar el servicio y puede hacerlo fuera de la Unión Europea, según su [política](https://policies.google.com/privacy?hl=es) y con las [garantías sobre transferencias](https://policies.google.com/privacy/frameworks?hl=es) que describe. El autor no cede tus datos a nadie más y no toma decisiones automatizadas ni crea perfiles.

Base jurídica: responder a quien usa o quiere usar la aplicación (artículo 6, apartado 1, letra b, del Reglamento (UE) 2016/679) y, en los demás casos, el interés legítimo en responder a quien escribe y en corregir los defectos comunicados (letra f). Puedes pedir acceso, rectificación, supresión, limitación y portabilidad, y oponerte, escribiendo al contacto indicado arriba. También puedes reclamar ante tu autoridad de protección de datos: en España, la [AEPD](https://www.aepd.es); en Italia, el [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

Para el correo que lees y escribes, los servicios que lo alojan tratan los datos según sus propias políticas.

## Cómo ver tus datos

Lo lees todo en la aplicación: correo, borradores, firmas y configuración. El correo está también en el sitio web de tu servicio. Los archivos del disco están cifrados y no se pueden leer fuera de la aplicación.

## Cómo borrarlo todo

- **Una cuenta**: Configuración › Cuentas › Desconectar. Quita de este PC su correo, sus archivos adjuntos y su contraseña. En el servidor no cambia nada.
- **Todo**: Configuración › Lectura y privacidad › Eliminar todos los datos. Hazlo **antes** de desinstalar: Windows quita los archivos de la aplicación, pero no las entradas del Administrador de credenciales.
- **Un mensaje para siempre**: al eliminarlo de la papelera desaparece también del servidor y, por tanto, de todos tus dispositivos.
- **La autorización**: elimina la contraseña de aplicación en la página de tu cuenta de Apple o Google, o el permiso en la de tu cuenta de Microsoft. La aplicación no puede hacerlo.

En un disco SSD ningún programa puede garantizar que un dato borrado no se pueda recuperar con herramientas especiales.

## Menores

INIBIXA Mail no está dirigida a niños y no pregunta la edad.

## Cambios

Si una versión nueva cambia lo que está escrito aquí, esta página se actualiza antes de su publicación, con la fecha.
