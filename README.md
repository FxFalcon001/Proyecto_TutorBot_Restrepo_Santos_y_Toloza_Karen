# Proyecto_TutorBot_Restrepo_Santos_y_Toloza_Karen

## TutorBot: Sistema de Asesorías Académicas (n8n + Telegram + Google Sheets)

TutorBot es una solución automatizada desarrollada en n8n que conecta a estudiantes con tutores mediante un motor de asignación. El estudiante interactúa solo desde Telegram: solicita, consulta y cancela asesorías, y el sistema busca un tutor activo de la materia con horario libre, evitando cruces de agenda y dobles reservas. Todo queda registrado en Google Sheets, lo que da trazabilidad completa.

## Arquitectura

- **Interfaz de usuario:** bot de Telegram. Recibe los mensajes del estudiante y responde con menús, propuestas y confirmaciones.
- **Lógica y automatización:** flujos en n8n con nodos de control (If, Switch), procesamiento en JavaScript (Code) y mensajería (Telegram).
- **Base de datos:** libro de Google Sheets `TutorBot_DB`.

Camino de cada mensaje: estudiante en Telegram, n8n, Google Sheets, n8n, respuesta en Telegram.

n8n no recuerda nada entre mensajes: cada mensaje dispara una ejecución nueva. Por eso la hoja `SESSIONS` guarda en qué punto de la conversación va cada usuario, y el flujo decide qué hacer según ese estado.

## Modelo de datos (TutorBot_DB)

| Hoja | Columnas | Uso |
|---|---|---|
| TUTORES | id_tutor, nombre, especialidad_materias, estado | Tutores y si están activos |
| DISPONIBILIDAD | id_dispo, id_tutor, dia_semana, hora_inicio, hora_fin, estado | Horarios por tutor (Libre / Ocupado) |
| TUTORIAS | id_tutoria, id_estudiante, id_tutor, materia, fecha, hora, estado | Registro de cada tutoría |
| SESSIONS | telegram_user, pantalla_actual, paso_actual, datos_parciales | Estado de la conversación de cada usuario |

Acceso al Google Sheets: [REVISAR: pegar aquí el enlace y confirmar que el profesor tiene acceso]

## Flujos implementados

### 1. Solicitar Tutoría (flujo guiado tipo wizard)

Archivo: `tutorbot_workflow.json`

El flujo busca la sesión del usuario en `SESSIONS` (si no existe, la crea y da la bienvenida) y un nodo Switch decide qué hacer según `pantalla_actual/paso_actual`:

| Estado de la sesión | Qué espera el bot | Qué hace |
|---|---|---|
| MENU / INICIO | "1" | Muestra las materias y pasa a SOLICITAR / MATERIA |
| SOLICITAR / MATERIA | Un número del 1 al 5 | Guarda la materia en `datos_parciales`, pide la fecha y pasa a SOLICITAR / FECHA |
| SOLICITAR / FECHA | Fecha AAAA-MM-DD | Valida el formato, calcula el día de la semana, busca tutor y propone horario; pasa a SOLICITAR / CONFIRMAR |
| SOLICITAR / CONFIRMAR | SI o NO | Con SI: registra la tutoría como "Asignada", marca el horario como "Ocupado" y reinicia la sesión. Con NO: cancela la solicitud y reinicia la sesión [REVISAR: confirmar que la rama NO está construida] |

Cualquier estado que no coincida cae en una salida de reserva que reinicia la sesión, para que el bot nunca se quede sin responder.

Reglas del motor de asignación (nodo Code "Buscar tutor"):

- Solo considera tutores con estado **Activo** que tengan la materia pedida en `especialidad_materias`.
- Solo ofrece horarios del **día de la semana** de la fecha pedida con estado **Libre**.
- Normaliza mayúsculas, minúsculas y tildes al comparar, para que `Miércoles`, `miercoles` y `MIERCOLES` coincidan.
- Al confirmar, el horario pasa a **Ocupado**, así otro estudiante ya no lo ve disponible (evita la doble reserva).

### 2. TutorBot - Consultar

Archivo: `workflows/TutorBot_Consultar.json`

Permite al estudiante consultar sus tutorías registradas desde Telegram:

- **Telegram Trigger:** escucha los mensajes entrantes.
- **If:** valida si el mensaje corresponde al comando de consulta.
- **Get row(s) in sheet:** lee los registros de tutorías.
- **Code in JavaScript:** formatea la información para una respuesta clara.
- **Send a text message:** envía el resultado al chat del usuario.

### 3. TutorBot - Cancelar

Archivo: `workflows/TutorBot_Cancelar.json`

Permite validar y procesar la cancelación de una tutoría activa:

- **Telegram Trigger:** recibe el mensaje y el código de la tutoría a cancelar.
- **If:** verifica que el mensaje corresponda a la acción de cancelar.
- **Code in JavaScript:** extrae y normaliza los datos (chat_id, código de tutoría).
- **Get row(s) in sheet:** obtiene las filas desde Google Sheets.
- **Code in JavaScript1 (validar):** verifica que exista una tutoría activa del usuario con ese código y define la acción.
- **If1 cancelar:**
  - Rama true: actualiza el estado de la fila en Google Sheets y avisa al usuario por Telegram.
  - Rama false: informa por Telegram que no se encontró una tutoría activa válida.

### Nota sobre los tres flujos y el bot

Telegram permite un solo webhook activo por bot. Los tres flujos se validaron por separado. Para usarlos al tiempo con un único bot, hay que unirlos en el menú principal (opciones 2 y 3) o usar bots distintos. [REVISAR: indicar cómo se probaron y presentan]

## Cómo ejecutarlo

Requisitos: n8n instalado en local (Node.js), cuenta de Telegram, cuenta de Google y `cloudflared` (túnel).

1. **Crear el bot:** en Telegram, hablar con @BotFather, usar `/newbot` y guardar el token. El token no se sube al repositorio.
2. **Importar el flujo:** en n8n, menú del workflow, **Import**, y elegir `tutorbot_workflow.json`.
3. **Credencial de Telegram:** en n8n, crear una credencial *Telegram API* con el token del bot.
4. **Credencial de Google Sheets:** crear un proyecto en Google Cloud, activar Google Sheets API y Google Drive API, crear un cliente OAuth de tipo aplicación web con la URL de redirección que muestra n8n, y conectar la cuenta (agregándola como usuario de prueba).
5. **Base de datos:** abrir la copia compartida de `TutorBot_DB` y, en cada nodo de Google Sheets, seleccionar el documento y la hoja correspondientes.
6. **Túnel público:** Telegram necesita una URL HTTPS pública para enviar los mensajes a n8n local. Ejecutar `cloudflared tunnel --url http://localhost:5678` y copiar la URL que entrega.
7. **Iniciar n8n con esa URL:** definir la variable `WEBHOOK_URL` con la URL del túnel y arrancar n8n (por ejemplo, `npx n8n`).
8. **Publicar el workflow** y escribirle `hola` al bot en Telegram.

Notas: la URL gratuita del túnel cambia cada vez que se reinicia, y entonces hay que repetir los pasos 6 y 7 y volver a publicar el workflow.

## Estructura del repositorio

```
├── README.md
├── tutorbot_workflow.json        (flujo principal: Solicitar Tutoría)
├── workflows/
│   ├── TutorBot_Consultar.json
│   └── TutorBot_Cancelar.json
└── docs/
    └── capturas/
```

[REVISAR: comparar con las carpetas y archivos reales tras hacer git pull]

## Capturas del flujo

[REVISAR: agregar las imágenes en docs/capturas/ y enlazarlas aquí]

- Conversación completa en Telegram: menú, materia, fecha, propuesta de tutor y confirmación con código.
- Flujo de Solicitar Tutoría en el lienzo de n8n.
- Hoja `TUTORIAS` con una tutoría registrada como "Asignada".
- Hoja `DISPONIBILIDAD` con el horario marcado como "Ocupado".
- Hoja `SESSIONS` con el estado de un usuario.

## Depuración y mejoras realizadas

- **Referencias a nodos inexistentes ("Referenced node doesn't exist"):** se ajustaron las expresiones de los nodos Code para usar los nombres reales de los nodos en el lienzo.
- **Validación de bifurcaciones (If):** se verificó el enrutamiento de las ramas true y false.
- **Bucle en el flujo:** una conexión de retorno hacia el Switch hacía que el flujo se ejecutara decenas de veces y superara el límite de escrituras de Google Sheets. Se eliminó la conexión.
- **Búsqueda de sesión:** se activó "Always Output Data" para que los usuarios nuevos (sin fila en SESSIONS) no detengan el flujo, y se limitó a la primera fila coincidente.
- **Estado inesperado de la sesión:** la salida de reserva del Switch reinicia la sesión en vez de dejar al usuario sin respuesta.
- **Datos heterogéneos:** la búsqueda normaliza tildes y mayúsculas, porque los días y estados en las hojas no estaban escritos de forma uniforme.
- **Límites de Google Sheets:** los nodos de lectura usan "Execute Once" para no repetir la lectura por cada elemento.
- **Pruebas de ejecución:** se verificó el paso de ítems entre nodos, la lectura y escritura en Google Sheets y el envío de mensajes por Telegram, incluyendo el caso de un tutor inactivo con horario libre, que el bot no ofrece.

## Uso de inteligencia artificial

Se usó Claude (Anthropic) como asistente de aprendizaje y revisión:

- Explicaciones paso a paso de la arquitectura de n8n, Telegram y Google Sheets.
- Guía para configurar las credenciales de Telegram y de Google (OAuth) y el túnel con cloudflared.
- Fragmentos de código JavaScript para los nodos Code (validar la fecha, buscar tutor, procesar la confirmación), que Sergio adaptó, probó y depuró en n8n.
- Ayuda para interpretar mensajes de error y revisar la configuración de los nodos.

Los flujos fueron construidos, conectados y probados por los integrantes en su propio n8n.

[REVISAR: Karen, ajusta o agrega aquí cómo usaste IA en tus flujos. Esta sección debe describir lo que realmente pasó.]

## Estado y pendientes

Implementado: solicitud de tutoría de punta a punta, consulta y cancelación, control de estados, validación de disponibilidad y trazabilidad en Google Sheets.

Pendiente: notificación al tutor (la hoja TUTORES aún no guarda su usuario de Telegram), recordatorios automáticos de las citas y reporte automático para la coordinación. [REVISAR: ajustar según lo que quede terminado]

## Update: Examen 1 – Reporte de Tutorías por Materia

**Objetivo:** que la coordinación académica vea cuántas tutorías de la semana hay por materia, sin revisar registros uno por uno.

**Cómo funciona (se agregaron 6 nodos al flujo principal, sin modificar el wizard existente):**
1. `¿Es comando de coordinación?` (If): justo después del Telegram Trigger. Si el mensaje es `/coordinacion` o `/reporte` sigue por la rama nueva; si no, continúa por el flujo de siempre.
2. `¿Es coordinador?` (If): compara el chat id de Telegram con el del coordinador. Si no coincide, el nodo `No autorizado` responde "Acceso restringido".
3. `Get TUTORIAS` (Google Sheets): lee la hoja TUTORIAS (Always Output Data y Execute Once).
4. `Reporte por materia` (Code): calcula el lunes y el domingo de la semana actual en hora de Colombia, filtra las tutorías de esa semana, excluye las Canceladas, agrupa por materia con un contador (normalizando tildes y mayúsculas) y arma el mensaje con el formato pedido. Si el comando es `/coordinacion`, devuelve el menú.
5. `Enviar reporte` (Telegram): envía el resultado al coordinador.

**Decisiones:**
- Se cuentan las tutorías en estado Asignada, Confirmada o Finalizada; las Canceladas no se consideran realizadas.
- Se usan las materias reales del bot (Matemáticas, Física, Programación, Bases de Datos, Inglés) con un emoji por materia; Química no existe en este sistema.
- El coordinador se identifica por su chat id, definido en el nodo If.

**Pruebas:** se agregaron registros de prueba en TUTORIAS, incluyendo uno cancelado y uno de otra semana, para verificar el filtro. Capturas en `docs/capturas/examen1_*.png`.

**Limitaciones:** el id del coordinador está fijo en el flujo (mejora: guardarlo en una hoja de configuración); el comando `/coordinacion` también lee la hoja aunque no la necesite.

**Uso de IA:** se usó Claude como guía paso a paso para diseñar la rama, escribir el código del nodo Code y depurar errores (credencial de Google, conexiones de los If). La integración, las pruebas y la corrección se hicieron en mi propio n8n.

## Integrantes

- Sergio Restrepo Santos
- Karen Toloza
