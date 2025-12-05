# Wiki de Errores Firebase y Metered (SIGEM)

Este documento resume errores frecuentes relacionados con **Firebase** y **Metered/TURN/WebRTC** en SIGEM, cómo detectarlos y posibles soluciones, con referencias a archivos y código del proyecto.

## Contexto del Proyecto

- Configuración Firebase: `src/utils/firebaseConfig.js`
- P2P/WebRTC y signaling: `src/p2p/PeerContext.jsx`
- Gestión de ICE/TURN (Metered): `src/p2p/hooks/useIceServerManager.js`
- Variables de entorno (producción): `.env.production` (local, NO commitear) y **GitHub Secrets** (`Settings → Secrets and variables → Actions`)
- Deploy: `.github/workflows/deploy.yml`

---

## 1. Errores Comunes de Firebase

### 1.1 Credenciales inválidas o mal seteadas

**Síntomas**

- En consola del navegador:
  - `FirebaseError: Firebase: Error (auth/invalid-api-key).`
  - `FirebaseError: Firebase: No Firebase App '[DEFAULT]' has been created - call initializeApp() first.`
  - `FirebaseError: Permission denied` al leer/escribir en Realtime Database.
- La app no carga datos o se queda en estados de carga indefinidos.

**Dónde mirar**

- Archivo: `src/utils/firebaseConfig.js`  
  Verificar que se usen exactamente estas env vars:

  ```js
  import { initializeApp } from "firebase/app";
  import { getDatabase } from "firebase/database";

  const firebaseConfig = {
    apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
    authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
    databaseURL: import.meta.env.VITE_FIREBASE_DATABASE_URL,
    projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
    storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
    messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
    appId: import.meta.env.VITE_FIREBASE_APP_ID,
  };

  const app = initializeApp(firebaseConfig);
  export const db = getDatabase(app);
  ```

- Variables en:
  - `.env.local` (desarrollo)
  - `.env.production` (referencia)
  - Secrets de GitHub (producción)

**Causas típicas**

- Variables con espacios extra, por ejemplo:

  ```dotenv
  VITE_FIREBASE_AUTH_DOMAIN= watchtask-35eb1.firebaseapp.com   # espacio inicial
  ```

- Nombre de secret en GitHub distinto a la variable usada en código.
- Copiado incompleto de valores desde Firebase Console.

**Soluciones**

- Quitar espacios alrededor del `=` y en los valores de `.env.local` y `.env.production`.
- Asegurar que los secrets del repo (`VITE_FIREBASE_*`) coinciden en nombre y valor con `.env.production`.
- Redeploy (`git push main`) para que GitHub Actions vuelva a construir.

---

### 1.2 URL de Realtime Database incorrecta

**Síntomas**

- Consola navegador:
  - `FirebaseError: [DEFAULT]: Firebase: Error (database/invalid-url).`
- No se ven cambios sincronizados entre peers.

**Dónde mirar**

- Archivo: `src/utils/firebaseConfig.js`  
  Campo `databaseURL`.
- `.env.*`:
  - `VITE_FIREBASE_DATABASE_URL=https://watchtask-423c3-default-rtdb.firebaseio.com/`

**Causas**

- Usar URL de otro proyecto Firebase.
- Falta del `/` final o del protocolo `https://`.

**Soluciones**

- Copiar la URL exacta desde Firebase Console → Realtime Database → Data.
- Actualizar `.env.local`, `.env.production` y secrets en GitHub.

---

### 1.3 Reglas de seguridad demasiado estrictas

**Síntomas**

- `FirebaseError: Permission denied` al intentar leer/escribir.
- Peers no se sincronizan aunque las credenciales parezcan correctas.

**Dónde mirar**

- Firebase Console → Realtime Database → Rules.
- Código que accede a la DB:
  - `src/p2p/PeerContext.jsx` (lectura/escritura de snapshots y signaling).
  - Cualquier otro módulo que use `db`.

**Soluciones**

- Para desarrollo, usar reglas más permisivas TEMPORALMENTE (ver docs de Firebase).
- En producción, adaptar las reglas a los paths y a la autenticación que use `PeerContext`.

---

### 1.4 Falta de variables Firebase en el build de GitHub Actions

**Síntomas**

- Build en `Actions` falla o genera una app que no inicializa Firebase.
- En el log de `npm run build` se ven referencias a env vars vacías.

**Dónde mirar**

- Archivo: `.github/workflows/deploy.yml`:

  ```yaml
  env:
    VITE_FIREBASE_API_KEY: ${{ secrets.VITE_FIREBASE_API_KEY }}
    VITE_FIREBASE_AUTH_DOMAIN: ${{ secrets.VITE_FIREBASE_AUTH_DOMAIN }}
    VITE_FIREBASE_DATABASE_URL: ${{ secrets.VITE_FIREBASE_DATABASE_URL }}
    VITE_FIREBASE_PROJECT_ID: ${{ secrets.VITE_FIREBASE_PROJECT_ID }}
    VITE_FIREBASE_STORAGE_BUCKET: ${{ secrets.VITE_FIREBASE_STORAGE_BUCKET }}
    VITE_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.VITE_FIREBASE_MESSAGING_SENDER_ID }}
    VITE_FIREBASE_APP_ID: ${{ secrets.VITE_FIREBASE_APP_ID }}
  ```

**Soluciones**

- Agregar todas las claves Firebase a `env:` usando `secrets.*`.
- Crear/actualizar esos secrets en GitHub (`Settings → Secrets and variables → Actions`).

---

## 2. Errores Comunes de Metered / TURN / WebRTC

### 2.1 TURN credentials inválidas o expiradas

**Síntomas**

- En consola:

  - `Failed to access ICE server`
  - Errores 401/403 al consultar el endpoint de Metered.
  - Peers no logran conectar en redes NAT estrictas (solo funciona en la misma LAN o redes abiertas).

**Dónde mirar**

- `.env.production` (y secrets):

  ```dotenv
  VITE_TURN_CREDENTIALS_URL=https://yisr.metered.live/api/v1/turn/credentials
  VITE_TURN_API_KEY=...
  VITE_TURN_USERNAME=...
  VITE_TURN_CREDENTIAL=...
  ```

- Archivo: `src/p2p/hooks/useIceServerManager.js`  
  (Lógica donde se construyen los `iceServers` para `RTCPeerConnection`.)

**Causas**

- API key o credenciales revocadas o mal copiadas.
- Uso de credenciales estáticas que ya expiraron, cuando Metered espera credenciales dinámicas por REST.

**Cómo detectarlo**

- DevTools → pestaña `Network` → filtrar por `metered` o `turn`.
- Ver códigos de estado (401, 403).
- Agregar logs en `useIceServerManager.js` para ver exactamente qué `iceServers` se están usando.

**Soluciones**

- Revisar en Metered Dashboard:
  - Que la API key y credenciales estén activas.
  - Regenerar credenciales si es necesario.
- Actualizar `.env.production` y secrets del repo con los valores nuevos.
- Considerar usar el endpoint `VITE_TURN_CREDENTIALS_URL` para obtener credenciales dinámicas (`fetch`) y no hard-codearlas.

---

### 2.2 `iceServers` mal inicializados o vacíos

**Síntomas**

- No hay errores claros de Firebase, pero los peers nunca llegan a estado `connected`.
- En el panel de debug (`src/p2p/PeerDebugPanel.jsx`) se ven intentos de conexión repetidos.

**Dónde mirar**

- `src/p2p/hooks/useIceServerManager.js`:
  - Ver cómo se construye el array `iceServers`.
- `src/p2p/PeerContext.jsx`:
  - Creación de `RTCPeerConnection({ iceServers })`.

**Causas**

- Errores silenciosos en `useIceServerManager` (por ejemplo, un `fetch` que falla y deja `iceServers` en `[]`).
- No hay fallback a STUN si el TURN de Metered falla.

**Soluciones**

- Agregar logs de debug, por ejemplo:

  ```js
  console.log("ICE servers configurados:", iceServers);
  ```

  o usar el logger `dlog` si existe.

- Asegurarse de que siempre haya al menos un servidor STUN de respaldo, por ejemplo en `useIceServerManager.js`:

  ```js
  const fallbackStun = { urls: "stun:stun.l.google.com:19302" };
  const iceServers = fetchedTurnServers.length
    ? [...fetchedTurnServers, fallbackStun]
    : [fallbackStun];
  ```

---

### 2.3 Variables TURN ausentes en producción

**Síntomas**

- En local (con `.env.local`) la conexión P2P funciona.
- En GitHub Pages, los peers no logran conectarse vía WebRTC.
- Los logs muestran que solo se usan servidores STUN por defecto, sin TURN.

**Dónde mirar**

- `.github/workflows/deploy.yml`, bloque `env:`:

  ```yaml
  env:
    VITE_TURN_CREDENTIALS_URL: ${{ secrets.VITE_TURN_CREDENTIALS_URL }}
    VITE_TURN_API_KEY: ${{ secrets.VITE_TURN_API_KEY }}
    VITE_TURN_USERNAME: ${{ secrets.VITE_TURN_USERNAME }}
    VITE_TURN_CREDENTIAL: ${{ secrets.VITE_TURN_CREDENTIAL }}
  ```

**Soluciones**

- Añadir todas las variables `VITE_TURN_*` al `env:` del job `build`.
- Crear los secrets correspondientes en GitHub con valores copiados de `.env.production`.
- Redeploy.

---

### 2.4 Problemas de CORS u origen no autorizado en Metered

**Síntomas**

- Peticiones a `https://...metered.live/api/v1/turn/credentials` retornan 403 o CORS error.
- En la consola se ven mensajes sobre CORS y `Access-Control-Allow-Origin`.

**Dónde mirar**

- DevTools → pestaña `Network` → seleccionar la request al endpoint de Metered.
- Configuración de orígenes permitidos en el panel de Metered.

**Soluciones**

- Asegurarse de que la URL pública de SIGEM esté permitida:
  - `https://mantcor.github.io`
  - `https://mantcor.github.io/SIGEM/`
- Confirmar que se use siempre HTTPS.

---

## 3. Diagnóstico Rápido Paso a Paso

1. **Firebase**
   - Abrir la app (local o GitHub Pages).
   - DevTools → Consola:
     - Buscar `FirebaseError`.
   - Ver `src/utils/firebaseConfig.js` y comparar con las vars de `.env` y GitHub Secrets.

2. **Metered / WebRTC**
   - DevTools → Consola:
     - Buscar errores de `ICE` o `RTCPeerConnection`.
   - DevTools → Network:
     - Filtrar por `metered` o `turn`.
     - Revisar códigos de respuesta y CORS.
   - Revisar `src/p2p/hooks/useIceServerManager.js` y `src/p2p/PeerContext.jsx`:
     - Validar que `iceServers` no esté vacío y que incluya tus servidores TURN.

3. **Build/Deploy**
   - Pestaña `Actions` en GitHub:
     - Abrir el workflow de deploy (`deploy.yml`).
     - Ver si el build falla por env vars ausentes.

---

## 4. Checklist Rápido

- `firebaseConfig` (`src/utils/firebaseConfig.js`):
  - ¿Todas las `VITE_FIREBASE_*` tienen valor correcto?
- `.env.local` / `.env.production`:
  - ¿Sin espacios extra ni typos?
- `.github/workflows/deploy.yml`:
  - ¿Están todas las `VITE_FIREBASE_*` y `VITE_TURN_*` en `env:`?
- Metered:
  - ¿API key y credenciales activas?
  - ¿Dominio de SIGEM permitido?
- `useIceServerManager.js`:
  - ¿Siempre devuelve algún `iceServer` válido (con fallback STUN)?

---

## 5. Notas sobre cuotas y planes gratuitos

### Firebase (plan Spark gratis)

- **Límites típicos** (revisar siempre la documentación oficial porque pueden cambiar):
  - Realtime Database: límite de tamaño total y de conexiones simultáneas.
  - Ancho de banda y GB almacenados mensuales con tope gratuito.
  - Límite de proyectos por cuenta.
- **Síntomas de pasar los límites**:
  - Errores 4xx/5xx en llamadas a la Realtime Database.
  - Mensajes en la consola de Firebase indicando que se alcanzó la cuota.
- **Recomendaciones**:
  - Vigilar el panel de uso en Firebase Console (Realtime Database → Usage).
  - Si la app crece, considerar pasar a un plan de pago o optimizar cantidad de escrituras/lecturas.

### Metered (plan gratuito / trial)

- **Límites típicos** (depende del plan actual de Metered):
  - Minutos de uso de TURN/relay al mes.
  - Número de conexiones simultáneas.
  - Tráfico total (GB) de datos relay.
- **Síntomas de pasar los límites**:
  - Respuestas 402/403 desde la API de Metered.
  - Conexiones P2P que dejan de funcionar mientras antes funcionaban correctamente.
- **Recomendaciones**:
  - Revisar el dashboard de Metered para el estado de la cuenta y consumo.
  - Ajustar el uso de TURN (por ejemplo, priorizar STUN cuando sea posible) o actualizar de plan si la app entra en producción intensiva.
