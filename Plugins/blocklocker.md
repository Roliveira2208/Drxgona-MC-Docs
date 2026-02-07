# 🔒 BlockLocker

BlockLocker es un plugin simple y efectivo para proteger tus cofres, puertas, trampillas y otros contenedores usando carteles. Es intuitivo y no requiere comandos complicados.

## 📖 ¿Qué es BlockLocker?

BlockLocker te permite proteger bloques interactivos colocando un cartel en ellos. Una vez protegidos, solo tú y las personas que autorices podrán acceder a estos bloques.

## 🎯 Bloques Protegibles

### ✅ Contenedores
- Cofres (simples y dobles)
- Cofres de ender
- Barriles
- Tolvas (hoppers)
- Dispensadores
- Dropper
- Shulker boxes

### 🚪 Bloques de Acceso
- Puertas de madera y hierro
- Trampillas
- Puertas de valla
- Botones
- Palancas

## 🔐 Cómo Proteger Bloques

### Método Básico

1. **Coloca el bloque** que quieres proteger (ej: un cofre)
2. **Coloca un cartel** en el bloque o adyacente a él
3. **¡Listo!** El cartel mostrará tu nombre automáticamente

```
Ejemplo de cartel:
[Private]
TuNombre
```

### Cofres Dobles

Para cofres dobles:
- Coloca un cartel en **cualquiera de los dos cofres**
- Automáticamente protege **ambos lados**
- Solo necesitas un cartel

## 👥 Compartir Acceso

### Añadir Usuarios

Puedes permitir que otros jugadores accedan a tus bloques protegidos:

**Método 1: Línea adicional en el cartel**
1. Edita el cartel original
2. Añade el nombre del jugador en la segunda o tercera línea

```
[Private]
TuNombre
Amigo1
Amigo2
```

**Método 2: Cartel adicional**
1. Coloca otro cartel en el mismo bloque
2. Escribe `[Private]` en la primera línea
3. Escribe el nombre del jugador en las siguientes líneas

### Añadir a Todos

Para que cualquiera pueda usar el bloque:
```
[Everyone]
```

⚠️ **Nota**: Esto NO es recomendable para cofres con objetos valiosos.

## 🗑️ Remover Protección

### Método Simple
1. **Rompe el cartel** de protección
2. El bloque quedará desprotegido
3. Puedes romper el bloque si lo deseas

### Requisitos
- Debes ser el **dueño** del bloque
- O tener **permisos de administrador**

## 🎨 Tipos de Carteles

### [Private]
```
[Private]
TuNombre
```
- Protección estándar
- Solo tú puedes acceder
- Puedes añadir más jugadores

### [Everyone]
```
[Everyone]
```
- Todos pueden usar el bloque
- Pero **solo el dueño** puede romperlo o cambiar la protección

### [More Users]
```
[More Users]
Jugador3
Jugador4
```
- Cartel adicional para añadir más usuarios
- Útil cuando necesitas dar acceso a muchos jugadores

## 💡 Consejos y Trucos

### Seguridad Básica

1. **Protege todo lo importante**
   - Cofres con diamantes, netherite
   - Cofres de almacenamiento principal
   - Puertas de tu casa

2. **No compartas acceso innecesariamente**
   - Solo añade jugadores de confianza
   - Revisa periódicamente quién tiene acceso

3. **Usa cofres de ender**
   - Para máxima seguridad de items valiosos
   - No necesitan protección adicional (son personales por defecto)

### Organización

**Codificación por colores:**
- Cofres rojos = Items valiosos (privados)
- Cofres verdes = Recursos compartidos
- Cofres azules = Items de construcción

**Nombres descriptivos:**
```
[Private]
TuNombre
- Diamantes -
```

### Protección de Bases

1. **Puertas principales**: Siempre protegidas
2. **Cofres de recursos**: Solo usuarios de confianza
3. **Sistemas de redstone**: Protege palancas y botones importantes
4. **Tolvas**: Protégelas para evitar robos del sistema

## 🏠 Proyectos Compartidos

### Para Bases en Equipo

**Opción 1: Añadir a todos**
```
[Private]
DueñoBase
Miembro1
Miembro2
```

**Opción 2: Secciones privadas**
- Cada jugador tiene su sección privada
- Área común con `[Everyone]` o lista compartida
- Cofres valiosos individuales

### Para Tiendas

**Cofre de muestra:**
```
[Everyone]
```
Los clientes pueden ver, pero no romper.

**Cofre de almacenamiento:**
```
[Private]
DueñoTienda
Empleado1
```

## 🔧 Comandos

BlockLocker es principalmente visual, pero tiene algunos comandos:

```
/blocklocker reload - Recargar configuración (solo admins)
/blocklocker fix - Reparar carteles rotos
```

⚠️ La mayoría de usuarios no necesitan comandos - todo se hace con carteles.

## ⚙️ Permisos

Los jugadores normales automáticamente pueden:
- Proteger sus propios bloques
- Romper sus propias protecciones
- Añadir usuarios a sus bloques

Permisos especiales del staff:
- Abrir cualquier bloque protegido
- Remover protecciones de otros
- Cambiar configuraciones

## 🚫 Limitaciones

### Lo que NO puedes proteger
- Bloques naturales (piedra, tierra)
- Entidades (marcos de items, soportes de armadura)
- Algunos bloques de mods (si aplica)

### Restricciones
- No puedes proteger bloques de otros jugadores
- Límite de protecciones (puede variar por servidor)
- Algunos bloques pueden no ser protegibles según configuración

## ❓ Preguntas Frecuentes

**P: ¿Cuántos bloques puedo proteger?**
R: Generalmente no hay límite, pero varía según la configuración del servidor.

**P: ¿Qué pasa si rompo un cofre protegido?**
R: Si eres el dueño, se rompe normalmente. Si no, no puedes romperlo.

**P: ¿Puedo proteger bloques en territorios ajenos?**
R: Depende de las protecciones de WorldGuard/Towny del área.

**P: Mi cartel dice [Private] pero no funciona**
R: Asegúrate de que el cartel esté correctamente colocado en el bloque. Contacta a un admin si persiste.

**P: ¿Cómo sé si un bloque está protegido?**
R: Intenta abrirlo. Si está protegido, verás un mensaje.

**P: ¿Los explosiones pueden romper bloques protegidos?**
R: Generalmente están protegidos contra explosiones, pero depende de la configuración.

**P: ¿Puedo transferir la propiedad de un bloque?**
R: No directamente. Debes romper la protección y que el otro jugador cree una nueva.

## 🔐 Seguridad Avanzada

### Múltiples Capas de Protección

1. **Puertas protegidas** para entrada
2. **Cofres privados** dentro
3. **Sección oculta** con valuables extra protegidos
4. **Cofre de ender** para lo más valioso

### Sistema de Alarmas (Manual)

- Usa tripwire hooks protegidos
- Conecta a dispensadores con pociones
- Nota trampas protegidas

### Respaldos

- No confíes solo en BlockLocker
- Guarda items valiosos en múltiples ubicaciones
- Usa cofres de ender para lo más importante

## 🛠️ Problemas Comunes

### "No tienes permiso para hacer esto"
- El bloque está protegido por otro jugador
- No estás en la lista de usuarios permitidos
- Contacta al dueño o a un admin

### El cartel no se vuelve protección
- Verifica que escribiste `[Private]` correctamente
- Asegúrate de que el bloque sea protegible
- El cartel debe estar tocando el bloque

### No puedo añadir más jugadores
- Límite de líneas en el cartel (4)
- Usa un cartel `[More Users]` adicional
- Considera usar permisos de grupo si es posible

---

**¡Protege tus pertenencias y construye con confianza en Drxgatha!** 🔒✨
