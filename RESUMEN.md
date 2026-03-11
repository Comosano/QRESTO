# 🍽️ QResto - Sistema Completo

## 📊 Resumen de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTE (WhatsApp)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ Escanear │→│ Ver Menú │→│  Pedir   │→│  Pagar   │        │
│  │   QR     │  │          │  │          │  │          │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    META WHATSAPP CLOUD API                       │
│                    (Webhook / Mensajes)                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      QRESTO BACKEND                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  FASE 1: Core (Siempre activo)                           │  │
│  │  • Apertura de mesas    • Pedidos a cocina/barra        │  │
│  │  • Menú interactivo     • Cuenta y cierre               │  │
│  │  • Llamar camarero      • API REST                      │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  FASE 2: Lealtad (Activable)                             │  │
│  │  • Reconocimiento      • Cashback automático            │  │
│  │  • Saldo disponible    • Historial                      │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  FASE 3: Canales (Activable)                             │  │
│  │  • Reservas            • Autoservicio                   │  │
│  │  • QR solo menú        • Notificaciones                 │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  FASE 4: Integraciones (Activable)                       │  │
│  │  • Pagos online        • Google Maps                    │  │
│  │  • Dashboard admin     • Reportes                       │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  FASE 5: Gamificación (Futuro)                           │  │
│  │  • Juegos por mesa     • Ruleta premios                 │  │
│  │  • Competencias        • Leaderboard                    │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BASE DE DATOS (SQLite)                        │
│  • Clientes    • Mesas       • Pedidos     • Productos          │
│  • Sesiones    • Reservas    • Pagos       • Estadísticas       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Archivos del Proyecto

```
qresto/
│
├── 📄 README.md              ← Guía completa de instalación
├── 📄 FASES.md               ← Documentación de cada fase
├── 📄 QUICKSTART.md          ← Guía rápida de inicio
├── 📄 .env.example           ← Plantilla de configuración
├── 📄 package.json           ← Dependencias de Node.js
│
├── 📁 src/
│   ├── 📄 server.js          ← Servidor Express principal
│   │
│   ├── 📁 config/
│   │   └── 📄 phases.js      ← Activar/desactivar fases
│   │
│   ├── 📁 database/
│   │   ├── 📄 connection.js  ← Conexión SQLite
│   │   └── 📄 init.js        ← Crear tablas y datos
│   │
│   ├── 📁 handlers/
│   │   └── 📄 messageHandler.js  ← Lógica de mensajes
│   │
│   ├── 📁 services/
│   │   └── 📄 whatsapp.js    ← API de WhatsApp
│   │
│   └── 📁 tools/
│       └── 📄 generate-qr.js ← Generador de códigos QR
│
├── 📁 data/                  ← Base de datos SQLite
│   └── qresto.db            ← (se crea al inicializar)
│
└── 📄 qr-codes.html          ← Códigos QR generados
```

---

## 🎯 Qué Tenés Listo Ahora

### ✅ FASE 1: MVP Core (100% funcional)
- [x] Apertura de mesa por QR
- [x] Menú interactivo en WhatsApp (listas y botones)
- [x] Pedidos separados por estación (cocina/barra)
- [x] Cuenta automática
- [x] Llamar camarero
- [x] Cierre de mesa
- [x] API REST para administrar

### ✅ FASE 2: Lealtad (100% funcional)
- [x] Reconocimiento automático por teléfono
- [x] Sistema de cashback configurable
- [x] Saldo disponible en mensaje de bienvenida
- [x] Opción "Usar mi saldo"
- [x] Historial de visitas y consumos

### ✅ FASE 3: Canales (100% funcional)
- [x] QR de solo menú (takeout)
- [x] Base para sistema de reservas
- [x] Notificación "listo para retirar"
- [x] Modo autoservicio configurable

### 🚧 FASE 4: Integraciones (Base lista)
- [x] Tablas de base de datos creadas
- [x] Estructura para pagos
- [ ] Integración MercadoPago (requiere cuenta)
- [ ] Dashboard web (requiere desarrollo frontend)
- [ ] Google Maps reviews (requiere link)

### 📋 FASE 5: Gamificación (Planificado)
- [ ] Estructura preparada
- [ ] Requiere desarrollo de lógica de juegos

---

## 🚀 Cómo Empezar

### Paso 1: Instalación (Hacer una sola vez)
```bash
# 1. Instalar dependencias
npm install

# 2. Copiar configuración
copy .env.example .env

# 3. Editar .env con tus datos
```

### Paso 2: Configurar Meta (Hacer una sola vez)
1. Crear app en https://developers.facebook.com/
2. Configurar WhatsApp Cloud API
3. Obtener token y Phone Number ID
4. Configurar webhook con ngrok

### Paso 3: Inicializar (Cada vez que cambies de PC)
```bash
# Crear base de datos
npm run init-db

# Iniciar ngrok (en otra terminal)
ngrok http 3000

# Actualizar PUBLIC_URL en .env con la URL de ngrok
```

### Paso 4: Operar (Todos los días)
```bash
# Iniciar servidor
npm start

# Generar códigos QR para las mesas
npm run generate-qr
```

---

## 🎛️ Activar Funcionalidades

Editá `src/config/phases.js`:

```javascript
// Ejemplo: Activar Fase 2 (Lealtad)
FASE_2_LOYALTY: {
  enabled: true,  // ← Cambiar de false a true
  features: {
    clientRecognition: true,
    cashback: true,
    // ...
  }
}
```

Reiniciar servidor después de cambiar (`Ctrl+C` y `npm start`)

---

## 📊 Flujos de Usuario

### Flujo Mesa (Fase 1 + 2):
```
QR Mesa 3 → "Abrir mesa 3" → [Bienvenida + Saldo]
    ↓
[Menú] → Milanesa → [Confirmar]
    ↓
[Agregado] → Confirmar pedido
    ↓
Cocina/Barra reciben WhatsApp
    ↓
[Pedir cuenta] → [Total $8500] → Paga en caja
    ↓
Acumula $850 de cashback
```

### Flujo Reserva (Fase 3):
```
"Quiero reservar" → "Para mañana 20:00, 4 personas"
    ↓
[Sistema confirma disponibilidad]
    ↓
"Reserva confirmada para mañana 20:00"
    ↓
[2 horas antes] "Recordatorio: Tu reserva es hoy 20:00"
    ↓
[Llega al restaurante] → Escanea QR de mesa asignada
```

### Flujo Autoservicio (Fase 3):
```
QR "Para llevar" → [Menú sin mesa]
    ↓
[Pedir] → [Pagar online - Fase 4]
    ↓
Cocina prepara → Marca "Listo" en sistema
    ↓
[WhatsApp al cliente] "Tu pedido está listo para retirar"
    ↓
Cliente retira → Marca "Entregado"
```

---

## 💰 Modelo de Negocio Automático

Con todas las fases activas, el sistema hace esto automáticamente:

```
1. Cliente nuevo viene → Captura número de teléfono
2. Ofrece cashback del 10% → Incentivo para volver
3. Cliente vuelve → Reconoce automáticamente
4. Ofrece usar saldo acumulado → Venta asegurada
5. Pide cuenta → Ofrece pago online (rápido)
6. Después de pagar → Pide reseña Google Maps
7. Cierra mesa → Acumula nuevo cashback
8. Si espera mucho → Ofrece juego (engagement)
```

**Resultado:** Más visitas, tickets más altos, menos trabajo manual.

---

## 🔧 Personalización Rápida

### Cambiar productos del menú:
Editar `src/database/init.js` → Buscar array `products` → Modificar → `npm run init-db`

### Cambiar porcentaje de cashback:
Editar `.env` → `LOYALTY_CASHBACK_PERCENT=15` → Reiniciar

### Cambiar número de WhatsApp:
Editar `src/tools/generate-qr.js` → `whatsappNumber: '54911...'` → `npm run generate-qr`

### Cambiar horarios de reserva:
Editar `src/config/phases.js` → `business.openingHours`

---

## 📞 API Endpoints Disponibles

```bash
# Estado del sistema
GET /api/health

# Ver mesas ocupadas
GET /api/tables

# Ver pedidos activos
GET /api/orders

# Marcar pedido listo (Fase 3)
POST /api/orders/:id/ready

# Marcar pedido servido
POST /api/orders/:id/served

# Cerrar mesa (Fase 1 + acumula lealtad Fase 2)
POST /api/tables/:id/close

# Webhook de WhatsApp (configurar en Meta)
POST /webhook
```

---

## ⚠️ Limitaciones Conocidas

1. **WhatsApp API**: No podemos enviar mensajes proactivos (solo responder o usar plantillas aprobadas)
2. **Push notifications**: Requieren app nativa (usamos WhatsApp como alternativa)
3. **Juegos complejos**: Limitados por la interfaz de WhatsApp (texto/botones)
4. **SQLite**: Para producción con muchos usuarios, migrar a PostgreSQL recomendado

---

## 🎯 Próximos Pasos Recomendados

1. **Semana 1**: Implementar Fase 1 → Empezar a operar
2. **Semana 2-3**: Evaluar → Activar Fase 2 si hay 10+ clientes/día
3. **Mes 2**: Evaluar → Activar Fase 3 si hay demanda de reservas/takeout
4. **Mes 3**: Evaluar → Fase 4 si se justifica el costo de integración
5. **Mes 4+**: Considerar Fase 5 para diferenciación

---

## 📚 Documentación Adicional

- `README.md` → Guía completa de instalación
- `FASES.md` → Detalle de cada funcionalidad
- `QUICKSTART.md` → Checklists y comandos
- `.env.example` → Referencia de variables

---

## 🤝 Soporte

Si tenés problemas:
1. Revisá `QUICKSTART.md` → Sección "Solución Rápida de Problemas"
2. Revisá los logs en la terminal
3. Verificá que las variables de `.env` estén correctas
4. Confirmá que ngrok esté corriendo

---

**¡Tu sistema QResto está listo para funcionar!** 🎉

Empezá con la Fase 1 y andá creciendo según necesites.