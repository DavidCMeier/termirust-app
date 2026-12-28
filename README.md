# TermiRust

Un terminal para Mac y Windows rápido y ligero, pensado para trabajar con varias sesiones a la vez y con agentes como Claude Code y Codex. En un Mac arranca en unos 150 ms y gasta unos 40 MB de RAM en reposo.

## Descarga

- **Mac**: **[descargar la última versión](https://github.com/DavidCMeier/termirust-app/releases/latest)**. Necesita Apple Silicon (M1 o posterior) y macOS 11 o posterior. Abre el `.dmg` y arrastra TermiRust a Aplicaciones. Está firmado y revisado por Apple, así que se abre sin avisos de seguridad. No se actualiza solo: para tener una versión nueva, vuelve a descargarlo aquí.
- **Windows**: en camino, por la tienda de Microsoft. Necesitará Windows 11, o Windows 10 desde la versión 2004, de 64 bits (x64). El enlace estará aquí cuando se publique.

En este repositorio están la descarga para Mac y los plugins; el código no es público.

## Qué hace

- **Sesiones a la vista**: una barra dice de qué va cada una, qué ejecuta, en qué carpeta y rama está, y si trabaja, te espera o ha terminado.
- **Paneles**: divide la ventana para ver varias sesiones a la vez.
- **Más ventanas**: lleva una sesión a su propia ventana sin cortar lo que esté haciendo. Al cerrarla, vuelve a la principal.
- **Vuelve donde lo dejaste**: al abrirlo recupera las sesiones, y Claude Code, Codex y OpenCode retoman su conversación. Si falla la aplicación, en Mac los programas siguen en marcha.
- **Tokens y agentes**: cuánto lleva gastado cada conversación y qué agentes tiene en marcha.
- **Buscar y abrir**: busca en el historial, y abre en tu editor un `fichero:línea` con Cmd+clic (Ctrl+clic en Windows).
- **Empieza como quieras**: elige con qué se abre cada sesión, sea otra shell o cualquier orden, como `ssh servidor` o `claude`.

| En Mac | En Windows | Acción |
| --- | --- | --- |
| Cmd+T, Cmd+W | Ctrl+Mayús+T, Ctrl+Mayús+W | Abrir y cerrar una sesión |
| Cmd+1…9, Ctrl+Tab | Alt+1…9, Ctrl+Tab | Ir a otra sesión |
| Cmd+J | Ctrl+Mayús+J | Ir a la siguiente que te espera o ha terminado |
| Cmd+R | Ctrl+Mayús+R | Cambiar el nombre de la sesión |
| Cmd+B | Ctrl+Mayús+B | Mostrar u ocultar la barra |
| Cmd+D, Cmd+Mayús+D | Ctrl+Mayús+D, Ctrl+Mayús+E | Dividir a la derecha o hacia abajo |
| Cmd+Opción+flechas | Ctrl+Mayús+flechas | Pasar a otro panel |
| Cmd+Mayús+O | Ctrl+Mayús+O | Ocultar el panel, sin cerrar su sesión |
| Cmd+Mayús+N | Ctrl+Mayús+N | Llevar la sesión a otra ventana |
| Cmd+C, Cmd+V | Ctrl+C, Ctrl+V, también con Mayús | Copiar y pegar. En Claude Code, también imágenes |
| Clic derecho en el texto | igual | Menú para copiar y pegar |
| Clic derecho en una sesión | igual | Menú para verla en un panel o en otra ventana, cambiarle el nombre o cerrarla |
| Cmd+F | Ctrl+Mayús+F | Buscar |
| Cmd+clic | Ctrl+clic | Abrir el fichero o el enlace |
| Cmd++, Cmd+-, Cmd+0 | Ctrl++, Ctrl+-, Ctrl+0 | Cambiar el tamaño del texto |
| Cmd+, | Ctrl+Mayús+P | Ajustes |

En los programas que usan el ratón, como Vim o tmux, el menú del texto sale con Mayús+clic derecho. En Windows, Ctrl+C sin nada seleccionado corta el programa, como siempre.

## Ajustes

Cmd+, (Ctrl+Mayús+P en Windows) los enseña encima de las sesiones, que siguen en marcha. Se cambian con el ratón o con las flechas y la barra espaciadora, se aplican al momento y se guardan solos. La última línea abre su fichero, para lo que se escribe a mano.

## Elegir con qué empieza cada sesión

De serie, con tu shell de siempre, que en Windows es `cmd`. Se cambia en los ajustes, que proponen las shells que encuentran en tu equipo. Para usar otra orden, escríbela en su fichero:

```toml
programa_inicial = "ssh servidor"
```

Vale `zsh`, `bash`, `fish` o `nu` en Mac; `powershell`, `pwsh`, `cmd` o `bash` (el de Git) en Windows, y en los dos cualquier otra orden. Se aplica a las sesiones que abras después.

En Windows, la barra sigue la carpeta y la rama en `cmd`, y también en PowerShell y Git Bash si los eliges aquí. Si los abres a mano dentro de `cmd`, se ve la carpeta desde la que los abriste.

## Tokens y agentes en la barra

Lo cuentan los propios agentes con un plugin. Instala el que uses. En Windows, el de Claude Code necesita [Git para Windows](https://git-scm.com/downloads/win):

```sh
# Claude Code: agentes y permisos
claude plugin marketplace add DavidCMeier/termirust-app
claude plugin install termirust@termirust

# Codex: tokens, agentes y permisos. Después, dales el visto bueno con /hooks dentro de Codex
codex plugin marketplace add DavidCMeier/termirust-app
codex plugin add termirust@termirust
```

Los tokens, el contexto y los límites de Claude Code salen de su línea de estado, que un plugin no puede cambiar. Para conectarla, ejecuta esto **dentro de TermiRust** (en Windows, desde Git Bash). Si ya tienes una línea de estado, no la toca y explica cómo combinarlas:

```sh
"$TERMIRUST_BIN" --conectar claude
```

## Privacidad

- TermiRust no se conecta a internet ni envía datos a nadie. Los plugins solo hablan con él, dentro de tu equipo, y fuera de él no hacen nada.
- Al salir guarda el texto de las sesiones en ficheros que solo puede leer tu usuario, y los borra al recuperarlos. Puede incluir claves que se hayan visto en pantalla: si no quieres que se guarde, desactívalo en los ajustes.

## Licencia

TermiRust y sus plugins se pueden usar con la licencia [MIT](LICENSE-MIT) o con la [Apache 2.0](LICENSE-APACHE), la que prefieras. Las de los componentes que usa están dentro de la aplicación, en la carpeta `Licencias`.
