# 💍 Marriage Master

Marriage Master es un plugin social que permite a los jugadores casarse entre sí, creando vínculos especiales con beneficios únicos y funcionalidades de pareja.

## 📖 ¿Qué es Marriage Master?

Marriage Master añade un sistema de matrimonios al servidor que incluye:
- 💑 Ceremonias de matrimonio entre jugadores
- 💝 Beneficios especiales para parejas
- 🏠 Sistema de hogar compartido
- 💬 Chat privado de pareja
- 🎁 Regalos y gestos románticos

## 💒 Cómo Casarse

### Proceso de Matrimonio

1. **Proponer matrimonio**
   ```
   /marry <jugador>
   ```
   Envías una propuesta de matrimonio al jugador.

2. **Aceptar la propuesta**
   El otro jugador usa:
   ```
   /marry accept
   ```
   O puede rechazar con:
   ```
   /marry deny
   ```

3. **¡Casados!**
   - Reciben un mensaje de confirmación
   - Todos en el servidor son notificados (opcional)
   - Comienzan a recibir beneficios

### Ejemplo

```
Steve: /marry Alex
[Sistema] Steve te ha propuesto matrimonio! 💍
Alex: /marry accept
🎊 ¡Steve y Alex se han casado! 🎊
```

## 💝 Beneficios de Matrimonio

### Teletransporte a Pareja

```
/marry tp
/marry home
```
Te teletransporta a la ubicación de tu pareja.

**Características:**
- ⏱️ Puede tener cooldown
- 💰 Puede costar dinero/recursos
- ⚠️ Se cancela si recibes daño
- 🔒 Tu pareja debe estar online

### Chat Privado

```
/marry chat <mensaje>
```
Envía mensajes privados solo a tu pareja.

**Alternativa:**
Algunos servidores configuran un prefijo:
```
@mensaje - Se envía solo a tu pareja
```

### Hogar Compartido

```
/marry sethome
```
Establece un hogar de pareja (ambos pueden usar).

```
/marry home
```
Teletransporte al hogar de pareja.

### Regalos y Gestos

```
/marry gift
```
Envía el item en tu mano como regalo a tu pareja.

```
/marry kiss
```
Envía un beso virtual (mensaje + efectos).

```
/marry hug
```
Abraza a tu pareja virtualmente.

## 💔 Divorcio

### Terminar el Matrimonio

```
/marry divorce
```
Inicia el proceso de divorcio.

**Importante:**
- ⚠️ Puede requerir confirmación
- 💔 Ambos jugadores son notificados
- 📊 Se pierden todos los beneficios
- 🏠 El hogar compartido puede perderse

### Proceso

1. Uno de los dos usa `/marry divorce`
2. Sistema pide confirmación
3. Se ejecuta el divorcio
4. Matrimonio termina

**Consejo:** Asegúrate de que realmente quieres divorciarte antes de confirmar.

## 🎮 Comandos Completos

### Comandos Básicos

| Comando | Descripción |
|---------|-------------|
| `/marry <jugador>` | Proponer matrimonio |
| `/marry accept` | Aceptar propuesta |
| `/marry deny` | Rechazar propuesta |
| `/marry divorce` | Divorciarse |

### Comandos de Interacción

| Comando | Descripción |
|---------|-------------|
| `/marry tp` | TP a tu pareja |
| `/marry chat <msg>` | Chat privado |
| `/marry kiss` | Beso virtual |
| `/marry hug` | Abrazo virtual |
| `/marry gift` | Regalar item |

### Comandos de Hogar

| Comando | Descripción |
|---------|-------------|
| `/marry home` | TP a hogar de pareja |
| `/marry sethome` | Establecer hogar |
| `/marry delhome` | Borrar hogar |

### Comandos de Información

| Comando | Descripción |
|---------|-------------|
| `/marry list` | Ver parejas casadas |
| `/marry info <jugador>` | Info de matrimonio |
| `/marry seen` | Última vez online pareja |

## 💕 Características Especiales

### Efectos de Proximidad

Cuando estás cerca de tu pareja:
- ❤️ Corazones de partículas (configurable)
- 💪 Buffs temporales (opcional)
- 🛡️ Protección extra (opcional)

### PvP Protection

Según configuración:
- 🔒 No puedes atacar a tu pareja
- 🛡️ No te pueden atacar juntos (anti-ganking)
- ⚔️ Opcional: Pueden entrenar juntos

### Economía de Pareja

```
/marry money balance - Ver dinero compartido
/marry money deposit <cantidad> - Depositar
/marry money withdraw <cantidad> - Retirar
```

**Banco de pareja** (si está habilitado):
- Cuenta compartida
- Ambos pueden depositar
- Ambos pueden retirar
- Útil para proyectos conjuntos

## 🎨 Personalización

### Apellidos (Si está habilitado)

```
/marry surname <apellido>
```
Establece un apellido de pareja.

**Ejemplos:**
- Steve Smith y Alex Smith
- TuNombre de los Andes
- Pareja González

### Prefijos en Chat

Tu nombre en chat puede mostrar:
```
💑 Steve: Hola!
```
Indicando que estás casado.

## 👥 Casos de Uso

### Para Roleplay

- 👨‍👩‍👧 Familias en el servidor
- 🏰 Reyes y reinas
- 🛡️ Parejas de aventureros
- 🏠 Construir juntos una vida virtual

### Para Gameplay

- 🏗️ Proyectos de construcción en pareja
- ⚔️ Duo PvP con beneficios
- 💰 Compartir recursos eficientemente
- 🗺️ Explorar juntos con TP rápido

### Para Diversión

- 💝 Celebrar relaciones reales
- 🎮 Jugar con amigos cercanos
- 🎭 Agregar narrativa al juego
- 🎉 Eventos de bodas en servidor

## 💡 Consejos y Etiqueta

### Antes de Casarte

1. **Conoce bien a la persona**
   - Juega con ellos un tiempo
   - Asegúrate de confiar
   - Verifica que comparten objetivos

2. **Discute los términos**
   - ¿Compartirán recursos?
   - ¿Construirán juntos?
   - ¿Es solo por beneficios o RP?

3. **Sé honesto**
   - Si es solo por gameplay, dilo
   - Si es RP serio, también
   - Evita malentendidos

### Durante el Matrimonio

1. **Comunícate**
   - Usa el chat privado
   - Coordinen actividades
   - Respeten acuerdos

2. **Comparte equitativamente**
   - Contribuyan ambos al hogar
   - Compartan recursos justamente
   - Trabajen en equipo

3. **Respeta a tu pareja**
   - No abuses de los beneficios
   - No robes del inventario compartido
   - Sé leal en PvP (si aplica)

### Al Divorciarte

1. **Divide recursos**
   - Separen items compartidos
   - Devuelve regalos si es apropiado
   - Sean maduros

2. **Mantén la compostura**
   - No causes drama
   - Sé respetuoso
   - Sigue adelante

## 🎊 Eventos de Boda

Algunos servidores organizan:
- 💒 Ceremonias oficiales
- 🎉 Fiestas de boda
- 🎁 Regalos de la comunidad
- 📸 Screenshots grupales

**Cómo organizar:**
1. Anuncia en chat/Discord
2. Coordina hora con staff
3. Invita a amigos
4. Prepara un lugar bonito
5. ¡Celebra!

## 🚫 Limitaciones

### Restricciones Comunes

- ❌ No puedes estar casado con múltiples personas
- ❌ Ambos jugadores deben estar solteros
- ⏱️ Puede haber cooldown entre matrimonios
- 💰 Puede costar dinero casarse

### Divorcio

- ⏱️ Cooldown antes de volver a casarte
- 💔 Pierdes beneficios inmediatamente
- 🏠 Hogar compartido se puede perder
- 📊 Estadísticas de matrimonio se resetean

## ❓ Preguntas Frecuentes

**P: ¿Puedo casarme con cualquier jugador?**
R: Sí, mientras ambos estén solteros y de acuerdo.

**P: ¿Hay límite de edad en el juego?**
R: No hay restricción, es solo roleplay.

**P: ¿Cuesta dinero casarse?**
R: Puede costar según configuración del servidor.

**P: ¿Puedo casarme con un amigo solo por beneficios?**
R: Sí, está permitido, pero comunícalo claramente.

**P: ¿Qué pasa si mi pareja se va del servidor?**
R: El matrimonio persiste, pero no puedes usar beneficios mientras esté offline.

**P: ¿Puedo tener múltiples esposos/esposas?**
R: No, solo un matrimonio a la vez.

**P: ¿El divorcio es instantáneo?**
R: Sí, una vez confirmado es inmediato.

**P: ¿Pierdo items al divorciarme?**
R: No automáticamente, pero pierdes acceso al hogar/banco compartido.

## 🛠️ Solución de Problemas

### No Puedo Proponer Matrimonio

**Verifica:**
- ¿Ya estás casado?
- ¿La otra persona está casada?
- ¿Tienes permisos?
- ¿Escribiste bien el nombre?

### El TP No Funciona

**Posibles causas:**
- Tu pareja está offline
- Estás en cooldown
- No tienes permisos/dinero
- Tu pareja está en mundo diferente

### Chat Privado No Funciona

**Soluciones:**
- Verifica el comando correcto
- Asegúrate de estar casado
- Tu pareja debe estar online
- Revisa sintaxis del comando

## 🎭 Ideas Creativas

### Proyectos de Pareja

1. **Base compartida** - Construyan juntos
2. **Granja automática** - Proyecto técnico en equipo
3. **Comercio** - Tienda de pareja
4. **Clan/Guild** - Lideren un grupo
5. **Aventuras** - Exploren mazmorras juntos

### Tradiciones

- 📅 Aniversarios virtuales
- 🎁 Intercambio de regalos
- 🏆 Competencias de pareja
- 📖 Diario de aventuras compartido

---

**¡Encuentra tu media naranja en Drxgona MC!** 💑✨
