# 🎯 Guía Definitiva de Verificación y Sustentación en Vivo — Kimuka ERP
**Proyecto:** Kimuka / Titan Sports  
**Servidor Cloud:** AWS EC2 Ubuntu 22.04 LTS (`18.118.103.58`)  
**Diseñada para:** Sustentación ante jurados con comandos reales listos para copiar y pegar (sin placeholders como `<PEGAR_AQUI>`), con datos reales de la base de datos y demostraciones de "Casos Malos vs Casos Buenos".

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
Antes de hacer cualquier prueba compleja, verifica la salud del backend con estos 2 indicadores:

1. **Desde tu navegador o consola local:**
   Abre o ejecuta:
   ```bash
   curl.exe -i http://18.118.103.58/health
   ```
   * **Indicador de éxito:** Responde `HTTP/1.1 200 OK` y `{"status":"ok"}`.
   * **Qué significa:** Nginx está recibiendo el tráfico en el puerto 80 y pasándoselo internamente por proxy a Gunicorn en el puerto 5000.

2. **Desde la terminal SSH del servidor:**
   ```bash
   sudo systemctl status gunicorn --no-pager
   ```
   * **Indicador de éxito:** Aparece en verde `Active: active (running)` con 3 procesos trabajadores (`workers: sync`).

---

### ❌ Caso Malo (Intento de acceso sin autorización):
Un intruso en internet descubre la ruta de roles e intenta consultar los datos sin autenticarse:
```bash
curl.exe -i http://18.118.103.58/api/roles
```
* **Qué responde el servidor en vivo:**
  ```http
  HTTP/1.1 401 UNAUTHORIZED
  {"message":"Token requerido","status":"error"}
  ```
* **Qué decirle al jurado:**
  > *"Como pueden observar, el backend no confía ciegamente en el exterior. Al no incluir el token JWT de sesión corporativa, la API rechaza la conexión con código HTTP 401."*

---

###  Caso Bueno (Autenticación real con datos de la base de datos):
*(Comando de una sola línea listo para copiar y pegar en tu terminal Git Bash o PowerShell, que inicia sesión con el administrador real y consulta los roles automáticamente):*

```bash
TOKEN=$(curl.exe -s --json '{"correo":"admin@titan.com","password":"admin123"}' http://18.118.103.58/api/auth/login | grep -o '"token":"[^"]*' | cut -d'"' -f4) && curl.exe -s http://18.118.103.58/api/roles -H "Authorization: Bearer $TOKEN"
```

* **Qué responde el servidor en vivo (Datos reales de la BD):**
  ```json
  [
    {"descripcion":"Administrador con acceso total al sistema","idRol":"ROL-001","nombreRol":"ADMIN"},
    {"descripcion":"Empleado de planta para registro de jornadas","idRol":"ROL-002","nombreRol":"EMPLEADO"}
  ]
  ```
* **Qué decirle al jurado:**
  > *"Al enviar las credenciales corporativas legítimas (`admin@titan.com`), la API valida el hash Bcrypt en MySQL, emite el token JWT firmado criptográficamente y autoriza la entrega de los roles del sistema."*

---

### 🚀 Despliegue Automatizado (CI/CD): ¿Cómo saber que funcionó?
1. **Entrar al navegador:**
   👉 `https://github.com/ZYBRAYAN18/codificacion---react--brayan/actions`
2. **Qué observar:**
   - El último commit aparece con un círculo verde ✅.
   - Se ven los 3 jobs en verde:
     * `Pruebas unitarias`: 49 pruebas pasadas en 2.4s.
     * `Pruebas de integración`: 17 pruebas con MySQL en Docker pasadas en 11s.
     * `Despliegue`: Se conectó por SSH con clave blindada a EC2 y actualizó el servidor.
3. **Comprobar en el servidor que el commit es el mismo:**
   ```bash
   cd ~/miapi && git log -1 --oneline
   ```
   *(El hash del commit coincide exactamente con el de GitHub, sin haber tocado la consola para desplegar).*

---

## 🗄️ 2. BASE DE DATOS (MySQL)

### 🩺 ¿Cómo saber si el despliegue de la BD está funcionando?
En el servidor EC2, ejecuta:
```bash
sudo systemctl status mysql --no-pager
```
* **Indicador de éxito:** `Active: active (running)`.
* **Verificar las 18 tablas y los usuarios cargados:**
  ```bash
  mysql -u kimuka_user -p'KimukaPass2026!' Kimuka3_db -e "SHOW TABLES; SELECT idUsuario, correo, idRol FROM usuario;"
  ```
  *(Muestra las 18 tablas en minúsculas y los usuarios `USR-001: admin@titan.com` y `USR-002: empleado@titan.com`).*

---

### ❌ Caso Malo (Intento de ataque externo directo a la BD):
Un atacante intenta conectarse desde internet directamente al puerto 3306 de MySQL para extraer o borrar datos:
*(Ejecuta esto desde la terminal de tu PC local):*
```bash
curl.exe --connect-timeout 4 http://18.118.103.58:3306
```
* **Qué ocurre:**
  ```text
  curl: (28) Failed to connect to 18.118.103.58 port 3306: Timed out
  ```
* **Qué decirle al jurado:**
  > *"Nuestra base de datos es inmune a ataques directos de internet o ransomware, porque el puerto 3306 está completamente cerrado en el Security Group de AWS y MySQL solo escucha peticiones locales (`127.0.0.1`)."*

---

###  Caso Bueno (Persistencia y aislamiento local):
La base de datos solo se comunica con la API Flask a través del socket local:
* **Prueba en el servidor:**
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
   - Aparece el título oficial: **TITAN SPORTS & KIMUKA • SISTEMA INTERNO**.

---

### ❌ Caso Malo (Intento de saltarse el login forzando la URL):
Un usuario copia un enlace administrativo e intenta entrar sin haber iniciado sesión:
* **Acción en vivo:**
  Abre una ventana en **Modo Incógnito** y pega en la barra:
  👉 `http://18.118.103.58/dashboardadmin` y presiona Enter.
* **Qué ocurre:**
  El router de React detecta que no hay sesión, **bloquea la pantalla administrativa y expulsa al usuario inmediatamente a `/login`**.
* **Qué decirle al jurado:**
  > *"Como se evidencia, el componente `RutaProtegida` en el frontend intercepta las URLs forzadas y evita que personas no autorizadas vean las interfaces de gestión de la empresa."*

---

###  Caso Bueno (Diferenciación por Roles):
1. **Inicio como Administrador:**
   - Correo: `admin@titan.com` | Contraseña: `admin123`
   - **Resultado:** Entra a `/dashboardadmin` con acceso a moldes, insumos, reportes y finanzas.
2. **Inicio como Empleado de Planta:**
   - Correo: `empleado@titan.com` | Contraseña: `1234`
   - **Resultado:** Entra a `/registro-horas` con acceso exclusivo para registrar su jornada de confección, sin acceso a compras ni administración.

---

## 📱 4. FRONTEND MÓVIL (Flutter APK)

### 🩺 ¿Cómo saber si el despliegue móvil está funcionando?
1. **Comprobar la configuración de producción:**
   Abre el archivo `practica-flutter/kimuka_movil/lib/config/api_config.dart`:
   Verifica que `baseUrl` apunte a `http://18.118.103.58`.
2. **Comprobar que no hay errores de compilación:**
   En la carpeta de la app móvil:
   ```bash
   flutter analyze
   ```
   * **Indicador de éxito:** `No issues found!`.
3. **Comprobar la existencia del paquete instalable:**
   📁 `kimuka_movil/build/app/outputs/flutter-apk/app-release.apk`
   *(Paquete binario listo para instalar en los dispositivos de los operarios).*

---

### ❌ Caso Malo (Operario inactivo intentando usar la app):
* Si el Administrador desactiva al operario en la base de datos de la empresa:
  La siguiente vez que la app móvil intente sincronizar datos, la API responde `401 Unauthorized`.
* **Comportamiento en la app:** La app móvil borra automáticamente las credenciales locales de `SharedPreferences` y regresa a la pantalla de login con el aviso de *"Sesión expirada o usuario no autorizado"*.

###  Caso Bueno:
El operario inicia sesión con `empleado@titan.com` / `1234`, la app almacena el JWT de forma segura y le permite marcar sus tiempos de producción en tiempo real contra el servidor de AWS.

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
