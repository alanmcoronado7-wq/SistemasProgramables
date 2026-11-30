# MotoSOS

Casco inteligente de detección y respuesta ante emergencias. Proyecto de Sistemas Programables del Instituto Tecnológico de León. El ESP32 evalúa un impacto experimental, activa una prealerta local y permite cancelarla durante cinco segundos. Los servicios Python integran MQTT, Firebase Realtime Database, imágenes de cámara IP y Telegram. YOLO y OCR proporcionan contexto visual; no deciden directamente la activación de actuadores.

## Integrantes

- Alan Mauricio Martínez Coronado — 23240005: web, dashboard, MQTT, Firebase e integración de datos.
- Emmanuel Alejandro García Silva — 23240007: circuito, diseño físico y diagnóstico de conexiones GPS.
- Cristobal Guerrero Fernandez — 23240014: montaje, soldadura, distribución y cableado.
- Los tres participaron en firmware, ajustes y pruebas.

## Arquitectura y estructura

```text
HAL/                       MicroPython, sensores, GPS, actuadores y lógica local
Servidor/
  servidor/                Paquete Python; MQTT, Firebase, Telegram e IA
  tests/                   Pruebas aisladas existentes
  firebase/                Esquema y reglas de referencia del Bridge
  docs/                    Documentación técnica conservada
  requirements.txt         Entrada de instalación de dependencias
  .env.example             Plantilla del servidor
Interfaz/
  src/                     React, TypeScript y dashboard
  server/                  Gateway local y procesamiento de cámara
  functions/               Backend Firebase Functions
  scripts/                 Desarrollo, compilación y comprobaciones
  tests/                   Pruebas de interfaz, gateway y emuladores
  public/                  Recursos estáticos
.github/workflows/          Validación existente adaptada a Interfaz
```

Sensores → ESP32 → MQTT → servicios Python → Firebase → dashboard.
Firebase recibe solicitudes autorizadas de la Web → servidor.firebase_commands → MQTT → ESP32 → acuse de GPIO.
Teléfono por HTTP → gateway/Python → YOLO/OCR → evidencia y Telegram.
El paquete interno `servidor` conserva su nombre para no romper imports; `Servidor` es la carpeta principal. Reglas RTDB completas: `Interfaz/database.rules.json`. Tabla HAL: `Servidor/docs/tabla_hal.md`.

## Requisitos

- Windows 10/11 para los BAT y el coordinador de procesos integrado.
- Python y las dependencias fijadas en `Servidor/servidor/requirements.txt`. El entorno original usa Python 3.14.7; compatibilidad con otras versiones no comprobada en esta preparación.
- Node.js >=24.12 para Vite/interfaz y npm. Functions declara Node 22 para su entorno de ejecución Firebase; respeta esa versión al desplegarlo.
- ESP32 con MicroPython, MQTT compatible y red Wi-Fi de 2.4 GHz.
- Proyecto Firebase con Realtime Database y Authentication; cuenta de servicio privada para el servidor. Storage es opcional según disponibilidad.
- Teléfono con cámara IP que ofrezca `/shot.jpg` y `/video`; bot y chat de Telegram para los avisos.
- Modelo YOLOv8n obtenido de Ultralytics y guardado localmente; los pesos y dependencias instaladas se excluyen del repositorio.

## Instalación

Desde PowerShell, en la raíz del repositorio:

```powershell
cd Servidor
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
New-Item -ItemType Directory -Force secrets
cd ..\Interfaz
npm ci
Copy-Item .env.example .env.local
# Solo si se trabajará con Functions o sus emuladores:
npm ci --prefix functions
cd ..
```

Las bibliotecas de IA requieren espacio y ruedas compatibles de PyTorch/OpenCV. No se sustituyeron versiones ni se reinstalaron paquetes durante esta preparación. Completa los ejemplos localmente; no publiques los archivos resultantes.

## Configuración real

### Firmware y HAL

Copia `HAL/config_local.example.py` como `config_local.py` en la placa y completa `WIFI_SSID` y `WIFI_PASSWORD`. Copia los archivos `.py` de `HAL/` a la raíz del ESP32, incluido `main.py`. `HAL/config.py` concentra configuración y tópicos: SDA21/SCL22, DHT11 GPIO15, buzzer GPIO18, ventilador GPIO19, vibrador GPIO13, botón GPIO4 activo bajo y GPS UART2 TX26/RX27 a 9600 baudios. TX del GPS va a RX GPIO27 del ESP32.

### Servidor/.env

- MQTT: `MQTT_BROKER`, `MQTT_PORT`, `MQTT_KEEPALIVE`; hacer coincidir con `HAL/config.py`. La configuración de demostración usa `broker.hivemq.com:1883` sin TLS. Los tópicos `motosos/...` se conservan.
- Firebase: `FIREBASE_DATABASE_URL`, `FIREBASE_CREDENTIALS=secrets/serviceAccountKey.json` y `FIREBASE_STORAGE_BUCKET` si procede. Coloca la cuenta de servicio en `Servidor/secrets/`; no se incluye. Configura permisos y usuarios en tu proyecto antes de operar.
- Telegram: `TELEGRAM_TOKEN` y `TELEGRAM_CHAT_ID`. El notificador usa `sendMessage` y `sendPhoto`; requiere Internet y destinatario configurado.
- Cámara: `CAMERA_BASE_URL` con el origen HTTP del teléfono, sin usuario, contraseña ni ruta. Se derivan `/shot.jpg` y `/video`. Usa `CAMERA_ROTATION` y las variables `MOTOSOS_CAMERA_*` del ejemplo según el montaje y los hosts/puertos permitidos.
- IA: guarda `yolov8n.pt` en `Servidor/` o define `YOLO_MODEL_PATH` con una ruta local. El modelo no está incluido. `PLATE_MODEL_PATH` es opcional; OCR produce candidatas no verificadas.
- Integración: `MOTOSOS_GATEWAY_PORT=8765`, `MOTOSOS_WEB_PORT=5173` por defecto. La interfaz se localiza automáticamente en `../Interfaz`; si usas otra ubicación establece `MOTOSOS_WEB_PATH`. Los servicios web resuelven `../Servidor`, con override `MOTOSOS_BRIDGE_PATH`.

### Interfaz/.env.local

Completa `VITE_FIREBASE_*` con la configuración pública de tu misma aplicación Firebase; establece `VITE_USE_EMULATORS` y `VITE_DATA_MODE` según el entorno. Conserva `VITE_CAMERA_GATEWAY_URL=same-origin` y `VITE_ADMIN_API_URL` vacío como en el ejemplo, para utilizar la integración local prevista. El gateway procesa credenciales únicamente en servidor. El usuario cliente necesita los permisos existentes para consultar vistas y crear solicitudes propias de comando.

`.env.lan.example` conserva la alternativa LAN/HTTPS. Si se usa, completa las rutas de certificado y clave privados fuera del control de versiones. No se desplegaron reglas, Functions ni Hosting en esta preparación.

## Ejecución

Con configuración y dependencias listas, desde la raíz en Windows:

```powershell
.\Servidor\INICIAR_MOTOSOS_BRIDGE.bat
.\Interfaz\INICIAR_MOTOSOS_WEB.bat
```

Los BAT invocan el coordinador `servidor.arranque`, administran identidad de procesos y evitan duplicados. El gateway y el visor se abren bajo los puertos configurados; el coordinador Web abre `/dashboard`. Para detener solo los procesos del proyecto:

```powershell
.\Interfaz\DETENER_MOTOSOS_WEB.bat
.\Servidor\DETENER_MOTOSOS_BRIDGE.bat
```

Para ejecutar servicios Python individualmente, abre terminales independientes en `Servidor/`, activa su `.venv` y utiliza:

```powershell
python -m servidor.mqtt_bridge
python -m servidor.firebase_commands
python -m servidor.emergency_notifier
```

Para la interfaz sin el coordinador: `cd Interfaz` y `npm run dev`; el proxy requiere el gateway correspondiente. `npm run dev:local` delega el arranque completo al coordinador Windows. Evita combinar arranque manual y coordinado sobre los mismos puertos. La compilación es `npm run build`; `npm run preview` sirve la compilación local.

## Verificaciones esenciales

```powershell
cd Servidor
.\.venv\Scripts\python.exe -m unittest discover -s tests -p test_gps_emergencia.py
.\.venv\Scripts\python.exe -m unittest discover -s tests -p test_comunicaciones.py
.\.venv\Scripts\python.exe -m unittest discover -s tests -p test_startup.py
cd ..\Interfaz
npm run build
npm run functions:build
npm test -- tests/device-command-service.test.ts tests/command-ack.test.tsx tests/telemetry-live-state.test.tsx
```

Son verificaciones de código y mocks; no prueban el hardware ni envían avisos reales. Las pruebas de reglas requieren Java 21, Firebase Emulator Suite y los comandos existentes `npm run test:rules`/`npm run test:isolated`; no se ejecutan automáticamente al preparar la entrega. Los comandos de arranque y diagnóstico con acceso Firebase/cámara usan servicios reales y no forman parte de esta validación aislada.

## Encabezados y configuraciones sin comentarios

Los fuentes propios incluyen proyecto, materia, objetivo específico, integrantes y números de control con comentarios válidos para cada lenguaje. Los JSON no admiten esos encabezados: `package*.json` fija scripts/dependencias; `tsconfig*.json` controla TypeScript; `firebase*.json` y `.firebaserc` resuelven emuladores/Hosting/Functions; `database.rules.json` define reglas RTDB; `manifest*.json` define PWA. Sus objetivos se documentan aquí y su sintaxis se conserva. Los lockfiles y recursos binarios no se alteran con comentarios.

## Seguridad y límites

Se excluyen `.env` privados, `config_local.py`, cuentas de servicio, claves, evidencias privadas, modelos, cachés, entornos y dependencias instaladas. Se conservan plantillas sin secretos. El broker público sin TLS sigue siendo una limitación heredada; los umbrales y mediciones son experimentales y el sistema no es un dispositivo médico certificado.

La documentación anterior registra exposición de credenciales durante el desarrollo. Excluirlas de esta versión no las elimina del historial: confirmar la rotación de Wi-Fi, Telegram y cualquier clave comprometida antes de publicar. No se reescribió historial ni se consultó producción. La rama `entrega-final-motosos` conserva el historial Bridge; las ramas `historial-web/*` preservan separadamente el historial Web. No se fusionaron automáticamente historiales no relacionados ni se hizo push.

## Video y repositorio

- [Video demostrativo](https://www.youtube.com/watch?v=hwcKtMKxxhQ)
- [Repositorio existente](https://github.com/alanmcoronado7-wq/SistemasProgramables)

El equipo confirma terminado el video y el montaje final sin protoboard. Reporte Word/PDF concluido en fase 1, sin regenerarlo en estas fases.

## Validación final del proyecto

Durante el cierre de MotoSOS realizamos 52 pruebas automatizadas de Python y 5 pruebas de la aplicación web, obteniendo resultados satisfactorios.

Estas pruebas nos permitieron comprobar distintos aspectos del software después de organizar el repositorio en las carpetas HAL, Servidor e Interfaz.

Como equipo, reconocemos que las pruebas automatizadas no sustituyen las comprobaciones físicas del casco y que todavía existen oportunidades de mejora para futuras versiones.
