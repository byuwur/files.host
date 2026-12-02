# API v1 de files.host

Envía las llamadas a la API al origen configurado para la aplicación. La URL pública que recibes apunta a otro origen, sin cookies del personal. Las operaciones de la API usan POST y devuelven un estado HTTP y un objeto JSON con status, error, message, code, request_id y data. Guarda los secretos en cabeceras o cuerpos privados. Evita registrar peticiones completas y comprobantes.

## Preparar una subida

Genera aleatoriamente una capacidad privada owner de 32 bytes, un identificador de operación de 16 bytes y un secreto de eliminación independiente de 32 bytes. Representa los identificadores y las huellas en hexadecimal en minúsculas. verifier es la huella SHA-256 de los **32 bytes originales** del secreto. sha256 es la huella de todos los bytes del archivo, incluidos BOM y archivos vacíos. El servidor recibe el verificador durante la subida. Conserva el secreto en memoria hasta entregar el comprobante a la persona usuaria.

| Ruta bajo /api/v1 | Petición | Respuesta correcta |
| --- | --- | --- |
| /access | JSON `{}`. El código compartido como bearer es opcional para verificarlo. | `stage,state,max_bytes,remaining_bytes,remaining_files` por IP pública |
| /grants | JSON con `owner,operation,filename,size,sha256,verifier`. En beta cerrada envía el código compartido como bearer. En beta abierta omite la autorización. Un servidor aprobado usa su clave como bearer y añade `beta_code` al JSON durante la beta cerrada. | `grant,operation,remaining_bytes,max_bytes` |
| /upload | Grant en Authorization: Bearer. Multipart con exactamente dos partes, `operation` y `file`. Una petición por archivo. | `id,url,filename,size,sha256,type,created_at,expires_at,hard_expires_at,tier` |
| /result | Grant en Authorization: Bearer. JSON con `operation`. | El resultado publicado |
| /delete | JSON con `id,secret`. El secreto se presenta como 64 dígitos hexadecimales en minúsculas. | Acuse genérico |
| /report | JSON con `id,reason,details`; opcionalmente `contact,urgent`. | Referencia privada |

El permiso de subida dura cinco minutos. El intervalo de consulta del resultado dura 24 horas desde la creación de la operación. Un permiso caducado solo puede consultar un resultado ya publicado dentro de ese intervalo. La aplicación y la credencial emisora deben seguir habilitadas.

Si cancelas la petición o pierdes la respuesta, conserva el secreto, el identificador y el grant. Consulta /result. Un resultado pendiente permite que una petición en curso todavía termine. Si necesitas reintentar, usa exactamente el mismo identificador, nombre, tamaño, huella, verificador y emisor autorizado. Un manifiesto distinto con el mismo identificador produce un conflicto. Copia por separado la URL pública y el comprobante privado de eliminación. La pérdida del secreto impide recuperarlo desde el servidor.

Los estados 400, 401, 403, 404, 409, 413 y 429 corresponden a datos inválidos, credenciales inválidas, origen denegado, recurso no disponible, conflicto, tamaño excesivo y límite de solicitudes o cuota. Respeta Retry-After. Un error 5xx o un tiempo de espera agotado durante la subida pueden dejar un resultado pendiente. Las cargas públicas admiten cualquier origen sin cookies, incluido null. Los permisos de aplicaciones aprobadas respetan sus orígenes configurados. Una pausa operativa devuelve 503. Los endpoints del personal requieren el mismo origen y protección CSRF.

## Clientes e integración

Configura FILES_HOST_ORIGIN y, en beta cerrada, FILES_HOST_BETA_CODE. Ejecuta `php examples/upload.php ./ejemplo.txt > comprobante-privado.json` con permisos privados. FILES_HOST_APP_KEY es exclusivo de un servidor aprobado.

Desde stream.HTML o stream.FGC/Wails importa `examples/public-client.mjs`. Usa una URL HTTPS absoluta, incluso en copias descargadas. Consulta la etapa y el saldo con `allowance(appOrigin)`, prepara el archivo con `prepareUpload(file)`, obtén el permiso con `issueGrant(appOrigin, prepared, codigo)` y sube con `upload(appOrigin, file, prepared, grant)`. En beta abierta omite el código. Ante una respuesta ambigua llama a `reconcile(appOrigin, prepared, grant)`. Conserva owner y el secreto en memoria. Si file:// está restringido, abre el cliente en localhost.

Para continuar en la interfaz de files.host, la persona usuaria puede exportar deliberadamente un archivo JSON privado con `grant,operation,filename,size,sha256,verifier,secret`. Debe importarlo mediante el control para usar un permiso de una aplicación aprobada y seleccionar el archivo correspondiente. Este JSON permite subir el archivo y posteriormente eliminarlo. Guárdalo con los mismos cuidados que un comprobante de eliminación.

Cada IP pública comparte 32 MiB en 24 horas entre todas las aplicaciones. Solo un proxy configurado en TRUSTED_PROXIES puede transmitir la IP verificada mediante X-Real-IP. En otro caso se usa la IP de la conexión. El cliente debe consumir el permiso desde la misma IP. Una IP compartida o un nombre de aplicación no acredita la propiedad de la operación.

## Descarga y conservación

Usa GET o HEAD en la URL devuelta. Las lecturas externas correctas, un rango de bytes válido (206) y la revalidación con ETag (304) renuevan la inactividad hasta el límite absoluto. OPTIONS, los rangos inválidos, los errores y las vistas privadas del personal quedan excluidos. La política predeterminada aplica siete días de inactividad, con un máximo absoluto de 30 días para cargas públicas y hasta 360 días por aplicación aprobada. Una imagen visible en OBS puede no volver a solicitarse. Conserva los originales.
