# 🎯 Guía Maestra de Pruebas en Vivo y Sustentación — Kimuka ERP
**Proyecto:** Kimuka / Titan Sports  
**Servidor Cloud:** AWS EC2 Ubuntu 22.04 LTS (`18.118.103.58`)  
**Propósito:** Demostración práctica para jurados/evaluadores contrastando **Casos Malos (Fallos provocados a propósito)** vs. **Casos Buenos (Comportamiento correcto y blindaje)**.

---

## 📌 Tabla Resumen: La Estrategia de Sustentación ("El antes y el después")

Para sorprender a un jurado de sustentación, la mejor técnica es **demostrar la resiliencia del sistema**: no solo mostrar que funciona cuando todo es perfecto, sino provocar fallos controlados para evidenciar cómo el sistema los bloquea, protege los datos o se repara solo.

| Componente | Caso Malo (Fallo provocado / Lo que no se debe hacer) | Caso Bueno (Blindaje / Lo que sí hace el sistema) | ¿Por qué funciona así? |
| :--- | :--- | :--- | :--- |
| **1. Backend API (Flask)** | Petición pública sin token JWT o acceso con rol indebido. | Petición con token firmado y validación del rol requerido. | Decoradores `@token_requerido` y `@rol_requerido` rechazan con `401 Unauthorized` o `403 Forbidden`. |
| **2. Base de Datos (MySQL)** | Intento de conexión remota desde internet al puerto 3306. | Conexión local exclusiva desde la API en `127.0.0.1`. | MySQL escucha solo en localhost y el puerto 3306 está bloqueado en el Firewall de AWS. |
| **3. Frontend Web (React)** | Intentar entrar a `/dashboardadmin` forzando la URL sin loguearse. | Redirección obligatoria al Login `/login` y acceso por rol. | Componente `RutaProtegida` y `RutaRaiz` limpian y validan el estado de sesión en el navegador. |
| **4. Despliegue CI/CD (GitHub)** | Subir código roto con pruebas fallidas o syntax error. | Pipeline detecta el fallo, cancela el despliegue y mantiene el servidor intacto. | GitHub Actions corre 66 pruebas obligatorias antes de autorizar el paso de despliegue. |
| **5. Servidor EC2 (Rollback)** | Código que rompe el arranque de Gunicorn (`wsgi.py`). | `deploy.sh` detecta fallo en `/health` y restaura el commit anterior automáticamente. | El script compara el código de salida y aplica `git reset --hard` para evitar caída del servicio. |
| **6. Frontend Móvil (Flutter)** | Operario desactivado en BD intentando registrar producción. | La app recibe 401, destruye el token local y expulsa al operario al login. | Interceptor HTTP en Flutter gestiona la expiración de sesión inmediatamente. |

---

## 🔬 DEMOSTRACIÓN 1: Backend y Seguridad de la API (Flask)

### ❌ El Caso Malo (Lo que un atacante o usuario descuidado intentaría):
Intentar extraer la lista de roles o usuarios de la empresa directamente desde el navegador o consola sin identificarse:
```bash
curl.exe -i http://18.118.103.58/api/roles
```
* **Qué responde el servidor (Evidencia en vivo):**
  ```http
  HTTP/1.1 401 UNAUTHORIZED
  Content-Type: application/json

  {"message":"Token requerido","status":"error"}
  ```
* **Qué decirle al jurado:**
  > *"Como pueden observar, el backend no asume confianza ciega. Si alguien en internet descubre nuestras rutas e intenta descargar los datos de la empresa, el servidor rechaza la conexión de inmediato con código HTTP 401."*

---

###  El Caso Bueno (Lo que sí se debe hacer):
Autenticarse con credenciales legítimas, recibir el Token JWT y consumir la API enviando el encabezado `Authorization`:
```bash
# 1. Iniciar sesión como Administrador
curl.exe -s -X POST http://18.118.103.58/api/auth/login -H "Content-Type: application/json" -d "{\"correo\":\"admin@titan.com\",\"contrasena\":\"admin123\"}"
```
* **Resultado:** La API entrega un token criptográfico:
  ```json
  {"status":"success","token":"eyJhbGciOiJIUzI1Ni...","usuario":{"correo":"admin@titan.com","idRol":"ROL-001"}}
  ```
```bash
# 2. Consultar con el Token legítimo
curl.exe -s http://18.118.103.58/api/roles -H "Authorization: Bearer <PEGAR_TOKEN_AQUI>"
```
* **Qué decirle al jurado:**
  > *"Con el token firmado digitalmente con clave secreta en el servidor, la API valida la identidad y autoriza la entrega segura de los datos."*

---

## 🔬 DEMOSTRACIÓN 2: Base de Datos MySQL (Blindaje de Red)

### ❌ El Caso Malo (Mala práctica común en proyectos novatos):
Abrir el puerto `3306` en el Security Group de AWS para que cualquiera pueda conectarse con MySQL Workbench desde su casa.
* **Prueba en vivo desde tu PC:**
  Intenta conectarte directamente por consola a MySQL en la IP pública:
  ```bash
  mysql -h 18.118.103.58 -u kimuka_user -p
  ```
* **Qué ocurre:**
  ```text
  ERROR 2003 (HY000): Can't connect to MySQL server on '18.118.103.58' (10060)
  ```
  *(Se queda esperando hasta dar Timeout).*
* **Qué decirle al jurado:**
  > *"Esto demuestra que nuestra base de datos no está expuesta a ataques de fuerza bruta ni secuestro de datos (Ransomware) desde internet, porque el puerto 3306 está completamente cerrado al exterior."*

---

###  El Caso Bueno (La buena práctica de arquitectura):
La base de datos solo acepta conexiones internas (`127.0.0.1`) que provienen exclusivamente de Flask dentro del mismo servidor:
* **Prueba en vivo (dentro del servidor por SSH):**
  ```bash
  mysql -u kimuka_user -p'KimukaPass2026!' Kimuka3_db -e "SELECT idUsuario, correo, idRol FROM usuario;"
  ```
* **Resultado:** Muestra los usuarios de la planta sin exponer la red.

---

## 🔬 DEMOSTRACIÓN 3: Frontend Web (Intranet y Guardia de Rutas)

### ❌ El Caso Malo (Intento de evasión de autenticación):
Un usuario copia un enlace administrativo y lo pega directamente en el navegador sin haber iniciado sesión:
* **Acción en vivo:**
  Abre una ventana en **Modo Incógnito** e ingresa a:
  👉 `http://18.118.103.58/dashboardadmin` o a `http://18.118.103.58/`
* **Qué ocurre en la pantalla:**
  El navegador **parpadea y lo expulsa inmediatamente a `/login`**. En la pantalla de login no existe ningún botón de "Registrarse" o "Crear cuenta".
* **Qué decirle al jurado:**
  > *"En sistemas comerciales públicos cualquiera puede registrarse. En nuestra solución corporativa, al tratarse de una Intranet, la raíz `/` no permite explorar contenido y el componente `RutaProtegida` de React destruye cualquier intento de violación de URL por fuerza bruta."*

---

###  El Caso Bueno:
* Iniciar sesión como Administrador (`admin@titan.com` / `admin123`) -> Carga el ERP completo de Titan Sports (Insumos, Moldes, Reportes, Personal).
* Cerrar sesión e iniciar como Empleado (`empleado@titan.com` / `1234`) -> El router detecta `ROL-002` y lo lleva directamente a su módulo de Registro de Jornada de Planta, sin acceso a finanzas ni inventarios.

---

## 🔬 DEMOSTRACIÓN 4: Despliegue Automatizado vs Código con Errores (CI/CD)

Aquí es donde demuestras la superioridad del despliegue automatizado sobre el despliegue manual.

### ❌ El Caso Malo (Un desarrollador comete un error y sube código roto):
* **Qué pasaría en un despliegue manual tradicional:** El desarrollador hace `git pull` en el servidor, reinicia, el servidor se rompe, la empresa se queda sin sistema y los clientes/operarios no pueden trabajar.
* **Qué pasa con nuestro Pipeline de GitHub Actions:**
  1. Si un programador rompe una validación de un modelo o controlador, el comando `pytest` falla.
  2. GitHub Actions marca el job con una **X roja**.
  3. **El job de despliegue se cancela automáticamente.**
  4. **En el servidor de AWS nunca entra ese código y la versión de producción sigue 100% activa e intacta.**

---

###  El Caso Bueno (El flujo automatizado exitoso):
Muestras en el navegador la pestaña **Actions** de tu repositorio:
👉 `https://github.com/ZYBRAYAN18/codificacion---react--brayan/actions`
* **Qué mostrar en vivo:**
  1. Los **3 checks verdes** simultáneos.
  2. Abre el bloque `Pruebas unitarias`: Muestras las 49 pruebas aprobadas en 2.4 segundos.
  3. Abre el bloque `Pruebas de integración`: Muestras cómo GitHub Actions levantó un contenedor MySQL temporal y pasó las 17 pruebas de base de datos.
  4. Abre el bloque `Despliegue`: Muestras cómo se conectó a EC2 y recibió el código de salida `0` con el Health Check verificado.

---

## 🔬 DEMOSTRACIÓN 5: Rollback Automático en el Servidor (`~/deploy.sh`)

¿Qué pasa si el código pasa las pruebas pero por alguna razón de entorno no arranca en el servidor?
Nuestro script `/home/ubuntu/deploy.sh` cuenta con **auto-recuperación**.

### Cómo explicar el Rollback al jurado:
> *"Profesor, supongamos el peor escenario posible: un cambio de código pasa las pruebas pero tiene un error de sintaxis en `wsgi.py` que impide que Gunicorn levante. En un servidor convencional, el sistema quedaría caído. En nuestra arquitectura, el script `deploy.sh` tiene implementado un ciclo de verificación de salud:"*

```bash
health_check() {
  for i in $(seq 1 15); do
    if curl -fs "$HEALTH_URL" > /dev/null; then return 0; fi
    sleep 2
  done
  return 1
}
```

1. Descarga el código y reinicia Gunicorn.
2. Toca 15 veces el endpoint `/health`.
3. Si la API no responde, ejecuta:
   ```bash
   git reset --hard "$PREVIOUS"
   install_and_restart
   ```
4. **Resultado:** Restaura automáticamente la versión anterior y el sistema vuelve a estar operativo en menos de 30 segundos sin intervención humana.

---

## 🔬 DEMOSTRACIÓN 6: Frontend Móvil (Flutter)

### ❌ El Caso Malo (Intento de acceso no autorizado en la app móvil):
Si un empleado es despedido o desactivado en la base de datos de la empresa:
1. En la base de datos se cambia `activo = 0`.
2. Cuando la app móvil en el celular intenta consultar las órdenes o registrar horas, la API le responde:
   `HTTP 401 Unauthorized` (*Usuario inactivo o token revocado*).
3. La app móvil intercepta el 401, borra el token de `SharedPreferences` y manda al operario a la pantalla de login con el mensaje: *"Sesión expirada o no autorizada"*.

###  El Caso Bueno:
* Mostrar en el código el archivo `lib/config/api_config.dart` apuntando a `http://18.118.103.58`.
* Mostrar el binario compilado listo para distribución en planta:
  📁 `kimuka_movil/build/app/outputs/flutter-apk/app-release.apk`
* Ejecutar en consola:
  ```bash
  flutter analyze
  ```
  *(Muestra `No issues found!`, demostrando cero errores sintácticos).*

---

## 🎤 GUION DE SUSTENTACIÓN: Preguntas Trampa del Jurado y Cómo Responderlas

### ❓ Pregunta 1 del Jurado: *"¿Por qué desplegaron en AWS EC2 con Gunicorn y Nginx en vez de usar un hosting gratuito como Render, Vercel o Railway?"*
> **Tu Respuesta:**
> *"Porque Render o Railway son entornos compartidos serverless donde no se tiene control de la red corporativa ni del sistema operativo. Al desplegar en AWS EC2 con Nginx como proxy inverso y Gunicorn con systemd, logramos tres ventajas clave para una empresa real:
> 1. Control absoluto del Firewall y Security Groups para permitir Intranet privada por IP corporativa.
> 2. Persistencia y aislamiento total de la base de datos MySQL sin cuotas sorpresa.
> 3. Implementación de un pipeline CI/CD empresarial con clave SSH de comando restringido y script de rollback propio en el sistema operativo."*

---

### ❓ Pregunta 2 del Jurado: *"¿No es peligroso tener el puerto 22 (SSH) abierto en AWS para que GitHub Actions despliegue?"*
> **Tu Respuesta:**
> *"Excelente pregunta. Normalmente abrir el puerto 22 a internet es un riesgo, pero en nuestra implementación aplicamos el principio de mínimo privilegio (Zero Trust) a nivel de clave criptográfica:
> En el archivo `~/.ssh/authorized_keys` del servidor, la clave pública de GitHub Actions (`miapi_deploy`) tiene una cláusula restrictiva:*
> ```text
> command="/home/ubuntu/deploy.sh",no-port-forwarding,no-X11-forwarding,no-pty
> ```
> *Esto significa que aunque alguien tuviera esa clave, el servidor no le permite abrir una consola interactiva, ni ejecutar comandos, ni ver archivos. Solo le permite disparar el script `deploy.sh` y cerrar la conexión inmediatamente."*

---

### ❓ Pregunta 3 del Jurado: *"¿Por qué separaron las pruebas en unitarias y de integración en el pipeline?"*
> **Tu Respuesta:**
> *"Para optimizar tiempo y recursos (Fail Fast). Las pruebas unitarias prueban la lógica pura en 2 segundos sin base de datos. Si una fórmula o validación falla, el pipeline aborta de inmediato y no pierde tiempo levantando contenedores. Las de integración corren en una segunda fase levantando un MySQL 8.0 en Docker para asegurar que las consultas SQL y transacciones reales no fallen."*
