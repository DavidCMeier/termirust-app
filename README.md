# TermiRust

Un terminal para Mac rápido y ligero, pensado para trabajar con varias sesiones a la vez y con agentes como Claude Code y Codex. Arranca en unos 150 ms y gasta unos 32 MB de RAM en reposo.

**[Descargar la última versión](https://github.com/DavidCMeier/termirust-app/releases/latest)**

Necesita un Mac con Apple Silicon (M1 o posterior) y macOS 11 o posterior. Abre el `.dmg` y arrastra TermiRust a Aplicaciones. Está firmado y revisado por Apple, así que se abre sin avisos de seguridad. No se actualiza solo: para tener una versión nueva, vuelve a descargarlo aquí.

En este repositorio están la descarga y los plugins; el código no es público.

## Qué hace

- **Sesiones a la vista**: una barra dice de qué va cada una, qué ejecuta, en qué carpeta y rama está, y si trabaja, te espera o ha terminado.
- **Paneles**: divide la ventana para ver varias sesiones a la vez.
- **Vuelve donde lo dejaste**: al abrirlo recupera las sesiones, y Claude Code, Codex y OpenCode retoman su conversación. Si falla la aplicación, los programas siguen en marcha.
- **Tokens y agentes**: cuánto lleva gastado cada conversación y qué agentes tiene en marcha.
- **Buscar y abrir**: busca en el historial, y abre en tu editor un `fichero:línea` con Cmd+clic.

| Atajo | Acción |
| --- | --- |
| Cmd+T, Cmd+W | Abrir y cerrar una sesión |
| Cmd+1…9, Ctrl+Tab | Ir a otra sesión |
| Cmd+J | Ir a la siguiente que te espera o ha terminado |
| Cmd+R | Cambiar el nombre de la sesión |
| Cmd+B | Mostrar u ocultar la barra |
| Cmd+D, Cmd+Mayús+D | Dividir a la derecha o hacia abajo |
| Cmd+Opción+flechas | Pasar a otro panel |
| Cmd+Mayús+O | Ocultar el panel, sin cerrar su sesión |
| Cmd+F | Buscar |
| Cmd+clic | Abrir el fichero o el enlace |
| Cmd++, Cmd+-, Cmd+0 | Cambiar el tamaño del texto |
| Cmd+, | Ajustes |

## Tokens y agentes en la barra

Lo cuentan los propios agentes con un plugin. Instala el que uses:

```sh
# Claude Code: agentes y permisos
claude plugin marketplace add DavidCMeier/termirust-app
claude plugin install termirust@termirust

# Codex: tokens, agentes y permisos. Después, dales el visto bueno con /hooks dentro de Codex
codex plugin marketplace add DavidCMeier/termirust-app
codex plugin add termirust@termirust
```

Los tokens, el contexto y los límites de Claude Code salen de su línea de estado, que un plugin no puede cambiar. Para conectarla, ejecuta esto **dentro de TermiRust**. Si ya tienes una línea de estado, no la toca y explica cómo combinarlas:

```sh
"$TERMIRUST_BIN" --conectar claude
```

## Privacidad

- TermiRust no se conecta a internet ni envía datos a nadie. Los plugins solo hablan con él, dentro de tu equipo, y fuera de él no hacen nada.
- Al salir guarda el texto de las sesiones en ficheros que solo puede leer tu usuario, y los borra al recuperarlos. Puede incluir claves que se hayan visto en pantalla: si no quieres que se guarde, pon `guardar_pantalla = false` en los ajustes.

## Licencia

TermiRust y sus plugins se pueden usar con la licencia [MIT](LICENSE-MIT) o con la [Apache 2.0](LICENSE-APACHE), la que prefieras. Las de los componentes que usa están dentro de la aplicación, en `Contents/Resources/Licencias`.
