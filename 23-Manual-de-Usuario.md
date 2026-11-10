# Manual de usuario — Travel OS

**Formato elegido:** manual integrado en la aplicación (**Manual de uso**, `/ayuda`) más esta página con las mismas capturas. Se eligió así porque el usuario lo encuentra donde trabaja, siempre está actualizado con la versión desplegada y el asistente IA lo complementa respondiendo «¿cómo hago…?» desde cualquier pantalla.

- En la app: https://travel-os.pdpcomunica.com/ayuda (requiere sesión)
- Demo pública de solo lectura: botón «Entrar a la demo» en https://travel-os.pdpcomunica.com
- Usuario demo: `gerente@demo.travelos.local` / `TravelOS!demo1`, agencia `demo-agencia`

## Contenido

| Tipo de usuario | Secciones |
|---|---|
| Admin | 1, 4, 7, 8, 9, 10, 11, 12 |
| Gerente | 1, 2, 3, 4, 5, 7, 8, 9, 11, 12 |
| Asesor | 1, 2, 3, 5, 7, 8, 11 |
| Viajero | 6 |

## 1. Ingresar a TravelOS

**Para:** Admin, Gerente, Asesor

1. Abre https://travel-os.pdpcomunica.com e ingresa tu correo, contraseña y el identificador de tu agencia.
2. El gerente llega al Panel de Control con ventas cerradas, conversión, embudo y desempeño por asesor.
3. La campana superior muestra los follow-ups vencidos; «Marcar leído» baja el contador.

![1. Ingresar a TravelOS](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/01-dashboard.png)

## 2. Gestionar prospectos (CRM) y el copiloto IA

**Para:** Gerente, Asesor

1. Entra a «CRM Inteligente». Crea un prospecto con «Añadir Prospecto».
2. Arrastra la tarjeta entre columnas para cambiar la etapa (Prospecto → Cotizando → En cierre → Ganado/Perdido).
3. El panel «Co-Piloto IA» ordena los prospectos por probabilidad de cierre y explica la razón de cada puntaje.
4. Usa el ícono de tareas para programar un seguimiento; si vence, aparece en la campana.

![2. Gestionar prospectos (CRM) y el copiloto IA](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/10-crm-copiloto.png)

## 3. Cotizar con IA en lenguaje natural

**Para:** Gerente, Asesor

1. Entra a «Cotizador» y escribe el pedido tal como lo dice el cliente, por ejemplo: «Pareja a Cartagena 5 días, hotel frente al mar».
2. La IA arma 2 o 3 alternativas usando solo el catálogo y precios de tu agencia, en COP.
3. Vincula la cotización a un prospecto con el selector del encabezado y genera el PDF.
4. Pulsa «Enviar por WhatsApp»: se abre WhatsApp con las alternativas y sus precios; eliges el contacto del cliente y adjuntas el PDF.
5. Si el destino no está en tu catálogo, el sistema lo avisa en lugar de inventar precios.

![3. Cotizar con IA en lenguaje natural](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/09-cotizador-ia.png)

## 4. Enseñarle a la IA cómo habla tu agencia

**Para:** Admin, Gerente

1. Entra a «Base IA» en el menú principal (o desde el aviso del cotizador cuando falta información).
2. Escribe el tono de comunicación, las políticas (anticipos, cancelación, qué incluye) y las preguntas frecuentes.
3. Guarda. Las siguientes cotizaciones y el copiloto usarán ese contenido en títulos, resúmenes y razones.

![4. Enseñarle a la IA cómo habla tu agencia](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/11-base-conocimiento.png)

## 5. Armar el viaje y compartir el portal

**Para:** Gerente, Asesor

1. Entra a «Viajes y Portal» y abre una reserva.
2. Agrega actividades por día al itinerario. Con la «Biblioteca del catálogo» añades hoteles y actividades de tu catálogo eligiendo el día y la hora.
3. Cada actividad tiene «Editar» y «Eliminar». En «Documentos» puedes subir el voucher o el tiquete (PDF, JPG o PNG de hasta 4 MB) y el viajero lo ve en su portal.
4. Pulsa «Generar enlace del portal» y envíalo con los botones de WhatsApp o correo. El enlace dura 24 horas y generar uno nuevo invalida el anterior.
5. Responde los mensajes del viajero desde el chat de la reserva.

![5. Armar el viaje y compartir el portal](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/04-viaje-detalle.png)

## 6. Portal del viajero (desde el celular)

**Para:** Viajero

1. Abre el enlace que te envió la agencia; no necesitas crear cuenta.
2. En «Itinerario» ves cada día del viaje; en «Documentos», tus vouchers; en «Chat», hablas con tu asesor.

![6. Portal del viajero (desde el celular)](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/05-portal-itinerario.png)

## 7. Preguntarle al asistente IA

**Para:** Admin, Gerente, Asesor

1. Toca el botón redondo de la esquina inferior derecha o «Análisis IA» en la barra superior.
2. Pregunta en tus palabras, por ejemplo: «¿Tengo seguimientos vencidos?» o «¿Cómo creo una cotización?». También puedes tocar una de las preguntas sugeridas.
3. El asistente responde con las cifras de tu agencia (un asesor solo ve las suyas) y te deja enlaces a la pantalla indicada.
4. Es de solo lectura: no cambia ni envía datos. Si hace muchas preguntas seguidas, espera un minuto.

![7. Preguntarle al asistente IA](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/12-asistente-ia.png)

## 8. Centro de Agentes

**Para:** Admin, Gerente, Asesor

1. En la barra lateral entra a «Centro de Agentes» para ver los tres agentes de IA, qué reciben, qué entregan y sus reglas de seguridad.
2. El administrador ve además el estado de la IA: proveedor principal, llaves disponibles por agente y proveedores de respaldo (nunca las llaves).

![8. Centro de Agentes](https://raw.githubusercontent.com/Jeronimo0228/travel-OS/main/apps/web/public/manual/13-centro-agentes.png)

## 9. Mantener el catálogo

**Para:** Admin, Gerente

1. En la barra lateral entra a «Catálogo». Verás los hoteles y actividades que usa el cotizador, con su precio por noche o por persona.
2. «Nuevo ítem» agrega un producto; «Editar» cambia nombre, destino, descripción o precio. La descripción ayuda a la IA a elegir.
3. «Archivar» saca un producto de las nuevas cotizaciones sin borrar las que ya lo usan; «Mostrar archivados» y «Restaurar» lo devuelven.
4. «Importar CSV»: descarga la plantilla, llénala en Excel o Google Sheets y súbela. Si una fila tiene error, el sistema dice cuál y no importa nada.

## 10. Invitar a tu equipo y gestionar accesos

**Para:** Admin

1. Entra a «Usuarios». Escribe el correo y el rol (asesor, gerente o administrador) y pulsa «Invitar».
2. La persona recibe el enlace por correo; también puedes copiarlo o enviarlo por WhatsApp. Vence en 7 días y sirve una sola vez.
3. Cambia el rol desde la lista. «Desactivar» impide entrar y cierra de inmediato sus sesiones abiertas; «Reactivar» lo devuelve.
4. Si alguien olvidó su contraseña, pulsa «Enlace de contraseña» y envíaselo (vence en 30 minutos). También puede usar «¿Olvidaste tu contraseña?» en el inicio de sesión.

## 11. Red mayorista

**Para:** Admin, Gerente, Asesor

1. Agencia aliada: en «Red mayorista» → «Mis mayoristas» el administrador acepta la invitación del mayorista.
2. En «Programas disponibles» ves la tarifa neta, tu comisión y los cupos de cada salida. Elige la salida, escribe el viajero y los pasajeros y pulsa «Solicitar cupos».
3. En «Mis reservas» sigues el estado (solicitada, confirmada o cancelada) y puedes cancelar mientras el mayorista no la confirme.
4. Mayorista: el administrador activa «Operar también como mayorista». Luego crea programas con sus salidas y cupos, los publica, invita agencias por su identificador con un porcentaje de comisión y confirma las reservas en «Reservas recibidas».

## 12. Configuración de la agencia

**Para:** Admin, Gerente

1. «Marca blanca»: sube el logo y elige el color principal de tu agencia.
2. «Auditoría» (solo Admin): consulta quién hizo cada cambio, incluidos los accesos al portal.

## Preguntas frecuentes

**¿Necesito instalar algo?** No. Travel OS funciona desde el navegador del computador o del celular. El viajero tampoco instala nada: recibe un enlace.

**¿La IA inventa precios?** No. Solo elige productos del catálogo de tu agencia; los precios y totales los calcula el sistema.

**El cotizador dice que no hay hotel o actividad para el destino.** Tu catálogo no tiene productos para ese destino. Pide al administrador que los agregue.

**El asistente dice «Espera un minuto».** Hiciste más de 20 solicitudes de IA en un minuto. Es un límite de protección; espera y vuelve a intentar.

**El enlace del portal del viajero ya no abre.** Los enlaces duran 24 horas y generar uno nuevo invalida el anterior. Genera otro desde la reserva y envíalo.

**Olvidé la contraseña o me bloqueó el login.** Tras 10 intentos fallidos el ingreso se bloquea 15 minutos. En la pantalla de inicio de sesión toca «¿Olvidaste tu contraseña?» y te llega un enlace que dura 30 minutos; también puedes pedirle al administrador de tu agencia que te genere uno desde «Usuarios».

**¿Cómo entra alguien nuevo de mi equipo?** El administrador lo invita desde «Usuarios»; la persona abre el enlace, escribe su nombre y crea su contraseña.

**¿Qué archivos puedo subir al viaje?** PDF, JPG o PNG de hasta 4 MB. El viajero los ve en su portal.

**¿Quién ve mis prospectos?** El asesor ve los suyos; el gerente y el administrador ven los de toda la agencia. Ninguna otra agencia ve tus datos.

## Soporte

- Correo: contacto@pdpcomunica.com
- WhatsApp: botón «Escríbenos por WhatsApp» en la demo o en la landing
- Horario: lunes a viernes, 8:00 a. m. – 6:00 p. m. (hora de Colombia)
- Seguridad: [SECURITY.md](https://github.com/Jeronimo0228/travel-OS/blob/main/SECURITY.md) · [Política de datos](https://travel-os.pdpcomunica.com/privacidad) · [Términos](https://travel-os.pdpcomunica.com/terminos)
