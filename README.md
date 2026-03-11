# 🍽️ QResto - Sistema Gastronómico por WhatsApp

Sistema completo para restaurantes que permite a los clientes escanear QR, ver el menú, hacer pedidos y pagar, todo a través de WhatsApp.

## 🚀 Estructura por Fases

QResto está diseñado para crecer con tu negocio. Podés empezar con lo básico e ir agregando funcionalidades:

| Fase | Funcionalidad | Complejidad | Estado |
|------|---------------|-------------|--------|
| **1** | MVP Core - Operar hoy | 🟢 Baja | ✅ Lista |
| **2** | Lealtad y Fidelización | 🟢 Baja | ✅ Lista |
| **3** | Reservas y Autoservicio | 🟡 Media | ✅ Lista |
| **4** | Pagos Online y Dashboard | 🟡 Media | 🚧 Base lista |
| **5** | Gamificación | 🔴 Alta | 📋 Planificada |

👉 **Ver detalle completo en [`FASES.md`](FASES.md)**

## 📋 Requisitos Previos

1. **Node.js** (versión 18 o superior) - Descarga de https://nodejs.org/
2. **Cuenta de desarrollador de Meta** - https://developers.facebook.com/
3. **ngrok** - Para exponer tu servidor local (https://ngrok.com/)
4. **Un número de teléfono de WhatsApp Business**

## 🚀 Instrucciones de Instalación

### Paso 1: Instalar Node.js

1. Ve a https://nodejs.org/
2. Descarga la versión LTS (Long Term Support)
3. Instálala con las opciones por defecto
4. Verifica la instalación abriendo CMD o PowerShell y ejecutando:
   ```
   node --version
   npm --version
   ```

### Paso 2: Preparar el proyecto

1. Crea una carpeta para el proyecto:
   ```
   mkdir qresto
   cd qresto
   ```

2. Copia todos los archivos del proyecto en esta carpeta manteniendo la estructura:
   ```
   qresto/
   ├── package.json
   ├── .env.example
   ├── src/
   │   ├── server.js
   │   ├── database/
   │   │   ├── connection.js
   │   │   └── init.js
   │   ├── handlers/
   │   │   └── messageHandler.js
   │   └── services/
   │       └── whatsapp.js
   └── data/
   ```

3. Crea la carpeta `data`:
   ```
   mkdir data
   ```

### Paso 3: Instalar dependencias

En la carpeta del proyecto, ejecuta:
```
npm install
```

Esto instalará todas las librerías necesarias:
- **express**: El servidor web
- **sqlite3**: La base de datos
- **axios**: Para llamar a la API de WhatsApp
- **dotenv**: Para manejar variables de configuración

### Paso 4: Configurar variables de entorno

1. Copia el archivo de ejemplo:
   ```
   copy .env.example .env
   ```

2. Abre `.env` en un editor de texto y completa:

   ```
   WHATSAPP_ACCESS_TOKEN=tu_token_aqui
   WHATSAPP_PHONE_NUMBER_ID=tu_phone_number_id
   WEBHOOK_VERIFY_TOKEN=un_token_secreto_que_elijas
   PUBLIC_URL=url_de_ngrok
   ```

### Paso 5: Crear cuenta en Meta Developers

Sigue estas instrucciones paso a paso:

#### 5.1 Registrarte
1. Ve a https://developers.facebook.com/
2. Inicia sesión con tu cuenta de Facebook personal
3. Haz clic en "Get Started" o "Comenzar"
4. Completa tu perfil de desarrollador

#### 5.2 Crear una App
1. Haz clic en "Create App" o "Crear App"
2. Selecciona el tipo **"Business"**
3. Completa:
   - **App Name**: `QResto WhatsApp`
   - **App Contact Email**: tu email
4. Haz clic en "Create App"
5. (Te pedirá verificación con código enviado a tu email)

#### 5.3 Agregar WhatsApp
1. En el panel de tu app, busca **"WhatsApp"** en "Add a product"
2. Haz clic en **"Set Up"**

#### 5.4 Obtener credenciales
En la pantalla de configuración de WhatsApp, anota:

1. **Phone Number ID** (arriba a la derecha)
   - Es un número largo como: `123456789012345`
   - Pégalo en tu `.env` como `WHATSAPP_PHONE_NUMBER_ID`

2. **Access Token** (temporal para pruebas):
   - En "Access tokens", copia el token
   - Pégalo en tu `.env` como `WHATSAPP_ACCESS_TOKEN`
   - ⚠️ Este token dura 24 horas. Para producción necesitas uno permanente.

#### 5.5 Token permanente (recomendado)
Para un token que no expire:
1. Ve a **Business Settings**: https://business.facebook.com/settings
2. Selecciona tu Business Account
3. Ve a **System Users** → **Add**
4. Crea un usuario (ej: "QResto Bot")
5. Asigna permisos de **WhatsApp Business Management**
6. Genera el token y selecciona tu app
7. Copia ese token largo a tu `.env`

#### 5.6 Configurar número de teléfono
1. En WhatsApp API Setup, en "From": selecciona tu número de WhatsApp Business
2. Si no tienes uno, puedes usar el número de prueba que te da Meta
3. En "To": ingresa tu número personal para enviar mensajes de prueba

### Paso 6: Inicializar la base de datos

Ejecuta:
```
npm run init-db
```

Verás mensajes confirmando la creación de tablas e inserción de datos de ejemplo.

### Paso 7: Instalar y configurar ngrok

ngrok expone tu servidor local a internet para que Meta pueda enviar webhooks.

1. Descarga ngrok de https://ngrok.com/download
2. Descomprime el archivo
3. Abre una terminal **nueva** y navega a donde descomprimiste ngrok
4. Ejecuta (reemplaza `3000` si usaste otro puerto):
   ```
   ngrok http 3000
   ```
5. Verás una URL como: `https://abcd1234.ngrok-free.app`
6. Copia esa URL a tu `.env` en `PUBLIC_URL`
7. **IMPORTANTE**: Esta URL cambia cada vez que reiniciás ngrok. Para desarrollo local, podés usar la misma sesión de ngrok mientras estás trabajando.

### Paso 8: Configurar el webhook en Meta

1. En tu app de Meta (developers.facebook.com), ve a WhatsApp → Configuration
2. En **Webhook**, haz clic en **Edit**
3. Completa:
   - **Callback URL**: `https://tu-url-ngrok.ngrok-free.app/webhook`
   - **Verify Token**: El mismo que pusiste en `.env` como `WEBHOOK_VERIFY_TOKEN`
4. Haz clic en **Verify and Save**
5. En **Webhook Fields**, haz clic en **Manage** y selecciona:
   - ✅ `messages`
6. Guarda

### Paso 9: Iniciar el servidor

En la terminal del proyecto:
```
npm start
```

Deberías ver:
```
🚀 Servidor iniciado en puerto: 3000
📡 Webhook URL: http://localhost:3000/webhook
```

## 🧪 Pruebas

### Probar con Postman o navegador:
1. Abre: `http://localhost:3000/api/health`
2. Deberías ver: `{"status":"ok",...}`

### Probar el webhook:
1. Envía un mensaje de WhatsApp al número de tu negocio
2. Escribe: `Abrir mesa 1`
3. En tu terminal deberías ver el mensaje entrando

---

## ⚡ Activar Fases (Funcionalidades)

Por defecto, solo la **Fase 1** está activa. Para activar más funcionalidades:

### 1. Editar configuración de fases

Abre `src/config/phases.js` y cambia `enabled: false` a `enabled: true`:

```javascript
// 💎 FASE 2: Lealtad y Fidelización
FASE_2_LOYALTY: {
  enabled: true,  // ← Cambiar a true
  features: {
    clientRecognition: true,
    cashback: true,
    // ...
  }
},
```

### 2. Fases disponibles:

**Fase 2 - Lealtad:**
- ✅ Reconoce clientes recurrentes
- ✅ Acumula cashback automático
- ✅ Muestra saldo disponible
- Activa con: `FASE_2_LOYALTY.enabled: true`

**Fase 3 - Canales:**
- ✅ QR de solo menú (para llevar)
- ✅ Sistema de reservas
- ✅ Notificación "listo para retirar"
- Activa con: `FASE_3_CHANNELS.enabled: true`
- También configurar: `business.isAutoservicio: true` (si aplica)

**Fase 4 - Integraciones:**
- 🚧 Pagos online (requiere cuenta MercadoPago/Stripe)
- 🚧 Panel de administración
- Activa con: `FASE_4_INTEGRATIONS.enabled: true`

### 3. Reiniciar servidor

Después de cambiar la configuración:
```
Ctrl+C (para detener)
npm start
```

---

## 📱 Flujo del Cliente

1. **El cliente escanea el QR** de la mesa → Abre WhatsApp con "Abrir mesa X"
2. **Envía el mensaje** → El sistema:
   - Registra la mesa ocupada
   - Identifica al cliente (o crea uno nuevo)
   - Envía menú interactivo
3. **El cliente selecciona productos** → Se agregan al pedido
4. **Confirma el pedido** → Se notifica a cocina/barra
5. **Puede llamar al camarero** en cualquier momento
6. **Pide la cuenta** → Ve el total y opciones de pago
7. **Al cerrar la mesa** → Acumula puntos de lealtad

## 🔔 Notificaciones a Staff

Configura estos números en tu `.env`:

```
KITCHEN_PHONE=+54911XXXXXXXX
BAR_PHONE=+54911XXXXXXXX
CASHIER_PHONE=+54911XXXXXXXX
```

El sistema enviará mensajes de WhatsApp a estos números según corresponda.

## 📊 API Endpoints

| Endpoint | Método | Descripción |
|----------|--------|-------------|
| `/webhook` | GET | Verificación de Meta |
| `/webhook` | POST | Recibir mensajes |
| `/api/health` | GET | Estado del sistema |
| `/api/tables` | GET | Listar mesas |
| `/api/orders` | GET | Pedidos activos |
| `/api/orders/:id/ready` | POST | Pedido listo (autoservicio) |
| `/api/orders/:id/served` | POST | Pedido servido |
| `/api/tables/:id/close` | POST | Cerrar mesa |

## 🛠️ Personalización

### Agregar productos al menú

Edita `src/database/init.js` en la sección `seedDatabase()` y agrega productos al array `products`.

### Cambiar porcentaje de lealtad

En tu `.env`:
```
LOYALTY_CASHBACK_PERCENT=10
```

### Cambiar nombre del restaurante

En tu `.env`:
```
RESTAURANT_NAME=Tu Restaurante
```

## 🚀 Despliegue en Producción

Para un ambiente de producción real:

1. **Servidor**: Usa un VPS (DigitalOcean, AWS, Vercel, Railway, etc.)
2. **Base de datos**: Considera migrar de SQLite a PostgreSQL
3. **Dominio propio**: Configura un dominio en lugar de ngrok
4. **SSL**: Asegúrate de usar HTTPS
5. **Variables de entorno**: Configura correctamente en el servidor

## 🆘 Solución de Problemas

### "Error: Cannot find module"
Ejecuta: `npm install`

### "Webhook verification failed"
- Verifica que el `WEBHOOK_VERIFY_TOKEN` coincida en `.env` y en Meta
- Asegúrate de que ngrok esté corriendo
- Verifica que la URL en Meta incluya `/webhook` al final

### "No llegan mensajes"
- Verifica que el token de acceso sea válido
- Confirma que el `PHONE_NUMBER_ID` sea correcto
- Revisa los logs del servidor

### "SQLite error"
- Asegúrate de que la carpeta `data/` exista
- Ejecuta `npm run init-db` de nuevo

## 📞 Soporte

Si tenés dudas o problemas:
1. Revisá los logs en la terminal
2. Verificá que todas las variables de `.env` estén completas
3. Confirmá que ngrok esté corriendo y la URL sea la correcta en Meta

---

**¡Listo! Tu sistema QResto está configurado y funcionando.** 🎉