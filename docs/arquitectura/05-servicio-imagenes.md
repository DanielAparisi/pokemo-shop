# 05 · Servicio de Imágenes

## Responsabilidad

Recibir, validar, procesar y servir las fotos de tus cartas. El núcleo solo guarda referencias: el `imageId` y las URLs.

**Le pertenece:**
- El bucket de S3, con los originales en `originals/` y las procesadas en `processed/`. Son prefijos distintos para que procesar una imagen no dispare otro procesado en bucle.
- Los metadatos de cada imagen.
- La distribución de CloudFront.

## API directa (la llama el núcleo cuando subes fotos desde el admin)

| Operación | Recibe | Devuelve |
|---|---|---|
| Pedir permiso de subida | A quién pertenece (ejemplar o producto sellado, con su id), tipo de imagen (anverso, reverso, detalle), formato | `imageId` y una URL firmada de subida que caduca en 1 minuto y limita tamaño y formato |

## Flujo

1. El navegador sube la foto **directamente a S3** con la URL firmada. La foto no pasa por tu servidor.
2. S3 avisa por EventBridge y una Lambda procesa la imagen:
   - Comprueba que es una imagen de verdad (por su contenido, no por la extensión) y que respeta los límites.
   - Elimina los metadatos EXIF, que pueden incluir la ubicación de tu casa.
   - Genera las variantes en WebP/AVIF:
     - miniatura (~200 px)
     - ficha (~600 px)
     - zoom (~1200 px). Importa en cartas sueltas, porque el comprador quiere ver el estado de bordes y esquinas.
   - Las guarda en `processed/` y marca la imagen como lista.
3. Publica `ImagenProcesada` con las URLs de CloudFront, o `ImagenRechazada` con el motivo.

## Eventos

- **Escucha:** `EjemplarEliminado`, `ProductoEliminado`. Borra las fotos asociadas.
- **Publica:** `ImagenProcesada`, `ImagenRechazada`.

## Datos (DynamoDB)

| Campo | Contenido |
|---|---|
| id de imagen | Identificador único |
| A quién pertenece | Tipo (ejemplar o producto) e id |
| Tipo | Anverso, reverso o detalle |
| Estado | Pendiente, lista o rechazada |
| Variantes | URLs de cada tamaño |
| Fechas | Creación y procesado |

## Limpieza automática

Reglas de ciclo de vida de S3:
- borrar a las 24 horas los originales que nunca llegaron a procesarse o asociarse
- abortar las subidas incompletas

## Lo que puede fallar

| Situación | Cómo se resuelve |
|---|---|
| Imagen corrupta o formato no permitido | `ImagenRechazada`; el admin lo ve y la vuelve a subir |
| La Lambda falla | Reintentos y después la DLQ, con una alarma |
| sharp no funciona al desplegar | Debe estar compilado para la arquitectura de Lambda (ARM64). Es el fallo de despliegue más típico. |

## Recursos AWS

- API Gateway
- 2 o 3 Lambdas: permiso de subida, procesado, borrado
- S3
- CloudFront con acceso privado al bucket (OAC)
- DynamoDB
- SQS con DLQ

## Extra opcional

Amazon Rekognition para detectar el texto de la carta en la foto y sugerir automáticamente cuál es. No es necesario, porque las fotos solo las subes tú.

## Skills útiles

`aws-s3-storage`, `aws-lambda`.
