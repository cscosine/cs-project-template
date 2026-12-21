# Working in VS Code

How to open, build, test and debug a cscosine repository in VS Code, with the script every repository has:

```bash
./open-code.sh [filter]       # Windows: .\open-code.ps1 [filter]
```

It opens VS Code with the `.venv` of the repository active. What it opens depends on the repository:

| Repository | Opens |
|---|---|
| With C++ sources (a `CMakeLists.txt` and a `csCMakeProjectSetup.json`) | One of their builds. A project is built by `csorchestrator run`, a library by the project that builds it. Before the first build of a project: a window for Python only |
| Without | The folder |

The filter chooses among several builds: a part of the build folder's name, or of the compiler (`gcc`, `clang`, `msvc`,
`clang-cl`).

Needed: VS Code with its `code` command on the PATH (the Linux packages and the Windows installer add it; otherwise the
script says which file to open by hand) and, on Linux, gdb to debug.

## The window of a build

The script writes a **workspace file** for the build, `<build>/<repository>.code-workspace`, and opens that, not the folder.
It holds the settings of the build: its folder, configurations, IntelliSense, debugger. The window title shows
`<repository> - <build>`. Each build has its own file and window, so gcc and clang can be open side by side.

To come back: run the script again, or File > Open Recent and pick that workspace. Opening the folder itself (`code .`)
gives a window without the build: CMake Tools would ask for a kit and configure a new build of its own.

The builds are found from the csCMake layout of `csCMakeProjectSetup.json`; CMake is the one that made the build (its path
is in the build's `CMakeCache.txt`).

## The first time in a window

VS Code remembers it:

1. CMake Tools asks "Select a kit": pick **`[Unspecified]`**, the build keeps its own compiler. CMake Tools then
   configures (Output, CMake).
2. Linux: clangd asks to install itself, or to disable the other IntelliSense: yes. Windows (Visual Studio builds):
   nothing to do, IntelliSense comes from CMake Tools.

## Every day

- **Build** (F7) and the configuration, one of those of the build: the status bar.
- **Tests**: the Testing view (Catch2: one entry per test case), run or debug one.
- **Debug**: choose the launch target (status bar), then Run and Debug, "Debug the launch target" (F5, it builds first); with
  Catch2 also "Debug the launch target (Catch2 test spec)" (a test name or a `[tag]`).
- **Install** (for the next libraries, the deployments): command palette, "CMake: Install".
- **csorchestrator**, in a project: "Tasks: Run Task" checks out everything, checks out and builds, builds, or opens the GUI.
