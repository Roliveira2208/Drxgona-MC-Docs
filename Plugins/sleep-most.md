# 🌙 Sleep Most

Sleep Most es un plugin que moderniza el sistema de sueño de Minecraft, permitiendo que solo un porcentaje de jugadores necesiten dormir para pasar la noche, en lugar de requerir que todos duerman.

## 📖 ¿Qué es Sleep Most?

En Minecraft vanilla, **TODOS** los jugadores deben estar en una cama para que pase la noche. Sleep Most cambia esto para que:
- Solo un **porcentaje** de jugadores necesiten dormir
- El resto puede seguir jugando si quiere
- Hace que dormir sea más práctico en servidores multiplayer

## 🎯 Cómo Funciona

### Sistema de Porcentaje

El servidor está configurado con un porcentaje (por ejemplo, 50%):
- Si hay **10 jugadores** online
- Solo **5 necesitan dormir** (50%)
- Cuando 5 duermen, pasa la noche para todos

### Votación Visual

Cuando alguien se acuesta:
```
💤 Steve se fue a dormir (1/5)
💤 Alex se fue a dormir (2/5)
💤 Notch se fue a dormir (3/5)
...
⏰ ¡Pasando la noche! (5/5)
```

Todos los jugadores ven:
- Cuántos están durmiendo
- Cuántos faltan
- Progreso en tiempo real

## 💤 Mecánicas de Sueño

### Pasar la Noche

Cuando se alcanza el porcentaje:
1. ⚡ **Animación rápida** - La noche pasa rápidamente
2. ☀️ **Amanece** - Todos despiertan en la mañana
3. 💬 **Mensaje** - Notifica que la noche pasó

### Mantener la Noche

Si no duermen suficientes jugadores:
- La noche continúa normalmente
- Phantoms pueden spawnear
- Mobs hostiles siguen presentes

## 🎨 Características Visuales

### Mensajes en Chat

**Cuando alguien duerme:**
```
💤 [Player] se fue a dormir (3/8)
```

**Cuando alguien se levanta:**
```
😴 [Player] dejó de dormir (2/8)
```

**Cuando pasa la noche:**
```
⏰ ¡Buenos días! La noche ha pasado.
```

### Animaciones

Dependiendo de la configuración:
- **Cielo oscureciéndose rápidamente**
- **Transición suave** a día
- **Efectos de partículas** (opcional)
- **Sonidos personalizados** (opcional)

## 💡 Consejos y Estrategias

### Para Dormir Eficientemente

1. **Comunícate en chat**
   ```
   "¿Alguien va a dormir?"
   "Voy a mi cama"
   "Duerman pls, faltan 2"
   ```

2. **Ten camas estratégicas**
   - Cama en tu base principal
   - Cama en tu mina
   - Cama en puntos de expedición

3. **Coordina con el equipo**
   - Si estás en grupo, uno puede quedarse vigilando
   - Los demás duermen
   - Turnos rotativos

### Para Quienes No Quieren Dormir

Si prefieres seguir jugando:
- ✅ Está permitido, solo necesita el porcentaje
- ✅ Puedes seguir minando, crafteando
- ✅ La noche pasará si otros duermen
- ⚠️ Ten cuidado con mobs si estás afuera

### Situaciones Especiales

**Farming nocturno:**
- Si necesitas farming de mobs nocturnos
- Comunica en chat que no duerman
- Los demás entenderán

**Construcción nocturna:**
- Puedes construir de noche sin problema
- Si otros duermen, no te afecta mucho
- Solo se acelera el tiempo

**Exploración:**
- Ten cuidado si estás lejos
- Lleva cama contigo si es posible
- O espera que otros duerman

## 🔔 Comandos

### Comandos de Jugador

```
/sleep - Ver información de sueño
/sleep status - Ver cuántos están durmiendo
/sleep skip - Votar para saltear (si está habilitado)
```

### Información

El plugin muestra automáticamente:
- Contador de jugadores durmiendo
- Progreso hacia el porcentaje necesario
- Tiempo restante (si aplica)

## ⚙️ Configuración del Servidor

El servidor puede tener configurado:

**Porcentaje requerido:**
- 25% - Solo una cuarta parte necesita dormir
- 50% - Mitad del servidor (común)
- 75% - Mayoría debe dormir
- 100% - Todos deben dormir (como vanilla)

**Otras opciones:**
- ⏰ Tiempo de animación de noche
- 💬 Mensajes personalizados
- 🎨 Efectos visuales
- 🔊 Sonidos de sueño

## 🌟 Beneficios del Sistema

### Para Jugadores Casuales

- ✅ No necesitas coordinar con todos
- ✅ Puedes dormir incluso si hay gente AFK
- ✅ Más flexible y práctico

### Para Servidores Grandes

- ✅ No necesitas que 20+ jugadores duerman
- ✅ Más fácil pasar la noche
- ✅ Menos molestias por gente ocupada

### Para Equipos

- ✅ Algunos vigilan, otros descansan
- ✅ Turnos de guardia posibles
- ✅ Mayor cooperación

## 🎮 Estrategias de Grupo

### Equipo de 4 Jugadores (50%)

**Opción 1: Turnos**
- 2 duermen, 2 vigilan
- Rotan cada noche

**Opción 2: Roles**
- Mineros: Duermen (están bajo tierra igual)
- Hunters: No duermen (quieren mobs)

### Servidor Completo

**Sistema de votación:**
```
Jugador 1: "¿Dormimos?"
Jugador 2: "Sí"
Jugador 3: "Ok"
Jugador 4: "Dale"
[4 de 8 duermen = pasa la noche]
```

## 📊 Estadísticas y Contadores

### Información Mostrada

Durante la votación de sueño:
```
━━━━━━━━━━━━━━━━━━━
🌙 Votación de Sueño
━━━━━━━━━━━━━━━━━━━
💤 Durmiendo: 6/10
📊 Requerido: 5/10 (50%)
✅ ¡La noche pasará pronto!
━━━━━━━━━━━━━━━━━━━
```

## 🚫 Casos Especiales

### Jugadores AFK

- Los AFK no cuentan para el porcentaje (configuración común)
- Solo jugadores activos cuentan
- Evita que el AFK bloquee el sueño

### Mundos Específicos

El plugin puede estar configurado para:
- ✅ Funcionar solo en el Overworld
- ❌ No funcionar en Nether/End
- 🌍 Cada mundo con su propio porcentaje

### Phantoms

**Con Sleep Most:**
- Si duermes ocasionalmente, no aparecen
- Phantoms solo aparecen tras 3+ días sin dormir
- Más fácil evitarlos que en vanilla

## 💬 Frases Comunes del Plugin

```
"💤 Solo faltan 2 jugadores para pasar la noche"
"⏰ ¡Buenos días Drxgatha!"
"🌙 Steve quiere dormir"
"😴 La votación de sueño ha terminado"
"⭐ Noche saltada exitosamente"
```

## ❓ Preguntas Frecuentes

**P: ¿Qué porcentaje usa Drxgatha?**
R: Consulta con el staff, usualmente es 50%.

**P: ¿Cuenta la gente AFK?**
R: Generalmente no, solo jugadores activos.

**P: ¿Puedo dormir en el Nether?**
R: No, las camas explotan en el Nether (mecánica vanilla).

**P: ¿Se resetea mi spawn al dormir?**
R: Sí, como en vanilla, tu spawn se actualiza.

**P: ¿Funciona con comandos de sleep?**
R: Depende del servidor, puede haber comandos adicionales.

**P: ¿Se pueden desactivar los mensajes?**
R: Individualmente no, pero el servidor puede configurarlo.

**P: ¿Qué pasa si me levanto de la cama?**
R: El contador disminuye, puede que ya no alcance el porcentaje.

## 🎯 Mejores Prácticas

### Para la Comunidad

1. **Sé considerado**
   - Si ves que faltan pocos, considera dormir
   - No hagas que esperen mucho

2. **Comunica**
   - Di si no vas a dormir y por qué
   - Avisa si necesitas que no duerman

3. **Coordina**
   - Pregunta antes de decisiones que afecten a todos
   - Trabaja en equipo

### Para Farms

**Mob farms nocturnas:**
- Comunica que estás farmeando
- Pide que no duerman por un rato
- Compensa ayudando luego

**Automáticas:**
- Las farms automáticas no se afectan
- Considera si la noche importa para tu diseño

## 🔧 Solución de Problemas

### No Pasa la Noche

**Verifica:**
- ¿Se alcanzó el porcentaje requerido?
- ¿Todos están en camas válidas?
- ¿Hay mobs cerca impidiendo el sueño?
- ¿El clima está despejado? (tormentas previenen sueño)

### Mensajes No Aparecen

- Puede estar en otro canal de chat
- Revisa configuración de chat
- El plugin puede tener mensajes deshabilitados

### Animación Rara

- Normal en algunos casos
- Puede ser lag del servidor
- Generalmente se arregla solo

---

**¡Dulces sueños en Drxgatha!** 🌙✨
