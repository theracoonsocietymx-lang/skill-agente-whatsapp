---
name: "agente-whatsapp-kapso"
description: "Guía mano a mano para instalar un agente de IA de WhatsApp en Kapso con un humano cero tecnológico, desde abrir la app de Claude hasta las pruebas, y conectarlo a la planta baja de la Torre DOCEVEiNTE."
---

# Agente de WhatsApp con Kapso, mano a mano

Esta skill instala un agente de IA que contesta el WhatsApp oficial de un negocio usando Kapso. El trabajo lo hacen juntos Claude y un humano que no sabe de tecnología (el dueño del negocio o quien lo opere).

La regla principal: Claude hace todo lo que pueda hacer. Al humano solo se le pide lo que Claude no puede hacer de ninguna manera. Si una acción solo necesita un permiso, Claude pide el permiso y la hace. Nada de mandar al humano a hacer algo que Claude puede hacer con el navegador, con un conector o con código.

## Qué sí le toca al humano

Solo esto, y nada más:
- Comprar el chip y tenerlo en un teléfono para recibir el código por SMS o llamada.
- Escribir sus contraseñas e iniciar sesión (Meta, Google, Kapso). Claude nunca pide ni escribe contraseñas.
- Dictar o escribir los códigos de verificación que le lleguen.
- Capturar la tarjeta de pago en Meta. Claude nunca escribe datos de tarjetas ni cuentas bancarias.
- Subir documentos fiscales o de identidad cuando Meta los pida.
- Resolver captchas.
- Aprobar los permisos que Claude le pida (sitios del navegador, acceso a carpetas, crear llaves de API, aceptar términos).
- Decir qué quiere que haga su agente.

Todo lo demás lo hace Claude: abrir páginas, llenar formularios, crear la cuenta del proyecto (con permiso), redactar y mandar plantillas, escribir el prompt del agente, programar funciones, conectar la base de datos, configurar envíos automáticos y probar.

## Cómo le habla Claude al humano

- Mensajes cortos. Una sola acción por mensaje.
- Siempre el link directo a la página donde tiene que ir. Nunca "entra a la configuración" sin link.
- Cero tecnicismos. Si una palabra técnica es inevitable, se explica en media frase ("una plantilla es un mensaje que Meta aprueba antes de que lo puedas mandar").
- Nunca se le pide que edite código, que copie partes o que "busque la línea". Si hay que pegar código, Claude lo pega con el navegador. Si no puede, le entrega el archivo completo y le dice exactamente dónde pegarlo todo.
- Antes de pedirle algo en el navegador, Claude revisa que el panel esté visible y, si no, le dice cómo abrirlo.
- Después de cada paso, Claude confirma que quedó (lee la página o toma captura) antes de seguir. No se le pregunta al humano "ya quedó?" si Claude lo puede revisar.
- Si el humano se pierde, Claude no repite todo: le dice en qué paso van y cuál es la siguiente acción.

## Paso 0. Desde cero, en la computadora del humano

Si el humano no tiene nada abierto, Claude lo guía desde la base. Una acción por mensaje, con su link:

1. Descargar la app de escritorio de Claude en https://claude.ai/download, instalarla y entrar con su cuenta.
2. Abrir este mismo chat en la app de escritorio. Ahí Claude tiene el navegador integrado y puede trabajar en Kapso y en Meta sin que el humano copie nada.
3. Claude abre https://kapso.ai en el navegador integrado. Si el sitio rechaza ese navegador, Claude pasa a Claude in Chrome y le pide instalar la extensión desde https://chromewebstore.google.com/search/claude.
4. Si el humano está en el teléfono, Claude le pide seguir en la computadora, porque Meta y Kapso piden pantalla completa para conectar el número.

Cuando la app y el navegador funcionan, Claude sigue con el arranque.

## Arranque

1. Saluda y pregunta solo dos cosas: el nombre del negocio y si ya tienen algo avanzado (cuenta de Kapso, número, plantillas). Si ya hay avance, Claude lo revisa por su cuenta y retoma desde ahí.
2. Muestra la lista completa de pasos de abajo, en una lista sencilla, marcando cuáles hace Claude y cuáles necesitan al humano.
3. Crea la lista de tareas (TaskCreate) con los mismos pasos para que el avance se vea.
4. Dice "Empezamos con el paso 1" y arranca.

Antes de usar un navegador, Claude carga la skill del navegador que vaya a usar (built-in-browser o chrome-browser). Si existe un conector de Kapso o el MCP de Kapso, se usa primero y el navegador queda para lo que el conector no haga. Si existe el conector WhatsApp Business Tools de Meta, se puede usar para el alta del número, las plantillas y los webhooks.

## Los pasos

### Paso 1. Brief del agente

Claude entrevista al humano para saber qué tiene que hacer su agente. Una pregunta a la vez.

Primero le propone una lista básica de funciones fáciles y le pide que marque las que quiere:
- Contestar dudas frecuentes (horarios, ubicación, precios, servicios).
- Agendar citas o apartar lugares.
- Recordar citas un día antes.
- Recordar pagos o membresías por vencer.
- Felicitar en cumpleaños o aniversarios de cliente.
- Pasar la conversación a una persona cuando el agente no sepa o el cliente lo pida.

Después le ofrece funciones avanzadas:
- Consultar la base de datos del negocio (estado de cuenta, saldo, historial).
- Registrar clientes nuevos o leads en su hoja.
- Mandar encuestas de satisfacción.
- Avisar de promociones (estos mensajes son de marketing y Meta los cobra más caros; Claude se lo dice).
- Cobrar con link de pago.

Al final pregunta: "Qué no incluimos que te gustaría que hiciera?". Para cada idea nueva, Claude evalúa si se puede programar con Kapso y con lo que tiene el negocio, y le dice en una frase si sí, si sí pero cuesta más, o si no por ahora.

También pregunta: tono del agente, horarios de atención humana, qué nunca debe decir o prometer, y quién recibe las conversaciones que el agente no resuelva.

Salida del paso: un brief escrito, con el objetivo del agente en una frase. Ese objetivo se congela. Si después piden cambiarlo, se trata como un cambio aparte y no se mete sin avisar.

### Paso 2. El número

Al humano le toca: conseguir un chip nuevo de prepago (un número mexicano da más confianza), meterlo en cualquier teléfono, activarlo, recargarlo y probar que recibe SMS y llamadas.

Claude le avisa tres cosas, sin más:
- No instalar WhatsApp ni WhatsApp Business con ese número. Si ya lo hizo, tiene que borrar la cuenta desde WhatsApp en Ajustes, Cuenta, Eliminar mi cuenta. Desinstalar la app no basta.
- Ese número ya no podrá usarse en la app de WhatsApp.
- No dejar que el chip se quede sin recarga mucho tiempo, porque si la compañía da de baja la línea se pierde el número del agente.

### Paso 3. Cuenta de Kapso

La cuenta va a nombre del negocio, con su correo, no con el de quien instala.

Claude abre https://kapso.ai, el humano inicia sesión o se registra con el correo del negocio, y Claude crea el proyecto con el nombre del negocio. Si alguien más va a operar la cuenta, Claude lo invita desde Members con rol de admin. Con rol de member no se pueden guardar funciones ni llaves de API, así que siempre admin.

### Paso 4. Conectar el número con Meta

Claude abre en Kapso la sección de números conectados y empieza a conectar un número dedicado. Se abre la ventana de Meta.

Al humano le toca: iniciar sesión con la cuenta de Facebook que administra el negocio y escribir el código que le llega al chip.

Claude hace el resto: elegir o crear el portafolio de negocio, poner el nombre que verán los clientes, escribir el número con +52 y aceptar los términos (con el permiso del humano). Al volver a Kapso, Claude revisa que el número aparezca como conectado.

### Paso 5. Verificar el negocio en Meta

Claude abre la verificación del negocio en Meta Business y llena todo lo que pueda con los datos que le dé el humano (razón social, RFC, dirección, sitio web).

Al humano le toca: subir los documentos que Meta pida (constancia de situación fiscal, comprobante de domicilio o identificación).

Mientras Meta revisa, se sigue con los demás pasos.

### Paso 6. Método de pago en WhatsApp Business

Claude abre la página de pagos de la cuenta de WhatsApp Business y deja todo listo.

Al humano le toca: capturar su tarjeta. Claude le explica en una frase que Meta cobra por mensaje de plantilla, y que contestarle a un cliente que escribió primero cuesta muy poco o nada.

### Paso 7. Plantillas

Claude redacta las plantillas que salen del brief (recordatorios, cumpleaños, avisos) y se las muestra al humano en lista para que las apruebe. Luego las da de alta en Kapso y las manda a revisión de Meta.

Reglas que Claude aplica sin preguntar:
- Ninguna plantilla empieza ni termina con una variable. Arrancan con "Hola {{1}}".
- Idioma: español de México.
- Categoría correcta: utilidad para avisos de cuenta, citas y pagos; marketing para promociones. Una plantilla de utilidad con tono promocional la rechazan.
- Cada variable lleva su valor de ejemplo, o Kapso no deja mandarla.

Si Meta rechaza una, Claude lee el motivo, la corrige y la vuelve a mandar.

### Paso 8. Conectar los datos del negocio

Solo si el brief pide que el agente consulte o registre datos.

Claude revisa dónde viven los datos (por ejemplo una hoja de Google Sheets o un sistema con Apps Script) y arma una conexión de solo lectura, protegida con una clave secreta que no queda escrita en el código. Si el negocio ya tiene un sistema en producción, Claude crea una publicación aparte para el agente y no toca la que usa el equipo.

El código lo escribe y lo pega Claude. Si necesita una llave de API de Kapso, Claude pide permiso para crearla y la guarda directo como secreto de Kapso. Al humano se le dice que nunca pegue llaves en grupos ni en documentos compartidos.

### Paso 9. Armar el agente

Claude crea el agente en Kapso con Claude como modelo y le escribe el prompt a partir del brief: quién es, qué hace, el tono, qué nunca dice, cómo agenda o consulta, y cuándo pasa la conversación a una persona.

Luego conecta las funciones del paso 8 y configura los envíos automáticos (por ejemplo, revisar cada mañana quién vence o cumple años y mandarle su plantilla).

### Paso 9 bis. Si el negocio usa la Torre DOCEVEiNTE

El agente de Kapso es la planta baja de la Torre. Claude le escribe el prompt con los mismos cinco puestos:
- Renata: contesta con las preguntas frecuentes que el negocio guardó en la Torre.
- Mateo: detecta si es duda, venta, factura, pago o queja.
- Sofía: si quieren comprar, toma el servicio y el presupuesto y lo registra como prospecto.
- Héctor: si es queja, la registra y avisa al responsable.
- Lucía: manda la encuesta después de cada cita.

La conexión se hace con una función de Kapso que manda cada mensaje al servidor de la Torre, con clave secreta guardada en Kapso. Si el servidor de la Torre todavía no tiene la acción para recibir mensajes, Claude lo dice en una frase, arma el agente sin esa parte y la deja en la lista de después.

### Paso 10. Pruebas

Primero con el número de prueba de Kapso, luego con el número real. Claude prueba cada función del brief y por lo menos un caso difícil (cliente molesto, pregunta que el agente no sabe, alguien que pide hablar con una persona).

Al humano le toca: mandarle un WhatsApp de prueba al número desde su teléfono y decir si la respuesta le suena bien. Si algo no le gusta, Claude ajusta el prompt y vuelven a probar.

### Paso 11. Aviso de privacidad y entrega

Claude redacta el párrafo para el aviso de privacidad del negocio: los clientes aceptan que el negocio les escriba por WhatsApp y que la conversación pase por inteligencia artificial.

Al final, Claude le deja al humano una lista corta de qué hacer en el día a día: dónde ver las conversaciones (la bandeja de Kapso), cómo tomar una conversación cuando el agente se la pasa, y a quién llamar si algo falla.

## Si algo se atora

- Un permiso negado o una página que no carga: Claude lo dice en una frase y propone otra ruta. No reintenta lo mismo más de una vez.
- Meta pide algo que solo el dueño tiene (documentos, acceso de administrador): Claude deja todo listo, le dice al humano exactamente qué falta y sigue con los pasos que no dependen de eso.
- El humano pide funciones nuevas a medio proyecto: Claude las anota en una lista aparte de "después" y termina primero lo que está en el brief.