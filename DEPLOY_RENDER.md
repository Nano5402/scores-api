# Despliegue y migración a Render

El Blueprint `render.yaml` crea dos servicios en la misma región: `scores-api`
(público) y `scores-mysql` (privado, con un disco persistente de 10 GB).

## Primera publicación

1. En Render, cree un **Blueprint** desde la rama `chore/migrate-render` del
   repositorio `scores-api`.
2. Antes del primer despliegue de la API, defina `FRONTEND_URL`, `MAIL_USER` y
   `MAIL_PASS` en el panel de Render. Render genera los secretos de JWT y
   MySQL; no los sustituya por valores del archivo local `.env`.
3. Espere a que `scores-mysql` esté disponible y restaure el respaldo de
   Railway antes de validar la API.

## Traslado de datos desde Railway

1. Congele las escrituras de la aplicación y exporte la base actual desde
   Railway. Ejemplo con un cliente MySQL local:

   ```bash
   mysqldump --single-transaction --routines --triggers -h <railway-host> -P <railway-port> -u <railway-user> -p scoresapp > scoresapp.sql
   ```

2. Importe `scoresapp.sql` conectándose al servicio privado `scores-mysql`
   desde el Shell de Render o desde un servicio temporal dentro de la misma
   red privada. No exponga MySQL al internet público solo para la importación.
3. Compruebe el conteo de las tablas principales y pruebe la API en
   `/api/health` y el inicio de sesión antes de cambiar el frontend.

## Frontend

1. Cree un segundo Blueprint desde la rama `chore/migrate-render` del
   repositorio `scores-app`.
2. Defina `VITE_API_URL` con el valor
   `https://<subdominio-de-scores-api>.onrender.com/api`. Esta variable se
   incorpora en el build de Vite, por lo que se requiere un nuevo deploy al
   modificarla.
3. Copie la URL pública final en `FRONTEND_URL` de `scores-api` y haga un
   redeploy de la API para actualizar CORS.

No elimine Railway hasta validar registro, login, recuperación de contraseña,
lecturas y escrituras administrativas con Render.
