# 🗑️ WorldListTrashCan

WorldListTrashCan es un plugin de optimización que mantiene el servidor funcionando de manera eficiente mediante la limpieza automática de entidades, items y optimización general del rendimiento.

## 📖 ¿Qué es WorldListTrashCan?

WorldListTrashCan se encarga de:
- 🗑️ Limpiar items del suelo automáticamente
- 👾 Gestionar población de mobs
- ⚡ Optimizar el rendimiento del servidor
- 🔄 Limpieza programada de entidades
- 📊 Reducir lag del servidor

## 🎯 Funciones Principales

### Limpieza de Items

**Items en el Suelo:**
- Los items caídos se eliminan después de cierto tiempo
- Previene acumulación excesiva
- Mejora rendimiento del servidor

**Tiempo de vida típico:**
- ⏱️ Items normales: 5-10 minutos
- ⏱️ Items raros: Pueden durar más
- ⏱️ Items en chunks cargados: Se priorizan

### Gestión de Mobs

**Control de población:**
- Limita cantidad de mobs por chunk
- Previene granjas excesivas
- Mantiene balance del juego

**Tipos de mobs gestionados:**
- 🐔 Animales pasivos
- 👾 Mobs hostiles
- 🐺 Mobs neutrales
- 💧 Entidades especiales

### Limpieza Automática

**Programada:**
```
⚠️ Limpieza en 5 minutos
⚠️ Limpieza en 1 minuto
🗑️ Limpiando mundo...
✅ Se eliminaron 234 entidades
```

**Frecuencia:**
- Cada 10-30 minutos (configurable)
- Advertencias antes de limpiar
- Excepciones para items importantes

## 🛡️ Protecciones

### Items Protegidos

**NO se eliminan:**
- ✅ Items en cofres/contenedores
- ✅ Items en marcos de items
- ✅ Items en soportes de armadura
- ✅ Items nombrados (con nombre personalizado)
- ✅ Items en zonas protegidas
- ✅ Items de jugadores cerca

### Mobs Protegidos

**NO se eliminan:**
- ✅ Mobs con nombre personalizado
- ✅ Mascotas (lobos, gatos domados)
- ✅ Aldeanos
- ✅ Mobs en zonas protegidas
- ✅ Jefes y mobs especiales

### Zonas Seguras

Ciertas áreas pueden estar protegidas:
- 🏠 Cerca de spawn
- 🏰 Zonas de construcción
- 🏪 Áreas de comercio
- 🎯 Regiones especiales

## 💡 Consejos para Jugadores

### Proteger tus Items

1. **Nombra items importantes**
   ```
   Usa yunque para nombrar items valiosos
   Items nombrados no se eliminan en limpieza
   ```

2. **Recoge rápido**
   - No dejes items en el suelo por mucho tiempo
   - Recoge después de minar/farmear
   - Usa cofres cerca de granjas

3. **Organiza tu inventario**
   - Limpia inventario regularmente
   - No tires items al azar
   - Usa papeleras o lava para disposal

### Granjas Eficientes

**Mob Farms:**
- 🔄 Sistema de auto-kill
- 📦 Cofres para recolección
- ⏱️ No dejes mobs acumularse
- 🔌 Sistema de apagado cuando no uses

**Item Farms:**
- 📦 Hoppers para recolección automática
- 🗃️ Almacenamiento adecuado
- 🔄 Overflow protection
- ⚡ Sistemas eficientes

### Gestión de Mobs

**Mascotas:**
- ✅ Nómbralas siempre
- 🏠 Manténlas en zonas seguras
- 📍 Hazlas sentarse cuando no las uses

**Granjas de animales:**
- 📊 No excedas límites razonables
- 🔢 10-20 animales por tipo es suficiente
- 🔄 Reproduce solo lo necesario

## 🔔 Notificaciones

### Advertencias de Limpieza

**Sistema de avisos:**
```
⚠️ [Limpieza] En 5 minutos se limpiará el mundo
⚠️ [Limpieza] En 1 minuto se limpiará el mundo
🗑️ [Limpieza] Limpiando entidades...
✅ [Limpieza] Completa! 156 entidades eliminadas
```

### Mensajes Personales

Puedes recibir mensajes si:
- Tus items están por ser eliminados
- Tienes demasiados mobs cerca
- Tu área necesita limpieza

## ⚙️ Configuraciones Comunes

### Tiempo de Vida de Items

**Items normales:**
- 🕐 Tier 1: 10 minutos
- 🕑 Tier 2: 7 minutos
- 🕒 Tier 3: 5 minutos

**Items especiales:**
- 💎 Diamantes/Netherite: Más tiempo
- 🔧 Tools/Armor: Más tiempo
- 🌾 Comida/Materiales básicos: Menos tiempo

### Límites de Mobs

**Por chunk (16x16):**
- 🐔 Animales: 15-20
- 👾 Hostiles: 10-15
- 🧍 Aldeanos: 10
- 💧 Entidades: 30

## 🎮 Comandos

La mayoría de jugadores no necesitan comandos, pero algunos útiles:

```
/clearlag - Ver info de limpieza (si está disponible)
/clearlag info - Estadísticas del servidor
```

**Comandos de Admin:**
Solo el staff puede:
- Forzar limpieza inmediata
- Cambiar configuraciones
- Ver estadísticas detalladas

## 📊 Impacto en Gameplay

### Positive Effects

**Rendimiento:**
- ⚡ Menos lag
- 🚀 Mejor TPS (ticks por segundo)
- 💨 Carga más rápida de chunks
- 🎮 Experiencia más fluida

**Balance:**
- 🎯 Previene explotación de farms
- ⚖️ Mantiene economía balanceada
- 🛡️ Evita crashes por entidades

### Ajustes Necesarios

**Cambios en comportamiento:**
- 📦 Usa más cofres para almacenamiento
- 🔄 Recoge items más frecuentemente
- 🏗️ Diseña farms más eficientes
- 🗂️ Organízate mejor

## 🔧 Optimización Personal

### Para Mineros

1. **Recoge inmediatamente**
   - No dejes menas sin recoger
   - Ten inventario organizado
   - Lleva Ender Chest para valiosos

2. **Elimina basura correctamente**
   - Lava para cobblestone/dirt
   - No tires al suelo
   - Usa sistema de disposal

### Para Constructores

1. **Limpia mientras construyes**
   - No dejes bloques extras tirados
   - Recoge items inmediatamente
   - Organiza materiales

2. **Sistema de almacenamiento**
   - Cofres organizados cerca
   - Shulker boxes para transporte
   - Sistema de clasificación

### Para Granjeros

1. **Farms automáticas**
   - Hoppers para recolección
   - Cofres grandes
   - Apagado cuando no uses

2. **Control de población**
   - No sobrepoblar
   - Sistema de auto-kill
   - Monitorea límites

## 🚨 Problemas Comunes

### "Mis Items Desaparecieron"

**Posibles causas:**
- ⏱️ Pasó el tiempo de vida
- 🗑️ Limpieza automática
- 🔥 Cayó en lava
- 💥 Explotó

**Prevención:**
- Recoge rápido
- Nombra valiosos
- Usa cofres cerca

### "Mis Mobs Desaparecieron"

**Causas:**
- Sin nombre personalizado
- Excedían límite de chunk
- Limpieza de entidades
- Despawn natural

**Solución:**
- ✅ Nombra todos los mobs importantes
- 🏠 Manténlos en zonas pequeñas
- 📍 Usa name tags

### "Lag en mi Granja"

**Optimiza:**
- 📉 Reduce cantidad de mobs/items
- ⚡ Mejora sistema de recolección
- 🔌 Añade sistema de on/off
- 🗂️ Organiza mejor

## 💡 Mejores Prácticas

### Gestión de Items

1. **Inventory Full:**
   ```
   - Lleva Ender Chest
   - Ten shulker boxes
   - Usa cofres temporales
   ```

2. **Disposal:**
   ```
   - Lava para basura
   - Cactus para items
   - /trash command si disponible
   ```

3. **Organización:**
   ```
   - Categoriza items
   - Etiqueta cofres
   - Sistema de clasificación
   ```

### Construcción de Farms

1. **Eficiencia:**
   - Recolección automática
   - Almacenamiento adecuado
   - Overflow management

2. **Sostenibilidad:**
   - Dentro de límites
   - No causa lag
   - Fácil mantenimiento

3. **Seguridad:**
   - Cofres protegidos (BlockLocker)
   - Zona segura
   - Fácil acceso

## ❓ Preguntas Frecuentes

**P: ¿Cada cuánto se limpia el servidor?**
R: Varía, generalmente cada 15-30 minutos con avisos previos.

**P: ¿Puedo desactivar la limpieza en mi área?**
R: No individualmente, pero nombra items importantes.

**P: ¿Los items en cofres se eliminan?**
R: No, solo items en el suelo.

**P: ¿Qué es TPS?**
R: Ticks Per Second - medida de rendimiento del servidor. 20 TPS es ideal.

**P: ¿Por qué es necesaria la limpieza?**
R: Para mantener el servidor rápido y sin lag para todos.

**P: ¿Se eliminan Netherite/Diamantes?**
R: Eventualmente sí, pero tienen más tiempo. ¡Recógelos rápido!

**P: ¿Mis mascotas están seguras?**
R: Sí, si están nombradas y domadas.

## 🎯 Resumen

**Lo que debes hacer:**
- ✅ Recoge items rápidamente
- ✅ Nombra items/mobs importantes
- ✅ Usa cofres para almacenamiento
- ✅ Mantén farms optimizadas
- ✅ Limpia tu área regularmente

**Lo que NO debes hacer:**
- ❌ Dejar items valiosos en el suelo
- ❌ Crear granjas excesivamente grandes
- ❌ Ignorar advertencias de limpieza
- ❌ Acumular entidades innecesarias

---

**¡Ayuda a mantener Drxgona MC limpio y eficiente!** 🗑️⚡
