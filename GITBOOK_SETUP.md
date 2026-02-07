# 📚 Instrucciones para Configurar la Wiki en GitBook

## 🚀 Pasos para Importar a GitBook

### 1. Crear Cuenta en GitBook
1. Ve a https://www.gitbook.com/
2. Crea una cuenta gratuita
3. Inicia sesión

### 2. Crear un Nuevo Space
1. Click en "New Space" o "Create a new space"
2. Selecciona "Import" o "Start with Git"
3. O puedes crear un space vacío e importar después

### 3. Estructura de Archivos

Todos los archivos están listos para GitBook. La estructura es:

```
/
├── README.md (Página principal)
├── SUMMARY.md (Navegación)
├── rules.md
├── getting-started.md
├── commands.md
├── faq.md
└── plugins/
    ├── README.md
    ├── auraskills.md
    ├── axgraves.md
    ├── blocklocker.md
    ├── elitemobs.md
    ├── simpletpa.md
    ├── skinsrestorer.md
    ├── sleep-most.md
    ├── marriage-master.md
    └── worldlisttrashcan.md
```

### 4. Métodos de Importación

#### Opción A: Subir Archivos Directamente
1. En GitBook, crea un nuevo space
2. Ve a la configuración del space
3. Sube los archivos manualmente
4. GitBook detectará automáticamente el SUMMARY.md

#### Opción B: Usar Git/GitHub (Recomendado)
1. Crea un repositorio en GitHub
2. Sube todos los archivos a ese repositorio
3. En GitBook, selecciona "Import from GitHub"
4. Conecta tu repositorio
5. GitBook sincronizará automáticamente

#### Opción C: GitBook CLI
```bash
# Instalar GitBook CLI
npm install -g gitbook-cli

# Navegar a la carpeta
cd /ruta/a/los/archivos

# Inicializar GitBook
gitbook init

# Servir localmente para preview
gitbook serve

# Build para producción
gitbook build
```

### 5. Configuración Opcional

Puedes crear un archivo `book.json` para configuraciones adicionales:

```json
{
  "title": "Wiki Drxgona MC",
  "description": "Documentación oficial del servidor de Minecraft Drxgona MC",
  "author": "Equipo Drxgona MC",
  "language": "es",
  "plugins": [
    "theme-default",
    "search",
    "anchors",
    "expandable-chapters"
  ],
  "pluginsConfig": {
    "theme-default": {
      "showLevel": true
    }
  }
}
```

### 6. Personalización

#### Logo y Favicon
- Sube un logo en la configuración del space
- Agrega un favicon personalizado

#### Colores y Tema
- GitBook permite personalizar colores
- Configura en Settings > Customization

#### Dominio Personalizado
- En la versión de pago, puedes usar tu propio dominio
- Ej: wiki.Drxgona MC.com

### 7. Publicación

1. Una vez todo esté listo, click en "Publish"
2. Tu wiki estará disponible en una URL como:
   `https://tu-organizacion.gitbook.io/Drxgona MC/`

### 8. Actualizaciones

#### Con Git:
1. Modifica archivos en tu repositorio
2. Haz commit y push
3. GitBook sincroniza automáticamente

#### Manual:
1. Edita directamente en GitBook
2. Los cambios se guardan automáticamente

## 📝 Contenido de los Archivos

### Páginas Principales
- **README.md**: Página de inicio con introducción
- **SUMMARY.md**: Estructura de navegación
- **rules.md**: Reglas del servidor
- **getting-started.md**: Guía para nuevos jugadores
- **commands.md**: Lista completa de comandos
- **faq.md**: Preguntas frecuentes

### Plugins (carpeta plugins/)
- **README.md**: Índice de plugins
- **auraskills.md**: Sistema de habilidades
- **axgraves.md**: Sistema de tumbas
- **blocklocker.md**: Protección de bloques
- **elitemobs.md**: Mobs élite y mazmorras
- **simpletpa.md**: Teletransporte
- **skinsrestorer.md**: Cambio de skins
- **sleep-most.md**: Sistema de sueño mejorado
- **marriage-master.md**: Sistema de matrimonios
- **worldlisttrashcan.md**: Optimización

## 🎨 Características Incluidas

### Emojis
Todos los archivos usan emojis para mejor visualización:
- 🎮 Gaming
- ⚔️ Combat
- 🏠 Home
- 💰 Economy
- Y muchos más

### Formato Markdown
- Encabezados jerárquicos
- Listas y tablas
- Bloques de código
- Citas y notas
- Enlaces internos

### Navegación
- Links entre páginas
- Tabla de contenidos automática
- Breadcrumbs
- Búsqueda integrada

## 🔧 Mantenimiento

### Actualizar Contenido
1. Edita los archivos .md
2. Actualiza fechas de versión si es necesario
3. Publica los cambios

### Agregar Nuevos Plugins
1. Crea archivo en /plugins/
2. Agrega entrada en plugins/README.md
3. Agrega línea en SUMMARY.md

### Agregar Nuevas Secciones
1. Crea el archivo .md
2. Agrégalo a SUMMARY.md en la posición deseada

## 💡 Tips

- **Imágenes**: Puedes agregar carpeta `/images` y referenciarlas
- **Código**: Usa bloques de código con sintaxis highlighting
- **Tablas**: Funcionan perfectamente en GitBook
- **Alertas**: GitBook soporta hints y callouts

## 🌐 Enlaces Útiles

- GitBook Docs: https://docs.gitbook.com/
- Markdown Guide: https://www.markdownguide.org/
- GitBook Community: https://community.gitbook.com/

## ✅ Checklist de Setup

- [ ] Crear cuenta en GitBook
- [ ] Crear nuevo Space
- [ ] Subir archivos o conectar GitHub
- [ ] Verificar SUMMARY.md
- [ ] Configurar título y descripción
- [ ] Personalizar tema (opcional)
- [ ] Probar navegación
- [ ] Publicar
- [ ] Compartir URL con la comunidad

---

¡Tu wiki está lista para publicar! 🎉

Si tienes preguntas, consulta la documentación de GitBook o contacta con el equipo de desarrollo.
