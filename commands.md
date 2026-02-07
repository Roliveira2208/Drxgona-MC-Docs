# ⌨️ Comandos del Servidor

Esta es una lista completa de comandos disponibles en Drxgatha, organizados por categoría.

## 🏠 Comandos Básicos

### Navegación
```
/spawn - Teletransportarse al spawn
/sethome [nombre] - Establecer un punto de hogar
/home [nombre] - Ir a tu hogar
/delhome [nombre] - Eliminar un hogar
/homes - Ver lista de tus hogares
```

## ⚔️ AuraSkills

### Habilidades
```
/skills - Abrir menú de habilidades
/skills top [habilidad] - Ver ranking de una habilidad
/skills rank [habilidad] - Ver tu posición en el ranking
/stats - Ver tus estadísticas
/skills lang <idioma> - Cambiar idioma del plugin
```

## ⚰️ AxGraves

### Tumbas
```
/graves - Ver lista de tus tumbas
/graves list - Listar tumbas activas
/graves teleport [id] - Teletransportarse a una tumba
/graves info [id] - Información de una tumba específica
```

## 🔒 BlockLocker

### Protección
BlockLocker funciona principalmente con carteles, pero tiene algunos comandos:
```
/blocklocker reload - Recargar configuración (admin)
/blocklocker fix - Reparar protecciones rotas
```

**Nota:** La mayoría de funciones se hacen colocando carteles en bloques.

## 💀 EliteMobs

### Menú Principal
```
/em - Menú principal de EliteMobs
/em menu - Abrir menú interactivo
```

### Comercio y Equipo
```
/em shop - Abrir tienda
/em repair - Reparar item en mano
/em scrap - Desarmar item en mano
/em sell - Vender item en mano
```

### Información
```
/em stats - Ver tus estadísticas
/em rank - Ver tu ranking
/em info - Información del plugin
```

### Navegación
```
/em ag - Teletransporte al Adventurer's Guild
```

## 🚀 SimpleTpa

### Teletransporte entre Jugadores
```
/tpa <jugador> - Solicitar TP a un jugador
/tpahere <jugador> - Pedir que un jugador venga a ti
/tpaccept - Aceptar solicitud de TP
/tpyes - Aceptar solicitud (alternativa)
/tpdeny - Rechazar solicitud de TP
/tpno - Rechazar solicitud (alternativa)
/tpacancel - Cancelar tu solicitud enviada
/tpatoggle - Activar/desactivar recepción de solicitudes
```

## 🎨 SkinsRestorer

### Cambiar Skin
```
/skin set <usuario> - Cambiar a la skin de un jugador
/skin url <url> - Aplicar skin desde URL
/skin clear - Volver a tu skin original
/skin update - Actualizar/refrescar tu skin
/skin - Ver información de tu skin actual
```

## 🌙 Sleep Most

### Dormir
```
/sleep - Ver información del sistema de sueño
/sleep status - Ver cuántos jugadores están durmiendo
/sleep skip - Votar para saltar la noche (si disponible)
```

**Nota:** Sleep Most funciona automáticamente. La mayoría de jugadores solo necesitan acostarse en una cama.

## 💍 Marriage Master

### Matrimonio
```
/marry <jugador> - Proponer matrimonio
/marry accept - Aceptar propuesta
/marry deny - Rechazar propuesta
/marry divorce - Divorciarse
```

### Interacción con Pareja
```
/marry tp - Teletransportarse a tu pareja
/marry home - Ir al hogar de pareja
/marry sethome - Establecer hogar de pareja
/marry chat <mensaje> - Chat privado con pareja
/marry kiss - Enviar un beso
/marry hug - Enviar un abrazo
/marry gift - Regalar item en mano
```

### Información
```
/marry list - Ver parejas casadas del servidor
/marry info [jugador] - Ver info de matrimonio
/marry seen - Última vez online de tu pareja
```

### Economía (si disponible)
```
/marry money balance - Ver dinero de pareja
/marry money deposit <cantidad> - Depositar dinero
/marry money withdraw <cantidad> - Retirar dinero
```

## 🗑️ WorldListTrashCan

### Limpieza
```
/clearlag - Ver información de limpieza
/clearlag info - Estadísticas del servidor
```

**Nota:** La mayoría de funciones son automáticas. Los jugadores normales no necesitan usar comandos.

## 💬 Chat y Social

### Chat General
```
/msg <jugador> <mensaje> - Mensaje privado
/r <mensaje> - Responder último mensaje
/ignore <jugador> - Ignorar a un jugador
/unignore <jugador> - Dejar de ignorar
```

### Emotes (si disponible)
```
/me <acción> - Acción en tercera persona
/shout <mensaje> - Gritar (rango amplio)
```

## 🛡️ Protección y Regiones

### WorldGuard (si está disponible)
```
/rg info <región> - Información de región
/rg list - Listar regiones
```

**Nota:** La creación/modificación de regiones es solo para staff.

## 💰 Economía

### Dinero
```
/balance - Ver tu dinero
/bal - Ver tu dinero (alternativa)
/baltop - Ver ranking de dinero
/pay <jugador> <cantidad> - Pagar a un jugador
```

### Comercio (si disponible)
```
/shop - Abrir tienda del servidor
/trade <jugador> - Iniciar comercio seguro
```

## 🎮 Utilidades

### Información
```
/list - Ver jugadores online
/ping - Ver tu latencia
/playtime - Ver tiempo jugado
```

### Items
```
/trash - Abrir papelera (si disponible)
/hat - Usar item como sombrero (si disponible)
```

## 🎯 Tips de Uso

### Aliases Comunes

Muchos comandos tienen versiones cortas:
- `/tpa` puede ser `/call`
- `/tpaccept` = `/tpyes` = `/tpok`
- `/balance` = `/bal` = `/money`
- `/msg` = `/m` = `/tell` = `/whisper`

### Autocompletado

- Presiona `TAB` después de escribir un comando
- El servidor autocompleta nombres de jugadores
- Muestra opciones disponibles

### Historial de Comandos

- Usa `↑` (flecha arriba) para ver comandos anteriores
- Usa `↓` (flecha abajo) para navegar el historial
- Útil para repetir comandos largos

## 📋 Comandos por Plugin

### Resumen Rápido

| Plugin | Comando Principal | Ver Más |
|--------|-------------------|---------|
| AuraSkills | `/skills` | [Guía](plugins/auraskills.md) |
| AxGraves | `/graves` | [Guía](plugins/axgraves.md) |
| BlockLocker | Usar carteles | [Guía](plugins/blocklocker.md) |
| EliteMobs | `/em` | [Guía](plugins/elitemobs.md) |
| SimpleTpa | `/tpa` | [Guía](plugins/simpletpa.md) |
| SkinsRestorer | `/skin` | [Guía](plugins/skinsrestorer.md) |
| Sleep Most | Automático | [Guía](plugins/sleep-most.md) |
| Marriage Master | `/marry` | [Guía](plugins/marriage-master.md) |
| WorldListTrashCan | Automático | [Guía](plugins/worldlisttrashcan.md) |

## ⚠️ Notas Importantes

### Permisos

- Algunos comandos requieren permisos especiales
- Los permisos se otorgan automáticamente según tu rango
- Si un comando no funciona, verifica que tengas permiso

### Cooldowns

Muchos comandos tienen tiempos de espera:
- `/tpa` - 30-60 segundos entre usos
- `/home` - 3-5 segundos de delay
- `/spawn` - Puede tener cooldown

### Mundos

Algunos comandos pueden no funcionar en ciertos mundos:
- Nether y End pueden tener restricciones
- Zonas de eventos pueden tener reglas especiales

## 🆘 Ayuda

### Si un Comando No Funciona

1. **Verifica la sintaxis**
   - ¿Escribiste el comando correctamente?
   - ¿Usaste los parámetros necesarios?

2. **Revisa permisos**
   - ¿Tienes permiso para usar ese comando?
   - Pregunta al staff si no estás seguro

3. **Consulta el plugin**
   - Ve a la página del plugin específico
   - Revisa ejemplos de uso

4. **Pide ayuda**
   - Pregunta en el chat
   - Contacta al staff
   - Consulta esta wiki

### Comandos del Staff

Hay muchos comandos adicionales para staff/admins que no están listados aquí. Si necesitas ayuda con algo específico, contacta a un miembro del equipo.

---

**¿No encuentras un comando? Consulta la sección de [FAQ](faq.md) o pregunta en el servidor.** 📚✨
