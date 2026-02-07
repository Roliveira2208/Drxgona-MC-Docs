# ⚰️ AxGraves

AxGraves es un plugin de tumbas que protege tus objetos cuando mueres, creando un cofre especial (tumba) que guarda todo tu inventario de forma segura hasta que puedas recuperarlo.

## 📖 ¿Qué es AxGraves?

Cuando mueres en Minecraft, normalmente tus objetos se esparcen por el suelo y pueden desaparecer en 5 minutos. AxGraves soluciona esto creando una tumba que:
- **Guarda todos tus objetos** de forma segura
- **Muestra tu nombre** en la tumba
- **Tiene un tiempo límite** para recuperar tus cosas
- **Protege contra otros jugadores** (configurable)
- **Es saqueablel** - otros pueden abrir tu tumba si tú no la recoges a tiempo

## 🎯 Cómo Funciona

### Cuando Mueres

1. **Aparece una tumba** en el lugar exacto de tu muerte
2. **Todos tus objetos** se guardan dentro automáticamente
3. **Recibes las coordenadas** de tu tumba en el chat
4. **Tienes tiempo limitado** para recuperar tus cosas

### Apariencia de la Tumba

Las tumbas pueden verse de diferentes formas según la configuración:
- **Cofre decorado** con calaveras
- **Hologramas** mostrando información
- **Partículas** para encontrarlas fácilmente

## 💀 Tipos de Tumba

### Tumba Normal
- Aparece cuando mueres en modo survival
- Guarda inventario, armadura y experiencia
- Tiempo de expiración estándar

### Tumba de Muerte en Void
- Si caes al vacío, la tumba aparece en la última ubicación segura
- Protege tus objetos de perderse para siempre

### Tumba en Lava
- Las tumbas pueden aparecer en lava
- Son resistentes al fuego
- Los objetos dentro están protegidos

## 🕐 Tiempo de Expiración

Las tumbas tienen un tiempo límite antes de que puedan ser saqueadas por otros:

⏰ **Tiempo típico**: 10-30 minutos (varía según configuración del servidor)

Después del tiempo de expiración:
- Otros jugadores pueden saquear la tumba
- Los objetos eventualmente pueden desaparecer
- **¡Regresa rápido por tus cosas!**

## 🔍 Encontrar tu Tumba

### Coordenadas en el Chat
Al morir, recibes un mensaje con:
```
¡Has muerto! Tu tumba está en:
X: 234, Y: 64, Z: -156
```

### Comandos Útiles

```
/graves - Ver la lista de tus tumbas activas
/graves list - Listar todas tus tumbas
/graves teleport [id] - Teletransportarse a una tumba (si está habilitado)
/graves info [id] - Ver información de una tumba específica
```

### Encontrar Visualmente

- **Busca el cofre** en las coordenadas indicadas
- **Partículas** pueden marcar la ubicación
- **Hologramas** flotantes sobre la tumba

## 🎒 Qué se Guarda

### ✅ Se Guarda en la Tumba:
- Todo el inventario principal
- Armadura equipada
- Items en la mano secundaria
- Experiencia (XP)
- Items en la barra de acceso rápido

### ❌ No se Guarda:
- Items que se destruyen al morir (configuración específica)
- Items con curse of vanishing (maldición de desaparición)

## 🛡️ Protección

### Protección Básica

- **Dueño**: Solo tú puedes abrir tu tumba inicialmente
- **Tiempo de protección**: Después de expirar, otros pueden saquearla
- **Nombre visible**: Muestra quién murió

### Permisos Especiales

Algunos jugadores con permisos especiales pueden:
- Abrir cualquier tumba
- Eliminar tumbas
- Ver todas las tumbas

## 💡 Consejos y Trucos

### Recuperación Rápida

1. **Anota las coordenadas** apenas mueres
2. **No entres en pánico**, tus cosas están seguras por un tiempo
3. **Prepara un kit de emergencia** para volver
4. **Usa F3** para navegar a las coordenadas

### Prevención

1. **Ten cuidado en zonas peligrosas**
2. **Guarda objetos valiosos** en tu base
3. **Lleva un mapa** o anota coordenadas importantes
4. **Ten armadura de respaldo**

### En Casos Especiales

**Muerte en el Nether:**
- La tumba aparece en el Nether
- Ten cuidado al regresar
- Lleva resistencia al fuego

**Muerte en el End:**
- La tumba puede estar en una isla flotante
- Lleva ender pearls para moverte
- Ten cuidado con el vacío

**Muerte por PvP:**
- Tu tumba aparece normalmente
- El oponente puede esperar a que expire
- Regresa con cuidado si hay enemigos cerca

## ⚙️ Configuración del Servidor

El servidor puede tener configurado:
- **Tiempo de expiración**: Varía según configuración
- **Protección contra explosiones**: Las tumbas pueden ser inmunes
- **Hologramas**: Información visual sobre la tumba
- **Comandos de TP**: Pueden estar deshabilitados

## 🚫 Limitaciones

- No puedes crear múltiples tumbas intencionalmente
- Las tumbas en el vacío pueden no aparecer
- Algunos items pueden perderse si hay conflictos
- El servidor puede tener límite de tumbas activas

## ❓ Preguntas Frecuentes

**P: ¿Cuánto tiempo tengo para recuperar mis cosas?**
R: Depende de la configuración del servidor, generalmente 10-30 minutos.

**P: ¿Otros jugadores pueden robar mi tumba?**
R: Solo después de que expire el tiempo de protección.

**P: ¿Qué pasa si muero en lava?**
R: La tumba aparece y es resistente al fuego, tus objetos están seguros.

**P: ¿Puedo teletransportarme a mi tumba?**
R: Depende de los permisos del servidor. Usa `/graves teleport` para intentarlo.

**P: ¿Se guarda mi experiencia?**
R: Sí, la XP se almacena en la tumba y se recupera al abrirla.

**P: ¿Qué pasa si muero dos veces?**
R: Se crea una segunda tumba. Ambas estarán disponibles con sus respectivos timers.

**P: Mi tumba desapareció, ¿qué pasó?**
R: Puede haber expirado, sido saqueada, o removida por lag. Contacta al staff si crees que fue un error.

## 🔧 Problemas Comunes

### No Puedo Encontrar mi Tumba
- Verifica las coordenadas en el chat
- Usa `/graves list` para ver ubicaciones
- Puede estar enterrada o en una cueva

### La Tumba Está Bloqueada
- Verifica que seas el dueño
- Espera a que cargue completamente
- Contacta a un admin si hay problemas

### Perdí Items
- Algunos items pueden tener curse of vanishing
- Verifica que todos los items estaban en el inventario
- Revisa si hay límites de almacenamiento

## 🎮 Integración con Otros Plugins

AxGraves funciona bien con:
- **WorldGuard**: Respeta protecciones de regiones
- **Towny**: Compatible con sistemas de ciudades
- **McMMO/AuraSkills**: Guarda niveles si está configurado

---

**Muere con tranquilidad sabiendo que tus objetos están seguros en Drxgatha.** ⚰️🛡️
