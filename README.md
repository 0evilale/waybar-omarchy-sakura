# Waybar Omarchy Sakura

Configuración personalizada de Waybar basada en [Omarchy](https://github.com/0evilale/omarchy) con tema **Sakura** (Catppuccin Mocha). Reorganiza los módulos originales de Omarchy añadiendo MPRIS, separadores visuales, monitor de actualizaciones Pacman y ajustes de espaciado.

## Estructura

```
~/.config/waybar/
├── config.jsonc       # Configuración de módulos (basada en Omarchy)
└── style.css          # Estilos custom (hereda tema Sakura de Omarchy)
```

El tema base (colores `@foreground`, `@background`, fuentes) se hereda del theme Sakura de Omarchy vía `@import "../omarchy/current/theme/waybar.css"`.

## Módulos

### Izquierda
| Módulo | Descripción |
|---|---|
| `custom/omarchy` | Logo Omarchy — menú principal |
| `hyprland/workspaces` | Workspaces 1-5 con indicador de activo |
| `custom/separator` | Separador visual `|` |
| `custom/voxtype` | Estado de Voxtype (dictado por voz) |
| `custom/idle-indicator` | Indicador de inactividad |
| `custom/notification-silencing-indicator` | Silencio de notificaciones |
| `custom/screenrecording-indicator` | Grabación de pantalla activa |
| `custom/updatespacman` | Actualizaciones pendientes de Pacman |
| `custom/update` | Actualización de Omarchy disponible |

### Centro
| Módulo | Descripción |
|---|---|
| `mpris` | Reproductor multimedia activo (artista - título) |

### Derecha
| Módulo | Descripción |
|---|---|
| `group/tray-expander` | System tray colapsable |
| `bluetooth` | Estado Bluetooth |
| `network` | WiFi / Ethernet con IP |
| `pulseaudio` | Volumen con porcentaje |
| `cpu` | Uso de CPU con porcentaje |
| `battery` | Batería (usa defaults de Waybar) |
| `custom/separator` | Separador visual `|` |
| `clock` | Reloj con día de la semana y hora |
| `custom/weather` | Clima vía `omarchy-weather-icon` |

## Cambios respecto a Omarchy base

### Reorganización de módulos
- Indicadores (`voxtype`, `idle`, `notification-silencing`, `screenrecording`) movidos de **centro → izquierda**
- `clock` y `weather` movidos de **centro → derecha**

### Módulos añadidos
- **`mpris`**: muestra artista y título del reproductor en el centro; se oculta en pausa
- **`custom/separator`**: separadores visuales con ícono `|` para agrupar secciones
- **`custom/updatespacman`**: muestra conteo de paquetes actualizables vía `waybar-module-pacman-updates`

### Ajustes de formato
- **CPU**: muestra porcentaje (`{}% 󰍛` en vez de solo ícono)
- **Pulseaudio**: muestra `{volume}% {icon}` en vez de solo ícono
- **Network Ethernet**: muestra `{ipaddr}/{cidr}` en vez de solo ícono

### Estilo
- Borde inferior magenta semi-transparente (`rgba(159, 43, 104, 0.4)`)
- Sombra sutil bajo la barra (`box-shadow`)
- Workspaces con indicador activo en negativo (fondo blanco, texto oscuro)
- Espaciado ajustado entre módulos (márgenes en px para íconos y widgets)

## Dependencias

- **[Omarchy](https://github.com/0evilale/omarchy)** — scripts base (`omarchy-weather-icon`, `omarchy-update-available`, indicadores, etc.)
- `waybar-module-pacman-updates` (AUR) — monitor de actualizaciones Pacman
- `JetBrainsMono Nerd Font` — fuente de íconos
- Fuente `omarchy` — para el logo del menú

## Instalación

```bash
# Clonar en ~/.config/waybar (⚠️ sobreescribe tu config actual)
git clone https://github.com/0evilale/waybar-omarchy-sakura.git /tmp/wb && \
  cp /tmp/wb/config.jsonc /tmp/wb/style.css ~/.config/waybar/ && \
  rm -rf /tmp/wb && omarchy restart waybar

# Instalar dependencia extra
yay -S waybar-module-pacman-updates

# Reiniciar Waybar
omarchy restart waybar
```

> **Nota**: Esta config **requiere Omarchy**. Los scripts referenciados con `$OMARCHY_PATH` y `omarchy-*` son parte del ecosistema Omarchy. Si no usas Omarchy, adapta las rutas de los scripts custom.
