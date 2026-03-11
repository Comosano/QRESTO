# 🚀 QResto - Roadmap por Fases

## Visión General

Cada fase construye sobre la anterior. Podés detenerte en cualquier fase y seguir operando, o avanzar a la siguiente cuando estés listo.

---

## 🎯 FASE 1: MVP Core - "Operar Hoy"
**Duración estimada:** 1-2 semanas  
**Objetivo:** Tener el restaurante funcionando con lo esencial

### Funcionalidades Incluidas:
- ✅ Apertura de mesa por QR (wa.me links)
- ✅ Menú interactivo en WhatsApp (categorías y productos)
- ✅ Pedidos que se separan automáticamente:
  - 🍳 Comidas → Cocina
  - 🥤 Bebidas → Barra
- ✅ Cuenta automática (suma lo consumido)
- ✅ Llamar camarero (notificación WhatsApp)
- ✅ Cierre de mesa manual (endpoint para caja)
- ✅ Base de datos SQLite simple

### Flujo del Cliente:
```
Escanea QR → Abre WhatsApp → "Abrir mesa 3" → Ve menú 
→ Pide milanesa + coca → Confirma → Recibe "Pedido enviado"
→ Puede llamar camarero → Pide cuenta → Cierra mesa
```

### Para Quién es:
Restaurantes que quieren empezar YA sin complicaciones. El camarero lleva el pago en efectivo/tarjeta manualmente.

---

## 🎯 FASE 2: Lealtad Automática - "Clientes que Vuelven"
**Duración estimada:** 1 semana  
**Objetivo:** Fidelizar clientes sin esfuerzo

### Funcionalidades Nuevas:
- ✅ Identificación automática por número de teléfono
- ✅ Sistema de cashback configurablé (ej: 10% de cada consumo)
- ✅ Mensaje de bienvenida diferenciado para clientes recurrentes
- ✅ "Tenés $X de saldo disponible" al abrir mesa
- ✅ Opción "Usar mi saldo" al pagar
- ✅ Historial de visitas y consumos por cliente

### Flujo del Cliente Recurrente:
```
Escanea QR (misma mesa o diferente) → Sistema reconoce número 
→ "¡Hola Juan! Tenés $450 de saldo" → Puede aplicar descuento
→ Al cerrar mesa, acumula nuevo cashback
```

### Para Quién es:
Restaurantes que quieren incentivar la repetición de clientes sin tarjetas físicas ni apps.

---

## 🎯 FASE 3: Expansión de Canales - "Más Formas de Vender"
**Duración estimada:** 1-2 semanas  
**Objetivo:** Captar clientes que no se sientan en el salón

### Funcionalidades Nuevas:
- ✅ **QR de Solo Menú**: Cliente escanea y ve el menú sin "tomar" la mesa (para llevar/espera)
- ✅ **Sistema de Reservas**: 
  - "Quiero reservar para mañana 20:00, 4 personas"
  - Control de disponibilidad por horario
  - Confirmación/cancelación por WhatsApp
  - Recordatorio automático 2 horas antes
- ✅ **Modalidad Autoservicio Completa**:
  - Cliente pide desde la mesa
  - Cuando está listo, recibe notificación "Tu pedido está listo en mostrador"
  - (Beeper virtual por WhatsApp)

### Flujo Autoservicio:
```
Cliente escanea "Pedido para llevar" → Pide sin abrir mesa 
→ Paga online → Recibe "Listo para retirar" cuando cocina termina
```

### Para Quién es:
Restaurantes con delivery, take-away, o autoservicio. También para gestionar reservas sin atender teléfono.

---

## 🎯 FASE 4: Integraciones y Administración - "Control Total"
**Duración estimada:** 2 semanas  
**Objetivo:** Automatizar pagos y tener visibilidad del negocio

### Funcionalidades Nuevas:
- ✅ **Integración de Pagos**:
  - MercadoPago / Stripe para pagos online
  - Generación de link de pago automático al pedir la cuenta
  - Código QR de pago (el cliente escanea y paga solo)
- ✅ **Google Maps Reviews**:
  - Después del primer pago, el bot pide reseña
  - Link directo a tu ficha de Google Maps
- ✅ **Panel Web de Administración (Dashboard)**:
  - Ver mesas ocupadas en tiempo real
  - Pedidos pendientes por estación
  - Ventas del día/semana/mes
  - Gestión de productos y precios
  - Cierre de caja
  - Estadísticas de clientes frecuentes

### Tecnología Adicional:
- Frontend simple (HTML/JS) o React básico
- Autenticación simple para el dueño/staff

### Para Quién es:
Restaurantes que quieren:
- Reducir trabajo de caja
- Datos para tomar decisiones
- Mejorar reputación online (reseñas)

---

## 🎯 FASE 5: Gamificación y Engagement - "Experiencia Diferencial"
**Duración estimada:** 2-3 semanas  
**Objetivo:** Entretener clientes y aumentar ticket promedio

### Funcionalidades Nuevas:
- ✅ **Juegos Multi-jugador por Mesa**:
  - Trivia de comida/cultura general
  - Ruleta de premios (descuentos, postre gratis, puntos extra)
  - Dados virtuales
- ✅ **QR Compartido**: Todos en la mesa escanean el mismo QR para jugar juntos
- ✅ **Premios Reales**:
  - Los juegos otorgan descuentos aplicables al momento de pagar
  - Leaderboard de mesas (la mesa ganadora se lleva premio)
- ✅ **Cercanía (Workaround WhatsApp)**:
  - Como WhatsApp no permite push proactivo, usamos:
    - Geolocalización vía link (el cliente toca "Estoy cerca" al llegar)
    - Promos programadas ("Hoy 2x1 en pizzas, mostrá este mensaje")

### Flujo de Juego:
```
Clientes esperan pedido → Ven opción "Jugar mientras esperás" 
→ Eligen trivia → Compiten por puntos → Ganador obtiene 10% descuento
→ El descuento se aplica automáticamente al pagar
```

### Para Quién es:
Restaurantes jóvenes, familiares, o que quieren diferenciarse de la competencia.

---

## 📊 Comparativa Rápida

| Fase | Complejidad | Inversión | Impacto en Ventas | Tiempo de Dev |
|------|-------------|-----------|-------------------|---------------|
| 1 - Core | 🟢 Baja | $0 | 🟡 Medio | 1-2 semanas |
| 2 - Lealtad | 🟢 Baja | $0 | 🟢 Alto | 1 semana |
| 3 - Canales | 🟡 Media | $0 | 🟢 Alto | 1-2 semanas |
| 4 - Integraciones | 🟡 Media | $ (comisiones MP) | 🟢 Alto | 2 semanas |
| 5 - Gamificación | 🔴 Alta | $0 | 🟡 Medio | 2-3 semanas |

---

## 🎬 Recomendación de Implementación

### Opción A: "Empezar Ayer" (Recomendada)
1. Implementar **Fase 1** → Empezar a operar
2. Sumar **Fase 2** → Fidelizar clientes temprano
3. Evaluar resultados y decidir entre Fase 3 o 4 según el tipo de restaurante

### Opción B: "Todo en Uno"
Implementar Fases 1-2-3 juntas (4-5 semanas) para lanzamiento completo.

### Opción C: "Enterprise"
Todas las fases incluyendo el Dashboard de Administración (Fase 4).

---

## 📝 Checklist de Decisión

Antes de empezar cada fase, respondé:

- [ ] ¿Tenés claro quién usará el sistema (solo vos, camareros, cajeros)?
- [ ] ¿Querés procesar pagos online o solo gestionarlos manualmente?
- [ ] ¿Tenés beepers físicos o preferís notificaciones WhatsApp?
- [ ] ¿El restaurante es autoservicio, a la carta, o ambos?
- [ ] ¿Cuántas mesas tenés? (afecta la complejidad de reservas)
- [ ] ¿Tenés presupuesto para comisiones de pasarela de pago?

---

## 🚀 Siguiente Paso

**¿Por cuál fase querés empezar?**

- Si querés **empezar a operar esta semana** → Fase 1
- Si ya operás con otra cosa y querés **fidelizar** → Fase 2
- Si querés **reservas y take-away** → Fase 3

**Decidí y empezamos a codear la primera.**