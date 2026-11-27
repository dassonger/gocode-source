# GoCode

GoCode is a native macOS IDE for editing source files, running programs with local developer tools, and working with Git and SSH. It is written in Swift using AppKit. Open a folder to browse a project, switch between files from the editor’s file picker, and run the active file with output in the built-in console.

> This guide documents the available GoCode 1.4 source tree. The supplied `GoCode-5.2.0-full.zip` could not be opened, so the features, paths, and build commands for 5.2.0 still need verification.

## Install and open

GoCode 1.4 requires **macOS 13 or later**. The universal build supports **Apple Silicon and Intel**. If your copy includes `GoCode-1.4-macOS.dmg`, open it and drag `GoCode.app` into Applications. The bundled build script also creates a local copy of the app from source. See [Build from source](#build-from-source).

GoCode uses external tools for language execution. Install the tools for the languages you plan to run. Editing text files requires only the app.

## Work in GoCode

1. Drag files or a folder from Finder onto the window, or use **Файл** to open them. GoCode shows the project tree when you open a folder. Double-click a file to open it or a subfolder to expand it. Recent folders are listed under **Файл → Недавние папки**.
2. Use the top-right picker to switch between open files. The adjacent name and extension controls set the suggested filename for saving. A dot beside the filename marks unsaved changes. GoCode prompts before closing a file with unsaved changes.
3. Press **⌘S** to save or **⌘Return** to run the active file. GoCode asks you to save a new or modified file before running it. The runner uses the open project folder as its working directory, or the file’s containing folder when no project is open.
4. Read standard output, errors, and the exit code in the console. Type into the console input field and press **Return** to send a line to the running program. Press **⌘.** to stop it.

The interface is mostly in Russian. The editor supports find, undo and redo, indentation copied from the preceding line, and lightweight syntax highlighting for code and markup. GoCode opens regular text files up to 10 MB and preserves supported encodings when saving, including UTF-8 and UTF-16 files with a byte-order mark.

| Action | Shortcut | Menu |
| --- | --- | --- |
| New file | ⌘N | Файл → Новый файл |
| Open files | ⌘O | Файл → Открыть файл… |
| Open project folder | ⇧⌘O | Файл → Открыть папку… |
| Save / Save As | ⌘S / ⇧⌘S | Файл → Сохранить / Сохранить как… |
| Close active file | ⌘W | Файл → Закрыть вкладку |
| Find in active file | ⌘F | Правка → Найти… |
| Toggle project tree | ⌥⌘1 | Вид → Дерево проекта |
| Run active file | ⌘Return | Запуск → Запустить текущий файл |
| Stop the current job | ⌘. | Запуск → Остановить |

If files are added outside the editor, use **Вид → Обновить дерево проекта** to refresh the tree.

### Language tools

| Files | Tool or behavior |
| --- | --- |
| `.py`, `.pyw` | Python 3 via `python3 -u` |
| `.js`, `.mjs`, `.cjs` | Node.js via `node` |
| `.ts`, `.tsx`, `.mts`, `.cts` | Node.js and an available `tsx`, resolved by `npx --no-install tsx` |
| `.c` | Clang via `clang` |
| `.cc`, `.cpp`, `.cxx`, `.c++` | Clang via `clang++` |
| `.rs` | Rust via `rustc` |
| `.cs` | The .NET SDK via `dotnet run --project` for a detected C# project, or `dotnet run --file` with an SDK that supports file-based apps |
| `.java` | A JDK with Java source-file launching via `java <file>` |
| `.go`, `.swift` | `go run`, `swift` |
| `.php`, `.rb`, `.kt`, `.kts`, `.lua` | `php`, `ruby`, `kotlin`, `lua` |
| `.sh`, `.zsh`, `.fish` | `bash`, `zsh`, `fish` |
| `.pl`, `.r`, `.dart` | `perl`, `Rscript`, `dart run` |
| `.html`, `.htm` | macOS opens the saved file in its default app for HTML |

The C, C++, and Rust actions compile the selected file into a temporary directory and run the executable if compilation succeeds. For a multi-file build, a development server, a test suite, or an extension without a run rule, use **Запуск → Локальная команда…** and enter your project command. For a Python prompt, use **Запуск → Интерактивный Python**. The console runs one job at a time and uses pipes for input and output. Use Terminal for programs that require a full terminal session.

### Git and SSH

- **Local Git.** Open an existing repository folder or a file inside it. The **Git** menu shows the short status, stages the current saved file, commits staged changes, and pushes using the repository’s configuration. Git output appears in the console. Configure your Git identity, remote, and credentials with your usual Git tools.
- **SSH.** Open **SSH → Настройки подключения…** and enter a host such as `user@server`, a port (default `22`), and an optional remote folder. **Подключиться в Terminal** opens an interactive connection in macOS Terminal. **Выполнить команду…** runs a single remote command and puts its output in GoCode. The latter uses SSH batch mode, so set up authentication and trust the host in OpenSSH before using it. Connection fields apply to the current GoCode session.
- **Remote Git shortcuts.** Enter `/status`, `/commit Your message`, or `/push` in the SSH command dialog. Set the remote folder to the repository if you want the commands to run there. The commit uses changes already staged on the remote machine.

## Build from source

On macOS, install Xcode or the Xcode Command Line Tools. If you need the Command Line Tools, run `xcode-select --install`. Open Terminal in the GoCode folder that contains `Source/`, and run:

```bash
xcrun --find swiftc
xcrun --sdk macosx --show-sdk-path
bash Source/build.sh "$PWD/GoCode-Dev.app"
open "$PWD/GoCode-Dev.app"
```

The script compiles the Swift sources for `arm64` and `x86_64` with a macOS 13 deployment target, combines the binaries with `lipo`, assembles the app bundle, and signs it ad hoc for local use. It uses Apple's SDK and system tools. The build has no package-manager dependency. Running `bash Source/build.sh` without an output argument writes to `GoCode.app` next to `Source/`. Use a separate output path to keep the packaged app available while you work. Close the development app before rebuilding it.

Use these commands to inspect the result.

```bash
xcrun lipo -archs "GoCode-Dev.app/Contents/MacOS/GoCode"
plutil -lint "GoCode-Dev.app/Contents/Info.plist"
codesign --verify --strict "GoCode-Dev.app"
```

The architecture check should report both `arm64` and `x86_64`. The development app still uses the original bundle identifier until you change `CFBundleIdentifier`, so macOS preferences can be shared between the two copies.

## Customize GoCode manually

Edit the files under `Source/` with any text editor, then rebuild and reopen your development app. The window and menus are defined directly in Swift.

`main.swift` starts AppKit and coordinates the window, project folder, open documents, and menu actions. Each `CodeDocument` in `Editor.swift` owns an editor view and tracks its filename, encoding, saved text, and unsaved changes. When you run a file, `main.swift` saves it if needed, `Commands.swift` turns its extension into a `Job`, and `Console.swift` uses Foundation’s `Process` to run that job and display its output.

| Change you want to make | Where to edit |
| --- | --- |
| Window size, split panes, sidebar, or file controls | `Source/main.swift` → `buildWindow()`, `makeEditor()`, `makeSidebar()`, `makeConsole()` |
| Menu text, shortcuts, dialogs, or About credits | `Source/main.swift` → `buildMenu()`, `showAbout()`, and the relevant dialog methods. UI strings are inline in Swift. |
| Default filename, editor font, indentation, or syntax colors | `Source/Editor.swift` → `CodeDocument.defaultName`, the editor setup in `CodeDocument.init`, `EditorText.insertNewline`, or `CodeDocument.queueHighlight()` |
| Extensions offered in the filename picker | `Source/main.swift` → `formats` |
| How an extension runs | `Source/Commands.swift` → `Commands.run(_:project:)` |
| Console behavior, runtime search paths, or the project tree’s file listing | `Source/Console.swift` → `Console.start(_:)`, `Console.send(_:)`, `Console.stop()`, or `FileNode.children` |
| File encodings, save behavior, or recent folders | `Source/main.swift` → `openFile(_:)`, `save(_:choose:)`, or `selectProject(_:)` |
| Git actions or SSH settings and remote commands | `Source/main.swift` → Git and SSH handlers. See `Source/Commands.swift` for SSH arguments and shortcut mappings. |
| App name, bundle identifier, or version | `Source/Info.plist`. If you rename the executable, update its output path in `Source/build.sh` too. |
| App icon | Replace `Source/GoCode.icns`. If you rename the icon file, update both `CFBundleIconFile` in the plist and the copy step in the build script. |

### Add a `.bash` file format

1. In `Source/main.swift`, add `"bash"` to the `formats` array next to `"sh"`.
2. In `Source/Commands.swift`, include `"bash"` in the existing shell rule.

   ```swift
   case "sh", "bash": command = "exec bash \(path)"
   ```

   The existing `path` variable already quotes the filename for the shell. Keep using it so filenames with spaces work.
3. In `Source/Editor.swift`, add `"bash"` to the extension list that selects `Self.hashCode` so Bash comments use the existing shell syntax rules.
4. Rebuild. Create a file in GoCode, choose `.bash`, and save it as `hello world.bash`. Enter `printf '%s\n' 'Hello from GoCode'`, then press **⌘Return**. The console should show the message and exit code `0`.

### Check a manual change

- Open a disposable folder and switch between two files, including one with spaces in its name. Edit both, save one, and check that closing the other prompts about unsaved changes.
- Use a small Python file with `print(input("Name: "))` to check console output and input. With the program waiting at the prompt, use **⌘.** to check stopping.
- If you changed Git or SSH behavior, start with Git status in a local test repository or a read-only command on a host you control.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `xcrun` or the macOS SDK is unavailable | Install Xcode or the Command Line Tools and inspect the selected developer directory with `xcode-select -p`. |
| A language command works in Terminal but GoCode reports it missing | GoCode launches commands through a non-interactive shell. Check the path used in `Console.start(_:)`; tools installed through a shell version manager may require an explicit path or environment setup. |
| A supported language fails on a project with several source files | Use **Запуск → Локальная команда…** to run the project’s own build or run command from its root folder. |
| A file will not open | Check that it is a regular text file of 10 MB or less, in UTF-8 or UTF-16 with a byte-order mark. |
| SSH works in Terminal but fails in the GoCode console | Check that the same destination, port, host trust, and credentials work with OpenSSH in batch mode. Use the Terminal option for interactive prompts. |

GoCode credits **iliziroff** in its About panel. The available source snapshot contains no explicit license file. Check the applicable license with the project maintainer before redistributing a modified build.
