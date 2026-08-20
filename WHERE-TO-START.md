# Donde iniciar firstmate + Claude Code

**Ubicacion por defecto (WorkingDirectory de Herdr.lnk):**
```
D:\Respaldo Proyectos\GitHub\05-forks\firstmate
```

**Home operativo (proyectos / registry / state):**
```
D:\Respaldo Proyectos\firstmate-home
```

## Flujo recomendado

1. Doble clic **Herdr** en el Escritorio (abre en la carpeta firstmate).
2. En un pane: `claude` (o `pi` / `grok` / `kimi`).
3. Firstmate ve `projects/` via `FM_HOME` = firstmate-home (25 junctions a D:\...\GitHub\).

## Nuevo proyecto

- Clonar o crear el repo bajo el tier correcto, ej.:
  `D:\Respaldo Proyectos\GitHub\02-products\mi-nuevo-proyecto`
- Anadir linea en `D:\Respaldo Proyectos\firstmate-home\data\projects.md`
- Crear junction:
  `cmd /c mklink /J "D:\Respaldo Proyectos\firstmate-home\projects\mi-nuevo-proyecto" "D:\Respaldo Proyectos\GitHub\02-products\mi-nuevo-proyecto"`
- Seguir trabajando **desde** firstmate (esta carpeta), no desde el repo suelto, si quieres fleet/crewmates.

Actualizado: 2026-07-28
## Second brain (archivo + tokens)

- Vault: `D:\obsidian-mind`
- Protocolo: `D:\obsidian-mind\brain\SECOND-BRAIN-PROTOCOL.md`
- Mapa barato: `D:\obsidian-mind\work\token-savings\index.md`
- Todo durable se archiva ahi por defecto, **sin importar el CLI**.
