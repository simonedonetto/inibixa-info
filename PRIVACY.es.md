# Política de privacidad de INIBIXA Mail

[English](PRIVACY.md) · [Italiano](PRIVACY.it.md) · Español

Versión del 30 de diciembre de 2026, válida para INIBIXA Mail 1.8.2 y posteriores.

Esta política explica qué datos trata la aplicación INIBIXA Mail para Windows, dónde se conservan, a quién se comunican y qué derechos tiene el usuario. Se facilita conforme a los artículos 12 y 13 del Reglamento (UE) 2016/679 (RGPD).

## 1. Responsable del tratamiento

Simone Donetto, Italia (en adelante, «el autor»). Contacto: [inibixa.privacy@gmail.com](mailto:inibixa.privacy@gmail.com).

El autor es responsable del tratamiento de los datos descritos en los apartados 5 y 6. No realiza ningún tratamiento de los datos que permanecen en el PC o que pasan entre el PC y los servicios de correo: no recibe el correo del usuario ni decide su uso.

## 2. En resumen

- La aplicación funciona en el PC del usuario y se comunica directamente con los servicios de correo que el usuario conecta.
- El autor no dispone de servidores por los que pase el correo. No recibe mensajes, contraseñas ni direcciones, y no puede leerlos.
- La aplicación no contiene publicidad, no recoge estadísticas y no rastrea al usuario.

## 3. Datos conservados en el PC

| Dato | Dónde se conserva | Protección |
|---|---|---|
| Mensajes, borradores, direcciones, firmas, configuración | Archivo de la aplicación | Cifrado |
| Archivos adjuntos descargados o por enviar | Carpeta de la aplicación | Cifrados individualmente |
| Contraseñas de las cuentas, autorizaciones de acceso, clave de los datos | Administrador de credenciales de Windows | A cargo de Windows y vinculada al usuario de Windows |
| Copias de seguridad de cuentas, borradores y correo por enviar | Carpeta de la aplicación | Cifradas |
| Registro técnico de errores | Carpeta de la aplicación | Sin cifrar. No contiene textos, direcciones ni contraseñas y nunca se envía |

El cifrado protege los datos si alguien sustrae el disco o usa otro usuario del mismo PC. No los protege de quien usa el mismo usuario de Windows, ni de un programa dañino ejecutado por el usuario.

El cifrado no cubre:

- los **archivos adjuntos abiertos** con otro programa, que permanecen en una carpeta temporal hasta que se cierra la aplicación;
- lo que el usuario **guarda, imprime o copia**;
- las **notificaciones**. Si no se cambia la configuración, solo indican que ha llegado correo nuevo. Si el usuario elige mostrar el remitente y el asunto, esta información pasa a Windows, que puede mostrarla incluso con la pantalla bloqueada y conservarla en el centro de notificaciones. El texto del mensaje no aparece nunca. La elección se modifica en Configuración › Notificaciones y vale para las notificaciones posteriores: las ya recibidas se eliminan desde el centro de notificaciones;
- los archivos de trabajo del **motor web de Windows** (WebView2), que muestra los mensajes en modo privado.

## 4. Comunicaciones con el exterior

La aplicación se comunica únicamente con los siguientes destinatarios.

- **Los servicios de correo conectados por el usuario** (Apple, Google, Microsoft u otros), para recibir, enviar y ordenar el correo. La conexión siempre está cifrada. Estos servicios reciben lo mismo que de cualquier programa de correo, incluida la dirección de red (IP). Mientras el usuario escribe, el borrador se guarda también en la carpeta Borradores de su cuenta, antes del envío.
- **La página de acceso de Microsoft**, si el usuario conecta una cuenta de Outlook, Hotmail o Live. El acceso se realiza en el navegador, donde la dirección ya escrita en la aplicación aparece introducida. La aplicación no ve la contraseña: recibe la dirección de la cuenta y una autorización para leer y enviar el correo, que conserva en el Administrador de credenciales de Windows. La autorización se puede revocar en cualquier momento en la [página de la cuenta de Microsoft](https://microsoft.com/consent).
- **El dominio de la dirección de correo**, cuando se añade una cuenta de un servicio que la aplicación no conoce. Para encontrar los servidores correctos, la aplicación consulta al servicio DNS que usa el PC sobre la parte de la dirección que sigue a la arroba e intenta conectarse a ese dominio con conexiones cifradas. En esta búsqueda no transmite la dirección completa ni la contraseña.
- **Los sitios que alojan las imágenes de un mensaje**, solo si el usuario elige mostrarlas. Si no se cambia la configuración, están bloqueadas, porque pueden revelar al remitente cuándo y desde dónde se ha abierto el mensaje.
- **Los sitios de los enlaces abiertos por el usuario**, incluidos los enlaces al sitio web de INIBIXA Mail. Se abren en el navegador, que sigue sus propias reglas.
- **Microsoft**, desde donde la aplicación se descarga y se actualiza a través de Microsoft Store. La aplicación es gratuita: no exige pagos y no comprueba licencias.

Windows, WebView2 y Microsoft Store pertenecen a Microsoft, que puede recoger datos por su cuenta según sus propias políticas. INIBIXA Mail pide a Windows que no informe de sus cierres inesperados y desactiva, en el motor web, la comprobación de direcciones y el envío de archivos de error.

Al cerrar la ventana, la aplicación puede seguir activa junto al reloj y continuar recibiendo correo. Esta opción se desactiva en Configuración › Notificaciones. El inicio con Windows está desactivado mientras el usuario no lo elija.

## 5. Datos tratados por el autor

**El autor no recibe ningún dato de la aplicación.** Los datos descritos en los apartados 3 y 4 permanecen en el PC o pasan directamente entre el PC y los destinatarios indicados.

**Microsoft Store** facilita al autor datos agregados sobre descargas y uso. Microsoft puede mostrarle también informes técnicos de error recogidos por Windows, si están activados en el PC; la aplicación pide a Windows que no los cree.

**Reseñas.** Quien publica una reseña en Microsoft Store muestra al autor el nombre usado en la tienda, el país, el texto, la puntuación, la fecha y la versión de la aplicación. El autor usa estos datos solo para leer la reseña, responder y corregir los defectos comunicados, sobre la base del interés legítimo en hacerlo (artículo 6, apartado 1, letra f), del RGPD). Las consulta en el sitio de Microsoft y no hace copias de ellas. Las reseñas y las respuestas públicas son visibles para todos y permanecen en la tienda durante el tiempo y según las reglas que establece Microsoft.

**Solicitudes de ayuda.** Si el usuario escribe al autor, se aplican las reglas siguientes.

| Aspecto | Regla |
|---|---|
| Datos tratados | Dirección de correo y contenido de los mensajes enviados al autor |
| Finalidad | Responder y, si es necesario, corregir los defectos comunicados |
| Base jurídica | Solicitudes de quien usa o quiere usar la aplicación: artículo 6, apartado 1, letra b), del RGPD. Otros casos: interés legítimo en responder a quien escribe y en corregir los defectos, letra f) |
| Conservación | 12 meses como máximo desde la última respuesta, o menos si el usuario pide antes la supresión |
| Proveedor del servicio de correo | Google (Gmail), que aloja el buzón del autor. Puede tratar los datos también fuera de la Unión Europea, según su propia [política](https://policies.google.com/privacy?hl=es) y con las [garantías para las transferencias](https://policies.google.com/privacy/frameworks?hl=es) que describe |

Escribir al autor es voluntario; sin una dirección, sin embargo, no es posible recibir respuesta. Se ruega no enviar contraseñas ni mensajes de otras personas. El autor comunica los datos solo al proveedor indicado en la tabla y, si la ley lo exige, a las autoridades. No los vende, no toma decisiones automatizadas y no crea perfiles.

## 6. El sitio web de INIBIXA Mail

El sitio web no usa cookies, no recoge estadísticas y no carga contenidos de otros sitios. Lo aloja Cloudflare, que para mostrar y proteger las páginas trata la dirección de red y los datos técnicos de quienes las visitan. Lo hace por cuenta del autor, como encargado del tratamiento, conforme a un [acuerdo de tratamiento de datos](https://www.cloudflare.com/cloudflare-customer-dpa/). Para algunos fines propios, como la seguridad de su red, actúa en cambio como responsable independiente. Los fines y los plazos de conservación se describen en la [política de Cloudflare](https://www.cloudflare.com/privacypolicy/). Para las transferencias fuera de la Unión Europea, Cloudflare declara estar adherida al Marco de Privacidad de Datos UE-EE. UU. (*Data Privacy Framework*) y aplicar las cláusulas contractuales tipo, [descritas en esta página](https://www.cloudflare.com/trust-hub/gdpr/). El autor no recoge ni conserva datos sobre las visitas. La base jurídica es el interés legítimo en ofrecer el sitio web de forma segura (artículo 6, apartado 1, letra f), del RGPD).

## 7. Derechos del usuario

Los derechos siguientes se refieren a los datos que recibe el autor, descritos en los apartados 5 y 6. Para ejercerlos basta con escribir al contacto indicado en el apartado 1; no cuesta nada y el autor responde en el plazo de un mes. El usuario puede solicitar:

- **acceso**: saber si el autor tiene datos suyos y recibir una copia;
- **rectificación**: corregir datos erróneos o incompletos;
- **supresión**: hacer que se eliminen sus datos;
- **limitación**: hacer que se suspenda el uso de los datos, por ejemplo mientras se comprueba su exactitud;
- **portabilidad**: recibir en un formato de uso común los datos tratados conforme al artículo 6, apartado 1, letra b).

**Derecho de oposición.** Cuando la base jurídica es el interés legítimo, el usuario puede oponerse al tratamiento en cualquier momento, por motivos relacionados con su situación particular. El autor deja de usar esos datos, salvo que acredite motivos legítimos imperiosos que prevalezcan sobre los derechos del usuario, o que los datos sean necesarios para formular, ejercer o defender reclamaciones.

**Reclamación.** El usuario puede dirigirse a la autoridad de control del país en que vive, en que trabaja o en que considere que se ha producido la infracción: en España, la [AEPD](https://www.aepd.es); en Italia, el [Garante per la protezione dei dati personali](https://www.garanteprivacy.it).

Para el correo, los derechos se ejercen ante el servicio que lo aloja: el autor no lo recibe y no puede consultarlo, corregirlo ni borrarlo.

## 8. Acceso a los datos y supresión

El usuario consulta sus datos directamente en la aplicación. El correo está disponible también en el sitio web del servicio que lo aloja. Los archivos del disco están cifrados y no se pueden leer fuera de la aplicación.

Para borrar los datos:

- **Una cuenta**: Configuración › Cuentas › Desconectar. Elimina de este PC el correo, los archivos adjuntos y la contraseña de la cuenta. En el servidor no cambia nada.
- **Todos los datos**: Configuración › Lectura y privacidad › Eliminar todos los datos. Debe hacerse **antes** de desinstalar la aplicación, porque Windows elimina sus archivos, pero no las entradas del Administrador de credenciales.
- **Un mensaje, definitivamente**: al eliminarlo de la papelera se borra también del servidor y, por tanto, de todos los dispositivos del usuario.
- **La autorización de acceso**: se revoca en la página de la cuenta de Apple o Google, eliminando la contraseña de aplicación, o en la página de la cuenta de Microsoft. La aplicación no puede hacerlo en lugar del usuario.

La eliminación no afecta a lo que está fuera de la aplicación: archivos guardados o impresos, archivos adjuntos todavía abiertos con otros programas y datos conservados por los servicios de correo. En un disco SSD ningún programa puede garantizar que un dato borrado no se pueda recuperar con herramientas especializadas.

## 9. Menores

INIBIXA Mail no está dirigida a niños y no pregunta la edad del usuario.

## 10. Cambios

Si una nueva versión de la aplicación modifica lo descrito aquí, esta política se actualiza antes de la publicación de esa versión, con la nueva fecha.
