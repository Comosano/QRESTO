# 🚀 Guía Rápida - QResto

Empezá a operar en minutos con esta guía paso a paso.

---

## ⚡ Inicio Express (5 minutos)

Si ya tenés todo instalado y querés empezar rápido:

```bash
# 1. Iniciar base de datos (solo la primera vez)
npm run init-db

# 2. Iniciar ngrok (en otra terminal)
ngrok http 3000

# 3. Copiar la URL de ngrok a tu .env (PUBLIC_URL)
# 4. Iniciar servidor
npm start

# 5. Probar
# Envia WhatsApp a tu número: "Abrir mesa 1"
```

---

## 📋 Checklist por Fase

### ✅ FASE 1: MVP Core (Empezá acá)

Para empezar a operar HOY, necesitás:

- [ ] Node.js instalado
- [ ] Cuenta Meta Developers creada
- [ ] Token de WhatsApp configurado en `.env`
- [ ] ngrok instalado y corriendo
- [ ] Webhook configurado en Meta
- [ ] Base de datos inicializada (`npm run init-db`)
- [ ] Servidor iniciado (`npm start`)
- [ ] Enviaste mensaje de prueba y funcionó

**Tiempo estimado:** 1-2 horas la primera vez, 5 minutos después

---

### 💎 FASE 2: Lealtad (Activar cuando quieras fidelizar)

Además de lo anterior:

- [ ] Cambiar `FASE_2_LOYALTY.enabled` a `true`
- [ ] Configurar `LOYALTY_CASHBACK_PERCENT` en `.env` (ej: 10)
- [ ] Reiniciar servidor
- [ ] Probar: abrir mesa con mismo número → debería reconocerte

**Tiempo estimado:** 5 minutos

---

### 📱 FASE 3: Reservas y Autoservicio

Además de lo anterior:

- [ ] Cambiar `FASE_3_CHANNELS.enabled` a `true`
- [ ] Configurar `business.isAutoservicio` según tu modelo
- [ ] Configurar `business.openingHours` con tus horarios
- [ ] Generar QR adicional para "solo menú": `npm run generate-qr`
- [ ] Reiniciar servidor

**Tiempo estimado:** 15 minutos

---

### 💳 FASE 4: Pagos y Admin

Además de lo anterior:

- [ ] Crear cuenta en MercadoPago/Stripe
- [ ] Obtener credenciales de API
- [ ] Configurar `MP_ACCESS_TOKEN` en `.env`
- [ ] Cambiar `FASE_4_INTEGRATIONS.enabled` a `true`
- [ ] Reiniciar servidor

**Tiempo estimado:** 30 minutos (depende de la aprobación de la cuenta)

---

## 🔧 Comandos Útiles

```bash
# Instalar todo
npm install

# Crear/resetear base de datos
npm run init-db

# Iniciar servidor
npm start

# Iniciar en modo desarrollo (se reinicia solo al cambiar archivos)
npm run dev

# Generar códigos QR
npm run generate-qr

# Ver estado del sistema
curl http://localhost:3000/api/health
```

---

## 🐛 Solución Rápida de Problemas

### "No funciona el webhook"
1. ¿Está corriendo ngrok? → Ejecutá `ngrok http 3000`
2. ¿Cambió la URL de ngrok? → Actualizala en Meta Developer Console
3. ¿El token de verificación coincide? → Compará `.env` con Meta

### "No llegan mensajes de WhatsApp"
1. ¿El token de acceso es válido? → Probalo en Meta Console
2. ¿El número de teléfono está verificado? → Verificá en Meta
3. ¿El servidor está corriendo? → Revisá `http://localhost:3000/api/health`

### "Error en la base de datos"
1. ¿Existe la carpeta `data/`? → Creala manualmente
2. ¿Corriste `npm run init-db`? → Ejecutalo
3. ¿Hay error de permisos? → Ejecutá como administrador

### "No reconoce al cliente recurrente"
1. ¿Activaste Fase 2? → `FASE_2_LOYALTY.enabled: true`
2. ¿Reiniciaste el servidor? → `Ctrl+C` y `npm start`
3. ¿Usaste el mismo número de teléfono? → Verificá el número

---

## 📝 Archivos Importantes

| Archivo | Para qué sirve | Cuándo editarlo |
|---------|----------------|-----------------|
| `.env` | Configuración secreta | Siempre que cambies tokens o URLs |
| `src/config/phases.js` | Activar funcionalidades | Cuando querés activar una fase |
| `src/database/init.js` | Estructura y datos iniciales | Para cambiar productos del menú |
| `FASES.md` | Documentación de fases | Para entender qué incluye cada una |
| `src/tools/generate-qr.js` | Config de códigos QR | Para cambiar tu número de WhatsApp |

---

## 🎯 Decisiones Rápidas

### "¿Por dónde empiezo?"
→ **Fase 1**. Es la base. Todo lo demás se construye sobre eso.

### "¿Cuándo activo la Fase 2 (Lealtad)?"
→ Cuando tengas **10 clientes o más** por día. Antes no tiene sentido.

### "¿Necesito Fase 3 (Reservas)?"
→ Sí, si:
- Tu restaurante se llena y tenés lista de espera
- Tenés mesas para grupos grandes
- Querés reducir llamadas telefónicas

### "¿Necesito Fase 4 (Pagos online)?"
→ Sí, si:
- Querés reducir trabajo de caja
- Tenés mucho tráfico y las filas son largas
- Ofrecés delivery/take-away

### "¿Cuándo viene Fase 5 (Juegos)?"
→ Cuando el negocio esté estable y quieras diferenciarte de la competencia.

---

## 📞 Flujos de Mensajes de Prueba

### Flujo básico (Fase 1):
```
Cliente → "Abrir mesa 1"
Bot → [Menú]
Cliente → [Selecciona Milanesa]
Bot → [Confirma cantidad]
Cliente → [Confirma pedido]
Bot → "Pedido enviado a cocina"
Cocina → Recibe notificación WhatsApp
```

### Flujo con lealtad (Fase 2):
```
Cliente (mismo número) → "Abrir mesa 2"
Bot → "¡Hola de vuelta! Tenés $450 de saldo"
Cliente → [Usa saldo al pagar]
Cierre → Acumula nuevo cashback
```

### Flujo autoservicio (Fase 3):
```
Cliente → Escanear QR "Para llevar"
Bot → Modo "takeout" (sin mesa)
Cliente → Pide y paga
Cocina → Prepara
Cocina → Marca "listo" en sistema
Bot → "Tu pedido está listo para retirar"
```

---

## 💡 Tips

1. **Empezá simple**: No actives todo de una. Probá Fase 1 primero.

2. **Testeá con amigos**: Antes de ponerlo en producción, hacé que 3-4 amigos prueben todo el flujo.

3. **Tené paciencia con Meta**: La aprobación de la cuenta de WhatsApp Business puede tardar 1-2 días.

4. **Backup de la base de datos**: La base SQLite es un archivo. Hacé copias de `data/qresto.db` regularmente.

5. **Monitoreá los logs**: Si algo no funciona, los mensajes de error en la terminal son tu mejor amigo.

6. **Usá la API para administrar**: Aprendé a usar los endpoints `/api/tables`, `/api/orders`, etc. Son útiles para gestionar.

---

**¿Listo para empezar?** Seguí el orden de las fases y vas a tener tu sistema funcionando en pocas horas. 🚀