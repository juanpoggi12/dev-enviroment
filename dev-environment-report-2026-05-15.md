# Informe de entorno de desarrollo

Fecha de relevamiento: 2026-05-15
Usuario: `juani`
Equipo: Windows 11 `10.0 amd64`

## Backups generados

- `C:\Users\juani\OneDrive\Escritorio\gitconfig-backup.zip`
- `C:\Users\juani\OneDrive\Escritorio\codex-backup.zip`
- `C:\Users\juani\OneDrive\Escritorio\vscode-backup.zip`

## Herramientas e IDEs detectados

- Git: `2.45.1.windows.1`
- Visual Studio Code: `1.120.0` (`0958016b2af9f09bb4257e0df4a95e2f90590f9f`, `x64`)
- Visual Studio Community 2022: `17.11.5`
- IntelliJ IDEA Community Edition: carpeta instalada `C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2024.3.4.1`
- JetBrains Local State: `IdeaIC2024.3`, `IntelliJIdea2025.2`, `JetBrainsClient252.23892.409`, `Toolbox`
- Docker Desktop:
  - Docker: `28.0.4`
  - Docker Compose: `v2.34.0-desktop.1`
- Gradle: `8.13`
- SQL Server instalado:
  - `MSSQL15.MSSQLSERVER`
  - `MSSQL15.SQLEXPRESS`
  - `MSSQL16.MSSQLSERVER`

## Lenguajes y runtimes

- Node.js: `v22.19.0`
- npm: `10.9.3`
- Python: `3.13.13`
- Python launcher (`py`): `3.14.2`
- Java compiler: `javac 21.0.7`
- Java runtime usado por Gradle: `Zulu 21.0.7+6-LTS`
- Go: `go1.25.3 windows/amd64`
- .NET SDK: `8.0.403`

No se detectó en `PATH`:

- Cursor CLI
- Bun CLI
- Maven CLI

## Configuración detectada

### Git

Archivo: `C:\Users\juani\.gitconfig`

- user.name: `juanpoggi12`
- user.email: `166873919+juanpoggi12@users.noreply.github.com`
- Git LFS configurado

### VS Code

Instalación:

- `C:\Users\juani\AppData\Local\Programs\Microsoft VS Code`

Configuración de usuario:

- `C:\Users\juani\AppData\Roaming\Code\User\settings.json`

Valores detectados:

- `go.toolsManagement.autoUpdate = true`
- `workbench.colorTheme = "Monokai"`
- `workbench.iconTheme = "material-icon-theme"`
- `security.workspace.trust.untrustedFiles = "open"`
- `editor.inlineSuggest.showToolbar = "always"`
- `github.copilot.nextEditSuggestions.enabled = true`
- `geminicodeassist.project = "gentle-imprint-tj31w"`
- `geminicodeassist.inlineSuggestions.enableAuto = true`
- `diffEditor.codeLens = true`

No se detectó:

- `C:\Users\juani\AppData\Roaming\Code\User\keybindings.json`

Extensiones VS Code detectadas:

- `doggy8088.go-extension-pack`
- `formulahendry.code-runner`
- `golang.go`
- `google.geminicodeassist`
- `jebbs.plantuml`
- `ms-azuretools.vscode-containers`
- `ms-python.debugpy`
- `ms-python.python`
- `ms-python.vscode-pylance`
- `ms-python.vscode-python-envs`
- `ms-vscode-remote.remote-containers`
- `ms-vsliveshare.vsliveshare`
- `msyrus.go-doc`
- `nhoizey.gremlins`
- `openai.chatgpt`
- `pkief.material-icon-theme`
- `premparihar.gotestexplorer`
- `quicktype.quicktype`
- `zxh404.vscode-proto3`

### Cursor

Se detectaron carpetas/config:

- `C:\Users\juani\.cursor`
- `C:\Users\juani\AppData\Roaming\Cursor\User` no contiene `settings.json` ni `keybindings.json`

No se detectó el comando `cursor` en `PATH`.

### Codex

Carpeta principal:

- `C:\Users\juani\.codex`

Conviene conservar:

- `config.toml`
- `auth.json`
- `skills`
- `plugins`
- `rules`

Los archivos de estado/log activos pueden quedar excluidos de backups comprimidos por bloqueo de escritura.

### SSH

Carpeta detectada:

- `C:\Users\juani\.ssh`

Contenido observado:

- `known_hosts`
- `known_hosts.old`

No se detectaron claves privadas en esta revisión.

### Postman

Carpetas detectadas:

- `C:\Users\juani\Postman`
- `C:\Users\juani\AppData\Roaming\Postman`

### JetBrains

Carpetas detectadas:

- `C:\Users\juani\AppData\Roaming\JetBrains`
- `C:\Users\juani\AppData\Local\JetBrains`

### Otras carpetas de entorno útiles para backup

- `C:\Users\juani\.vscode`
- `C:\Users\juani\.cursor`
- `C:\Users\juani\.codex`
- `C:\Users\juani\.docker`
- `C:\Users\juani\.gradle`
- `C:\Users\juani\.nuget`
- `C:\Users\juani\.android`
- `C:\Users\juani\.config`
- `C:\Users\juani\Postman`

## Variables de entorno relevantes

- `JAVA_HOME=C:\Program Files\Zulu\zulu-21\`
- `GOPATH=C:\Users\juani\go`
- `GOROOT=` no definido
- `ANDROID_HOME=` no definido
- `ANDROID_SDK_ROOT=` no definido
- `DOTNET_ROOT=` no definido

Entradas destacadas en `PATH`:

- `C:\Program Files\Zulu\zulu-21\bin\`
- `C:\Program Files\Git\cmd`
- `C:\Program Files\dotnet\`
- `C:\Program Files\Docker\Docker\resources\bin`
- `C:\Program Files\nodejs\`
- `C:\Program Files\Go\bin`
- `C:\Users\juani\AppData\Local\Programs\Python\Python313\Scripts\`
- `C:\Users\juani\AppData\Local\Programs\Python\Python313\`
- `C:\Users\juani\AppData\Local\Programs\Microsoft VS Code\bin`
- `C:\Users\juani\go\bin`
- `C:\Users\juani\AppData\Local\JetBrains\Toolbox\scripts`
- `C:\Users\juani\AppData\Roaming\npm`
- `C:\Users\juani\AppData\Local\OpenAI\Codex\bin`

## Qué conviene guardar sí o sí

- Proyectos: `C:\Users\juani\IdeaProjects`, `C:\Users\juani\source\repos`, `C:\Users\juani\Escritorio`
- Documentos: `C:\Users\juani\Documents`, `C:\Users\juani\OneDrive\Documentos`, `C:\Users\juani\OneDrive\Escritorio`
- Configuración: `.gitconfig`, `.vscode`, `.cursor`, `.codex`, `.ssh`, `Postman`, `JetBrains`
- VMs si las usás: `C:\Users\juani\VirtualBox VMs`, `C:\Users\juani\.VirtualBox`

## Restauración rápida recomendada

1. Reinstalar Git, VS Code, Docker, Java 21, Go, Node.js, .NET SDK, IntelliJ y Visual Studio si los seguís usando.
2. Restaurar `.gitconfig`, `.ssh`, `.vscode`, `.cursor`, `.codex`.
3. Restaurar `Postman` y carpetas de JetBrains si querés conservar estado/configuración.
4. Clonar o copiar tus proyectos.
5. Verificar credenciales, tokens, extensiones y SDK paths.

## Notas

- El backup de `.gitconfig` quedó generado en `OneDrive\Escritorio`.
- El backup de `.codex` excluyó algunos archivos activos de SQLite/log por estar bloqueados en uso.
- `vscode-backup.zip` quedó copiado en `OneDrive\Escritorio`.
