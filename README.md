<p align="center">
  <img src="docs/assets/txnyxen-dev-logo.png" alt="TXNyxen Dev" width="210">
</p>

# ⛏️ MineColab Studio

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TXNyxen/minecolab-studio/blob/main/MineColab_Studio.ipynb)
[![Descargar .ipynb](https://img.shields.io/badge/Descargar-.ipynb-34d399)](https://github.com/TXNyxen/minecolab-studio/releases/latest/download/MineColab_Studio.ipynb)
[![Web](https://img.shields.io/badge/Web-txnyxen.github.io%2Fminecolab--studio-34d399)](https://txnyxen.github.io/minecolab-studio/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Servidor de Minecraft en Google Colab** con el mundo guardado en **Google Drive** y túnel público con **[play it](https://playit.gg)**, con una interfaz propia: panel oscuro, 4 temas de color, consola interactiva, barra de progreso y chips de estado.

Inspirado en la idea de MineColab, pero con interfaz y flujo propios: soporta **4 motores**, guarda **cada motor y versión en su propia carpeta** de Drive y trae **autoguardado + copia de seguridad** cada 60 segundos.

## ✨ Características

- 🧩 **4 motores:** Paper (recomendado, con plugins), Vanilla (el servidor oficial de Mojang), Purpur (fork de Paper con más opciones) y Fabric (mods).
- 📁 **Carpetas por motor y versión:** `Mi unidad/MineColab/<motor>-<versión>/` (por ejemplo `paper-1.21.8` o `fabric-1.21.8`). Un desplegable permite cambiar entre los servidores guardados sin reinstalar nada.
- ☕ **Java automático:** instala Java 21, 17 y 25 y elige el que necesita el servidor según su versión (MC 26.x → Java 25; 1.20.5 – 1.21.x → Java 21; 1.17 – 1.20.4 → Java 17).
- 💾 **Autoguardado cada 60 s + backup sin zip:** ejecuta `save-all flush` y copia todos los archivos del servidor tal cual a `Mi unidad/<carpeta base>/backups/<servidor>/`, reemplazando la copia anterior (solo se vuelven a copiar los archivos que cambiaron). Al apagar el servidor se guarda siempre una última copia. El botón **Backup** hace esa misma copia cuando quieras.
- 🔇 **Avisos solo en la consola del notebook:** el notebook pone `broadcast-console-to-ops=false` en `server.properties` para que los mensajes de guardado no aparezcan en el chat de Minecraft.
- 🌐 **play it integrado:** descarga el agente oficial, muestra el enlace de vinculación como enlace clicable y guarda la clave en Drive (`playit-secret.txt`) para reconectarse solo. El botón **Nuevo enlace** sirve para vincular otra cuenta.
- 🎛️ **Interfaz propia:** 100 % `ipywidgets` + HTML (sin puentes de JavaScript), 4 temas (Esmeralda, Nether, Amatista, Diamante), consola para escribir comandos, chips de estado, barra de progreso y contador de jugadores.
- 🔐 **EULA integrada:** casilla para aceptar la EULA de Minecraft desde el propio panel.

## 🚀 Cómo usar

1. Abre el notebook en Colab: **[MineColab_Studio.ipynb](https://colab.research.google.com/github/TXNyxen/minecolab-studio/blob/main/MineColab_Studio.ipynb)** (o descárgalo y súbelo a tu Drive).
2. Ejecuta las celdas **en orden** (1 → 4):
   - **1)** Instala Java 21/17/25 y las dependencias.
   - **2)** Conecta Google Drive.
   - **3)** Motor de MineColab Studio (no hace falta editar nada).
   - **4)** Interfaz: elige motor y versión, pulsa **Instalar**, elige el JAR y la RAM, marca la EULA y pulsa **▶ Iniciar servidor**.
3. Pulsa **🔗 Iniciar Play it**, abre el enlace `https://playit.gg/claim/...`, inicia sesión y aprueba el programa. Después crea en playit.gg un túnel **Minecraft Java → 127.0.0.1:25565** y comparte la dirección `algo.playit.gg` que te asigne.
4. Entra desde Minecraft Java con la misma versión que el servidor.

> ⚠️ Google Colab **no es un hosting permanente**: al cerrar la sesión el servidor se apaga. El mundo y las copias quedan en tu Drive; antes de cerrar pulsa **■ Apagar servidor** y espera el aviso de la copia final.

## 🗂️ Estructura en Google Drive

```
Mi unidad/
└── MineColab/                  ← carpeta base (configurable)
    ├── paper-1.21.8/           ← servidor (mundo, JAR, configuración…)
    ├── fabric-1.21.8/
    ├── playit-secret.txt       ← clave del agente play it
    └── backups/
        ├── paper-1.21.8/       ← copia de seguridad (archivos tal cual, sin zip)
        └── fabric-1.21.8/
```

¿Ya tenías un servidor antiguo en `Mi unidad/Minecraft-server`? Escribe `Minecraft-server` en **Carpeta base** y pulsa **Actualizar**; el notebook lo usa como servidor raíz.

## 📌 Notas

- Las versiones anteriores a Minecraft **1.17** no están soportadas (necesitan Java 8).
- Fabric descarga sus librerías la primera vez que arranca.
- Si el mundo es muy grande y notas lentitud, desmarca el autoguardado y usa el botón **💾 Backup** de vez en cuando.
- El panel está hecho solo con widgets de Python: si no aparece o se queda colgado, vuelve a ejecutar la celda 4.
- Para Forge o versiones no soportadas, sube su JAR a la carpeta del servidor y selecciónalo en la lista de JAR.

## 💬 Contacto

¿Dudas, ideas o simplemente quieres saludar? Escríbeme por Discord: **[txnyxen](https://discord.com/users/1264345594856603759)**.

## ☕ Apóyame

MineColab Studio es gratis y lo seguirá siendo. Si te sirve y quieres darme un empujoncito para seguir creando herramientas para la comunidad, puedes invitarme a un café con PayPal: **[paypal.me/TXNyxenDEV](https://paypal.me/TXNyxenDEV)**. ¡Gracias! 💜

## 🧑‍🤝‍🧑 Créditos

- Logo y web por **[TXNyxen Dev Studio](https://txnyxen.github.io/)**.
- Inspirado en **MineColab**.
- Túnel público con [play it](https://playit.gg).
- Motores: [PaperMC](https://papermc.io), [Purpur](https://purpurmc.org), [Fabric](https://fabricmc.net) y el servidor oficial de Minecraft (Mojang).

## 📄 Licencia

MIT — consulta [LICENSE](LICENSE).
