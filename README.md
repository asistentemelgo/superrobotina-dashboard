# 📊 SuperRobotina Dashboard

Dashboard de control para SuperRobotina y Melgoza Bot.

## 🌐 Acceso

- **GitHub Pages:** https://asistentemelgo.github.io/superrobotina-dashboard/
- **Servidor Local:** http://100.80.237.62:8081

## 🚀 Inicio Rápido

```bash
# Clonar repositorio
git clone https://github.com/asistentemelgo/superrobotina-dashboard.git

# Entrar al directorio
cd superrobotina-dashboard

# Iniciar servidor local
python3 -m http.server 8081

# Abrir en navegador
http://localhost:8081
```

## 📁 Estructura

```
├── index.html          # Dashboard principal
├── data.json           # Datos del dashboard (generado)
├── dashboard-data.sh   # Script para actualizar datos
├── package.json        # Configuración npm
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions para deploy
```

## 🔄 Actualización de Datos

### Manual
```bash
./dashboard-data.sh
```

### Automática (cron)
```bash
# Ejecutar cada 5 minutos
*/5 * * * * /home/molt/.openclaw/workspace/dashboard/dashboard-data.sh
```

## 🛠️ Tecnologías

- HTML5 / CSS3 / JavaScript vanilla
- Sin frameworks pesados
- Responsive design
- Tailscale para acceso seguro

## 📝 Licencia

MIT - MASolutions 2026
