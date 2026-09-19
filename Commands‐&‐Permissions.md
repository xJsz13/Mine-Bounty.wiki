# ⌨️ Comandos y Permisos

Aquí tienes la lista completa de comandos disponibles en MineBounty y sus respectivos nodos de permisos.

## 📜 Comandos

| Comando principal | Aliases alternativos | Descripción | Permiso requerido |
| :--- | :--- | :--- | :--- |
| `/minebounty` | `/bounty`, `/caza`, `/cazarecompensas` | Abre el menú GUI principal del plugin. | Ninguno (Todos) |
| `/minebounty set <jugador> <cant>` | `/bountyset` | Coloca o incrementa una recompensa a un jugador. | `minebounty.set` |
| `/minebounty check <jugador>` | `/bountycheck` | Consulta la recompensa activa de un usuario. | `minebounty.check` |
| `/minebounty help` | `/bountyhelp` | Abre el menú GUI interactivo de ayuda. | Ninguno (Todos) |
| `/minebounty top` | `/boutytop` | Abre directamente el menú Top de más buscados. | Ninguno (Todos) |
| `/minebounty reload` | `/bountyreload` | Recarga los archivos de configuración del plugin. | `minebounty.admin` |

## 🛡️ Nodos de Permisos Especiales

* `minebounty.admin`: Permite ejecutar la recarga general del plugin y comandos administrativos.
* `minebounty.bountyself`: Permite a los administradores (y usuarios con rango `op`) colocarse recompensas a sí mismos para realizar pruebas en el servidor de forma segura.