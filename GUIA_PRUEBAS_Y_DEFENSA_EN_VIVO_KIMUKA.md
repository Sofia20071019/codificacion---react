# 🎯 Guía Definitiva de Verificación y Sustentación en Vivo — Kimuka ERP
**Proyecto:** Kimuka / Titan Sports  
**Servidor Cloud:** AWS EC2 Ubuntu 22.04 LTS (`18.118.103.58`)  
**Diseñada para:** Sustentación ante jurados con comandos reales listos para copiar y pegar (sin placeholders como `<PEGAR_AQUI>`), explicaciones fáciles de cada salida en consola, y demostraciones de **"Casos Malos vs Casos Buenos"**.

---

## ⚠️ REGLA DE ORO ANTES DE EMPEZAR: ¿Dónde se escribe cada comando?

Para no confundirte ni ver errores como `sudo: command not found` o `No such file or directory`, ten siempre en cuenta en qué consola estás parado:

1. **En tu PC local (Git Bash o PowerShell de Windows):**
   * Tu consola dice algo como `APRENDIZ@... MINGW64 ~/Desktop/Bryan`.
   * Aquí corres los comandos `curl.exe`, `ssh`, `flutter` y `git` de tu proyecto local.
   * **NO** existen aquí `sudo`, `systemctl`, `mysql` ni la carpeta `~/miapi`.
2. **Adentro del servidor AWS EC2 (Linux Ubuntu):**
   * Para entrar desde tu Git Bash escribe:
     ```bash
     ssh -i "C:\Users\APRENDIZ\Desktop\Bryan\kimuka-key-2.pem" ubuntu@18.118.103.58
     ```
   * Sabrás que ya estás en la nube porque la línea verde cambia a `ubuntu@ip-172-31-33-132:~$`.
   * Aquí corres `sudo systemctl ...`, `mysql ...` y `cd ~/miapi`.
   * Para salir de AWS y volver a tu PC escribes `exit`.
   * *(Tip rápido: si prefieres no entrar y salir, puedes lanzar un comando remoto directo desde Windows así: `ssh -i "C:\Users\APRENDIZ\Desktop\Bryan\kimuka-key-2.pem" ubuntu@18.118.103.58 "COMANDO"`).*

---

## 🧭 ÍNDICE DE COMPONENTES
1. [Backend API (Despliegue Manual y Automatizado)](#-1-backend-api-flask--gunicorn)
2. [Base de Datos (MySQL Server 8.0)](#-2-base-de-datos-mysql)
3. [Frontend Web (React - Intranet Privada)](#-3-frontend-web-react)
4. [Frontend Móvil (Flutter APK)](#-4-frontend-móvil-flutter)
5. [Guion de Respuestas para Preguntas del Jurado](#-5-respuestas-a-preguntas-clave-del-jurado)

---

## ⚙️ 1. BACKEND API (Flask + Gunicorn)

### 🩺 ¿Cómo saber si el despliegue está funcionando? (Chequeo Rápido)

Antes de hacer cualquier prueba compleja, verifica estos 2 indicadores:

#### Indicador 1: Desde tu PC local (Git Bash)
```bash
curl.exe -i http://18.118.103.58/health
```
* **Qué verás en pantalla y qué significa cada línea:**
  ```http
  HTTP/1.1 200 OK
  Server: nginx/1.28.3 (Ubuntu)
  Date: Mon, 30 Nov 2026 19:55:14 GMT
  Content-Type: application/json
  Content-Length: 16
  Connection: keep-alive

  {"status":"ok"}
  ```
  * **`HTTP/1.1 200 OK`:** Código mundial de éxito; la petición fue atendida sin fallos.
  * **`Server: nginx/... (Ubuntu)`:** Prueba ante el jurado que respondió tu servidor web Nginx corriendo en Ubuntu Linux en AWS.
  * **`Date`:** Fecha y hora exacta (UTC/GMT) en la que el servidor respondió.
  * **`Content-Type: application/json`:** Avisa que la API entrega datos JSON puros, no una página HTML.
  * **`Content-Length: 16`:** Tamaño exacto del cuerpo de respuesta (16 bytes).
  * **`Connection: keep-alive`:** Mantiene el canal optimizado para peticiones rápidas.
  * **`{"status":"ok"}`:** Respuesta real de Flask. Confirma que Nginx (puerto 80) conectó bien con Gunicorn/Flask (puerto 5000).

#### Indicador 2: Adentro del servidor AWS EC2 (vía SSH)
```bash
sudo systemctl status gunicorn --no-pager
```
* **Qué observar en pantalla y cómo explicarlo:**
  * **Círculo verde `●` y `Active: active (running)`:** El motor de la API está vivo y corriendo.
  * **`Loaded: ...; enabled`:** Está configurado para **arrancar automáticamente** si el servidor se reinicia o se va la luz en AWS.
  * **`Main PID`:** Número de proceso del **proceso jefe (Maestro)** de Gunicorn que vigila que la API no se caiga.
  * **`Tasks: 4` y árbol `CGroup`:** Muestra **4 procesos** en total: 1 jefe maestro + **3 procesos trabajadores (`workers`)** hijos. Así, si un usuario hace una petición pesada, los otros trabajadores atienden a los demás sin congelar el sistema.
  * **En los logs de abajo:** Aparece `[INFO] Using worker: sync` y 3 líneas `Booting worker with pid: ...` confirmando los 3 trabajadores síncronos activos.
  * **`Memory` (~214M) y `Listening at: http://127.0.0.1:5000`:** Muestra que la API consume poca RAM y escucha solo en el puerto interno `5000` (protegido detrás de Nginx).

---

### ❌ Caso Malo (Intento de acceso sin autorización)
* **Dónde ejecutarlo:** En tu PC local (Git Bash).

Un intruso en internet descubre la ruta de roles e intenta consultar datos sin identificarse:
```bash
curl.exe -i http://18.118.103.58/api/roles
```
* **Qué responde el servidor en vivo:**
  ```http
  HTTP/1.1 401 UNAUTHORIZED
  Content-Type: application/json

  {"message":"Token requerido","status":"error"}
  ```
* **Qué decirle al jurado:**
  > *"Como pueden observar, el backend nunca confía en el exterior. Al no incluir un token JWT válido, la API rechaza la petición de inmediato con código HTTP `401 UNAUTHORIZED`."*

---

### ✅ Caso Bueno (Autenticación real con datos de la base de datos)
* **Dónde ejecutarlo:** En tu PC local (Git Bash).

Este comando de una sola línea inicia sesión automáticamente como administrador, extrae el token real en la variable `$TOKEN` (sin tener que copiar ni pegar nada a mano) y consulta los roles reales en MySQL:

```bash
TOKEN=$(curl.exe -s --json '{"correo":"admin@titan.com","password":"admin123"}' http://18.118.103.58/api/auth/login | grep -o '"token":"[^"]*' | cut -d'"' -f4) && curl.exe -s http://18.118.103.58/api/roles -H "Authorization: Bearer $TOKEN"
```

* **Qué responde el servidor en vivo:**
  ```json
  {"data":[{"idRol":"ROL-001","nombreRol":"ADMIN"},{"idRol":"ROL-002","nombreRol":"EMPLEADO"}],"status":"success"}
  ```
* **Por qué funciona (en 3 pasos):**
  1. Envía correo y contraseña a `/api/auth/login`; Flask busca a `USR-001` en MySQL, verifica el hash **Bcrypt** y comprueba que esté activo (`EST-001`).
  2. Emite el **Token JWT** firmado y el comando lo guarda en `$TOKEN`.
  3. Envía el token en la cabecera `Authorization: Bearer $TOKEN`; el decorador `@token_requerido` lo valida y entrega los roles reales con `"status":"success"`.

---

### 🚀 Despliegue Automatizado (CI/CD): Cómo mostrarlo desde cero en GitHub Actions

Imagina GitHub Actions como un **robot auditor**: cuando haces `git push` a `main` (o `master`), corre todas las pruebas en la nube y, solo si todas pasan, actualiza el servidor AWS automáticamente.

#### Paso 1: Abrir la pestaña Actions en tu navegador
👉 `https://github.com/ZYBRAYAN18/codificacion---react--brayan/actions`

#### Paso 2: Mostrar la última ejecución en verde ✅
Haz clic en la fila más reciente con chulito verde ✅. Verás los **3 bloques (Jobs)** en verde:
1. **`Pruebas unitarias`:** Entra al paso *Ejecutar pruebas unitarias* → verás **`49 passed`** (lógica aislada sin base de datos).
2. **`Pruebas de integración`:** GitHub levantó un contenedor temporal **`mysql:8.0`** en Docker y en *Ejecutar pruebas de integración* verás **`17 passed`**.
3. **`Despliegue`:** Solo corre si las 66 pruebas anteriores pasaron.

#### Paso 3: Dónde aparece el `/health` en `200 OK`
Dentro del bloque **`Despliegue`**, revisa estos dos pasos:
* **`Desplegar en EC2`:** Muestra la salida de `~/deploy.sh` en tu servidor. Al final dice **`Despliegue correcto: <commit>`** (eso solo se imprime si el chequeo interno a `http://127.0.0.1/health` respondió bien; si fallara, haría rollback automático al commit anterior).
* **`Comprobar desde internet`:** Está justo debajo de `Desplegar en EC2`. Ejecuta `curl` desde GitHub hacia `http://18.118.103.58/health`; el chulito verde ✅ confirma que respondió `200 OK` desde internet.

#### Paso 4: Comparar GitHub vs el servidor AWS (el momento cumbre)
1. **Conéctate a AWS desde Git Bash** (también puedes abrirla en AWS Console → *EC2* → *Instances* → selecciona la instancia → *Connect*):
   ```bash
   ssh -i "C:\Users\APRENDIZ\Desktop\Bryan\kimuka-key-2.pem" ubuntu@18.118.103.58
   ```
2. **Adentro del servidor Linux**, revisa cuál es el último commit activo *(ojo: escribe `--oneline` con la `e` al final)*:
   ```bash
   cd ~/miapi && git log -1 --oneline
   ```
3. **Qué demuestras al jurado:** pones el navegador (GitHub Actions) al lado de la terminal de AWS y muestras que el código corto del commit coincide exactamente sin haber tocado el servidor manualmente.

---

## 🗄️ 2. BASE DE DATOS (MySQL)

### 🩺 ¿Cómo saber si el despliegue de la BD está funcionando?
* **Dónde ejecutarlo:** Adentro del servidor AWS EC2 (vía SSH).

```bash
sudo systemctl status mysql --no-pager
```
* **Qué observar y explicar:**
  * **`Active: active (running)`** y **`Status: "Server is operational"`:** El motor MySQL está encendido, estable y listo para recibir consultas SQL.
  * **`Tasks` y `Memory`:** Muestra los hilos internos trabajando y su consumo eficiente de RAM.

* **Verificar las 18 tablas y los usuarios reales:**
  ```bash
  mysql -u kimuka_user -p'KimukaPass2026!' Kimuka3_db -e "SHOW TABLES; SELECT idUsuario, correo, idRol FROM usuario;"
  ```
  *(Muestra las 18 tablas en minúsculas y los usuarios `USR-001: admin@titan.com` y `USR-002: empleado@titan.com`).*

---

### ❌ Caso Malo (Intento de ataque externo directo al puerto 3306)
* **Dónde ejecutarlo:** En tu PC local (Git Bash).

Un atacante en internet intenta conectarse directamente al puerto `3306` de MySQL desde afuera de AWS:
```bash
curl.exe --connect-timeout 4 http://18.118.103.58:3306
```
* **Qué ocurre en pantalla:**
  ```text
  curl: (28) Connection timed out after 4012 milliseconds
  ```
* **Por qué eso ES UN ÉXITO (no un error):**
  > *"Si MySQL respondiera desde internet, cualquiera podría intentar robar o secuestrar la base de datos. Al dar `Connection timed out`, demostramos que el Firewall de AWS bloquea por completo el puerto 3306 hacia el exterior."*

---

### ✅ Caso Bueno (Aislamiento y comunicación por Socket Local)
* **Dónde ejecutarlo:** Adentro del servidor AWS EC2 (vía SSH).

#### ¿Qué es el "Socket Local" (`127.0.0.1`) en palabras sencillas?
Imagina que la API Flask y MySQL son **dos oficinas dentro del mismo edificio (el servidor AWS)**:
* Hacia la calle (internet), la oficina de MySQL **no tiene puerta** (puerto 3306 bloqueado).
* Entre Flask y MySQL existe un **pasillo interno cerrado** (`127.0.0.1` / socket local). **Solo Flask** puede pedirle datos a MySQL, y únicamente después de validar el Token JWT del usuario.

* **Prueba dentro del servidor:**
  ```bash
  mysql -u kimuka_user -p'KimukaPass2026!' Kimuka3_db -e "SELECT pNombre, pApellido, correo FROM usuario WHERE idRol='ROL-001';"
  ```
* **Resultado:**
  ```text
  +---------------+-----------+------------------+
  | pNombre       | pApellido | correo           |
  +---------------+-----------+------------------+
  | Administrador | General   | admin@titan.com  |
  +---------------+-----------+------------------+
  ```

---

## 🌐 3. FRONTEND WEB (React - Intranet)

### 🩺 ¿Cómo saber si el despliegue web está funcionando?
1. Abre tu navegador e ingresa a:
   👉 `http://18.118.103.58/`
2. **Indicador de éxito:**
   - La página carga al instante sin errores de Nginx (`404` ni `502`).
   - La URL cambia sola a `http://18.118.103.58/login`.
   - Aparece el título oficial: **TITAN SPORTS & KIMUKA • SISTEMA INTERNO** (sin botón público de registro).

---

### ❌ Caso Malo (Intento de saltarse el login forzando la URL)
* **Acción en vivo:** Abre una ventana en **Modo Incógnito**, escribe en la barra `http://18.118.103.58/dashboardadmin` y presiona Enter.
* **Qué ocurre:** El router de React (`RutaProtegida` y `RutaRaiz`) detecta que no hay sesión válida, **bloquea la pantalla administrativa y te expulsa de inmediato a `/login`**.
* **Qué decirle al jurado:**
  > *"Al ser una intranet corporativa privada, nadie sin sesión puede entrar ni forzando rutas administrativas por URL."*

---

### ✅ Caso Bueno (Diferenciación por Roles)
1. **Administrador (`admin@titan.com` / `admin123`):** entra a `/dashboardadmin` con acceso completo (Insumos, Moldes, Reportes, Usuarios).
2. **Empleado de Planta (`empleado@titan.com` / `1234`):** entra a `/registro-horas` exclusivamente para sus jornadas laborales, sin acceso a módulos administrativos.

---

## 📱 4. FRONTEND MÓVIL (Flutter APK)

### 🩺 ¿Cómo saber si el código y compilación móvil están listos?

1. **Verificar la URL de producción en el código:**
   Abre `practica-flutter/kimuka_movil/lib/config/api_config.dart` y muestra que `baseUrl` retorna:
   ```dart
   return 'http://18.118.103.58';
   ```
   *(Y en `android/app/src/main/AndroidManifest.xml` ya están configurados `INTERNET` y `android:usesCleartextTraffic="true"` para que Android permita peticiones HTTP hacia AWS).*

2. **Análisis estático del código (`flutter analyze`):**
   ```bash
   flutter analyze
   ```
   * **Indicador de éxito:** **0 errores (`error`)** de compilación. *(Si aparecen avisos `warning` o `info` como imports sin usar o sugerencias de estilo, NO impiden compilar ni ejecutar la aplicación).*

3. **Paquete instalable `.apk`:**
   * Ubicación: `kimuka_movil/build/app/outputs/flutter-apk/app-release.apk` (~51.7 MB).
   * Para generarlo desde `practica-flutter/kimuka_movil`:
     ```bash
     flutter build apk --release
     ```
   * **💡 Consejo de sustentación:** **NO compiles el APK en vivo** frente al jurado (tarda varios minutos). Ten el `app-release.apk` ya compilado con anticipación.
   * **🛠️ Si Gradle se bloquea en Windows** (`Access is denied` en `registry.bin`/`last-build.bin` o `BindException: Address already in use`):
     ```powershell
     cd android
     .\gradlew.bat --stop
     ```
     Si persiste, limpia `~/.gradle/daemon` y `~/.gradle/caches` y vuelve a ejecutar `flutter build apk --release`.

---

### 📱 Cómo probar la App en vivo ante el jurado (y qué observar)

Tienes 2 formas rápidas (no uses `flutter run -d windows` porque Windows exige activar el *Modo de desarrollador* por los enlaces simbólicos de los plugins):

1. **En el emulador Android `Pixel_6` (o celular físico con el `.apk`):**
   ```bash
   flutter emulators --launch Pixel_6
   flutter install
   ```
2. **Prueba rápida en navegador Chrome (en segundos, sin emulador):**
   ```bash
   flutter run -d chrome
   ```

#### 🔍 Cómo comprobar en DevTools (`F12` → `Network`) que se conecta a AWS:
Al iniciar sesión en la app dentro de Chrome (o usando la app instalada):
1. **Pantalla privada:** Abre directo en el Login corporativo (no hay registro público ni catálogo).
2. **❌ Caso Malo:** Si el administrador desactiva al empleado en MySQL o el token vence, la API responde `401 Unauthorized`, la app borra el token de `SharedPreferences` y lo devuelve al Login.
3. **✅ Caso Bueno:** Ingresas con `admin@titan.com` / `admin123` (o `empleado@titan.com` / `1234`), carga el panel (`Bienvenido, ADMINISTRADOR GENERAL` con sus módulos) y en Chrome DevTools → pestaña **`Network`** puedes mostrarle al jurado:
   * **`Request URL:`** `http://18.118.103.58/api/roles`
   * **`Remote Address:`** `18.118.103.58:80`
   * **`Status Code:`** **`200 OK`** (verde)
   *(Eso demuestra visualmente que la app móvil consulta en tiempo real a tu servidor en AWS EC2 y obtiene datos reales de MySQL).*

---

## 🎤 5. RESPUESTAS A PREGUNTAS CLAVE DEL JURADO

### ❓ Pregunta 1: *"¿Por qué desplegaron en AWS EC2 en vez de un hosting gratuito como Render o Vercel?"*
> **Respuesta:**
> *"Render y Vercel son plataformas compartidas públicas donde no se tiene control de la red ni del sistema operativo. Al desplegar en AWS EC2 con Nginx y Gunicorn logramos:
> 1. Restricción por lista blanca de IPs (Intranet Corporativa) en el Firewall de AWS.
> 2. Una base de datos MySQL 8.0 privada y sin cuotas sorpresivas.
> 3. Un pipeline CI/CD empresarial con pruebas automáticas y script de Rollback propio."*

### ❓ Pregunta 2: *"¿Es seguro tener el puerto 22 de SSH abierto para GitHub Actions?"*
> **Respuesta:**
> *"Sí, porque implementamos el principio de privilegio mínimo en `~/.ssh/authorized_keys`: la clave de despliegue tiene la regla `command="/home/ubuntu/deploy.sh",no-port-forwarding...`. Aunque alguien la obtuviera, el servidor no le abre consola ni le permite ver archivos; únicamente ejecuta el script de despliegue y se cierra."*

### ❓ Pregunta 3: *"¿Qué pasa si un programador sube un código con errores a GitHub?"*
> **Respuesta:**
> *"El pipeline detiene el despliegue en seco. Las 66 pruebas automatizadas (`pytest`) corren primero en los servidores de GitHub. Si una sola falla, el job de despliegue se cancela y el código roto jamás llega a AWS, manteniendo la planta de producción siempre operativa."*
