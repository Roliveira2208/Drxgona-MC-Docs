# 🚀 SimpleTpa

SimpleTpa es un plugin de teletransporte que permite a los jugadores enviarse solicitudes de TP de manera simple y segura.

## 📖 ¿Qué es SimpleTpa?

SimpleTpa facilita la movilidad entre jugadores permitiéndote:
- Solicitar teletransportarte a otro jugador
- Pedir que otro jugador venga a tu ubicación
- Aceptar o rechazar solicitudes
- Gestionar solicitudes pendientes

## 🎯 Comandos Principales

### Solicitar Teletransporte

```
/tpa <jugador>
```
Envía una solicitud para teletransportarte a otro jugador.

**Ejemplo:**
```
/tpa Steve
```
Envías una solicitud a Steve. Si acepta, te teletransportarás a su ubicación.

### Pedir que Vengan a Ti

```
/tpahere <jugador>
```
Solicita que otro jugador se teletransporte a tu ubicación.

**Ejemplo:**
```
/tpahere Alex
```
Solicitas a Alex que venga a tu ubicación.

### Aceptar Solicitud

```
/tpaccept
/tpyes
```
Acepta la última solicitud de teletransporte recibida.

**Alternativas:**
- `/tpaccept <jugador>` - Acepta solicitud de un jugador específico

### Rechazar Solicitud

```
/tpdeny
/tpno
```
Rechaza la última solicitud de teletransporte recibida.

**Alternativas:**
- `/tpdeny <jugador>` - Rechaza solicitud de un jugador específico

### Cancelar tu Solicitud

```
/tpacancel
```
Cancela una solicitud que enviaste.

### Activar/Desactivar Solicitudes

```
/tpatoggle
```
Activa o desactiva la recepción de solicitudes de TP.

Útil si:
- Estás ocupado construyendo
- No quieres ser molestado
- Estás en una situación peligrosa

## ⏱️ Temporizadores

### Tiempo de Espera

Después de enviar una solicitud:
- **Delay de TP**: 3-5 segundos antes de teletransportarse (configurable)
- **Tiempo de solicitud**: 60 segundos para aceptar/rechazar
- **Cooldown**: 30-60 segundos entre solicitudes (configurable)

⚠️ **Importante**: Si te mueves durante el delay, el TP se cancela.

### Expiración

Las solicitudes expiran automáticamente después de:
- **60 segundos** sin respuesta
- El jugador objetivo se desconecta
- Cancelación manual

## 💡 Consejos y Buenas Prácticas

### Seguridad

1. **Verifica antes de aceptar**
   - Pregunta por qué quieren el TP
   - Ten cuidado en zonas PvP
   - No aceptes de desconocidos si tienes items valiosos

2. **Usa /tpatoggle cuando:**
   - Estés minando cerca de lava
   - Estés en una pelea importante
   - Estés en tu base secreta

3. **Ubicación segura**
   - Asegúrate de estar en un lugar seguro antes de aceptar
   - No en el borde de un acantilado
   - No rodeado de mobs peligrosos

### Eficiencia

**Para comercio:**
```
1. Acuerda el comercio en chat
2. Usa /tpahere <jugador>
3. Comercia en tu base protegida
4. El otro jugador puede volver con /back (si está disponible)
```

**Para colaboración:**
```
1. Trabaja en proyectos juntos
2. Usa /tpa para unirte rápidamente
3. Coordina en chat antes de enviar
```

**Para exploración:**
```
1. Explora en grupo
2. Si alguien se pierde: /tpahere
3. Descubren algo interesante: /tpa
```

### Etiqueta

✅ **Buenas prácticas:**
- Pregunta antes de enviar TPA
- Espera respuesta antes de reenviar
- Agradece cuando te aceptan
- Sé paciente con el delay

❌ **Evita:**
- Spam de solicitudes
- TPA sorpresa sin avisar
- Solicitar TP solo para molestar
- Abusar de la confianza de otros

## 🚫 Limitaciones

### Restricciones de Uso

No puedes usar TPA cuando:
- Estás en combate (puede estar configurado)
- El otro jugador tiene TPA desactivado
- Estás en cooldown
- En ciertas áreas protegidas

### Cancelación Automática

El TP se cancela si:
- Te mueves durante el delay
- Cambias de mundo
- Recibes daño
- El otro jugador se desconecta

## ⚙️ Configuración Personal

Algunas configuraciones que puedes tener:

```
/tpatoggle - Activar/desactivar completamente
```

Según el servidor, puede haber más opciones disponibles.

## 🔧 Problemas Comunes

### "No puedes usar este comando ahora"
- Estás en cooldown
- Espera unos segundos
- O estás en área restringida

### "El jugador no está en línea"
- El jugador se desconectó
- Verifica que escribiste bien el nombre
- Puede estar en otro mundo (si aplica)

### "La solicitud expiró"
- Pasaron más de 60 segundos
- Reenvía la solicitud
- Asegúrate de que el jugador esté atento al chat

### "El TP fue cancelado"
- Te moviste durante el delay
- Recibiste daño
- Cambiaste de mundo
- Intenta de nuevo quedándote quieto

### "El jugador tiene TPA desactivado"
- El jugador usó /tpatoggle
- Pregúntale que lo active
- O encuéntrense de otra manera

## 📋 Lista de Comandos

| Comando | Descripción | Ejemplo |
|---------|-------------|---------|
| `/tpa <jugador>` | Solicitar TP a jugador | `/tpa Steve` |
| `/tpahere <jugador>` | Pedir que vengan a ti | `/tpahere Alex` |
| `/tpaccept` | Aceptar solicitud | `/tpaccept` |
| `/tpdeny` | Rechazar solicitud | `/tpdeny` |
| `/tpacancel` | Cancelar tu solicitud | `/tpacancel` |
| `/tpatoggle` | Activar/desactivar TPA | `/tpatoggle` |

### Alias Alternativos

Algunos servidores tienen aliases:
- `/tpa` = `/call`
- `/tpaccept` = `/tpyes` = `/tpok`
- `/tpdeny` = `/tpno`

## ❓ Preguntas Frecuentes

**P: ¿Hay un límite de distancia?**
R: No, puedes teletransportarte a cualquier distancia en el mismo mundo.

**P: ¿Cuánto tiempo tengo que esperar entre TPs?**
R: 10 segundos de cooldown.

**P: ¿Qué pasa si muero durante el delay?**
R: El TP se cancela y tendrás que enviarlo nuevamente.

**P: ¿Puedo bloquear a un jugador específico?**
R: No directamente con SimpleTpa, usa /tpatoggle o reporta acoso al staff.

## 🛡️ Seguridad y Anti-Abuse

### Protecciones Integradas

- **Cooldowns** evitan spam
- **Delays** previenen escape en combate
- **Expiración** automática de solicitudes
- **Toggle** para desactivar completamente

### Si Sufres Acoso

1. Usa `/tpatoggle` para bloquear todas las solicitudes
2. Reporta al jugador al staff
3. Usa `/ignore <jugador>` si está disponible

---

**¡Viaja rápido y seguro por Drxgona MC!** 🚀✨
