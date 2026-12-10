# Swift MCP Server

A [Model Context Protocol](https://modelcontextprotocol.io) server that helps AI agents write Swift that is **correct for every OS version you support**, and gives them **compiler-level** access to your code through SourceKit-LSP.

Each iOS release brings new APIs, and often a better way to do the same job. The best apps use the newest API where it exists and keep a fallback for older versions. With this server, an agent can work that way on its own. The agent looks up which iOS version each API needs, writes the `if #available` branches, and then uses the server to check with the real SDK that the file compiles at every version you support.

- **OS version availability** — check a file against iOS 13, 15, 17, 26… with the real SDK, and look up when any Apple API was introduced or deprecated. Agents get `if #available` branches right before you build, not after a crash on an old device.
- **Semantic navigation and refactoring** — definitions, references, implementations, call and type hierarchies, workspace-wide renames, diagnostics and fix-its, all answered by the compiler instead of text search.

It runs over `stdio` or HTTP, so it works with Claude Code, Claude Desktop, Cursor, VS Code and any other MCP client.

## Quick look

An agent writes a SwiftUI screen for an app that supports iOS 15. Before it hands the code back, it asks the server which versions the file actually compiles on:

```text
Availability of Screen.swift on iOS:
  iOS 13.0: ❌ 5 issue(s) — ContentUnavailableView, Observable(), scrollContentBackground, sheetPresentationController, …
  iOS 15.0: ❌ 4 issue(s) — ContentUnavailableView, Observable(), scrollContentBackground, …
  iOS 16.0: ❌ 3 issue(s) — ContentUnavailableView, Observable(), …
  iOS 17.0: ✅ compiles (1 deprecated)
Lowest checked version that compiles without changes: iOS 17.0.
```

The agent now knows exactly which APIs need a newer OS. It keeps them for the versions that have them and adds a fallback for the others:

```swift
if #available(iOS 17.0, *) {
    ContentUnavailableView("No documents", systemImage: "doc")
} else {
    LegacyEmptyStateView(title: "No documents", systemImage: "doc") // your own fallback view
}
```

Then it checks again, until every version from iOS 15 up compiles. Users on iOS 17 and later get the newest API; users on iOS 15 and 16 still get a working screen.

## When to use it

Many editors and agents now include a Swift language server, so plain "go to definition" is often already covered. This server is still useful when you need:

- **Availability checks.** In a Swift package, a language server type-checks for the Mac it runs on, so it does not report that an API is too new for your iOS deployment target. The availability tools in this server check against the iOS (or other platform) SDK of your installed Xcode, at the versions you choose.
- **One Swift setup for every client.** Configure it once and use the same tools from Claude Code, Claude Desktop, Cursor or VS Code.
- **Tools an agent can call directly.** Call and type hierarchies, workspace-wide rename and fix-its are exposed as simple MCP tools with plain-text results, so an agent can use them without an editor.

## Requirements

- macOS with the Xcode toolchain
- Swift 5.9 or later to build
- `sourcekit-lsp` available through Xcode or on `PATH` (bundled with the toolchain)
- Xcode 26 or later for `api_availability` on Objective-C frameworks

The core navigation tools work with any recent toolchain. The index-backed tools (`search_workspace_symbols`, `rename_symbol`, `call_hierarchy`, `type_hierarchy`, `get_implementations`) and the `code_actions` fix-its work best with Xcode 16 / Swift 6 or later, which include the background indexing that these tools need.

## Installation

```bash
swift build --configuration release
```

The binary is produced at `.build/release/swift-mcp-server`.

### Claude Code

```bash
claude mcp add swift-mcp -- /path/to/swift-mcp-server/.build/release/swift-mcp-server --transport stdio --workspace /path/to/project
```

### Other MCP clients

Point any MCP client that speaks `stdio` at the built binary:

```json
{
  "mcp": {
    "servers": {
      "swift-mcp-server": {
        "command": "/path/to/swift-mcp-server/.build/release/swift-mcp-server",
        "args": ["--transport", "stdio", "--workspace", "/path/to/project"]
      }
    }
  }
}
```

A ready-to-use example for VS Code lives in [`vscode-mcp-config.json`](vscode-mcp-config.json).

## Usage

Run over STDIO (for editors and AI clients):

```bash
.build/release/swift-mcp-server --transport stdio --workspace /path/to/project
```

Run over HTTP (for local API use and testing):

```bash
.build/release/swift-mcp-server --transport http --workspace /path/to/project --port 8080
```

The workspace may be passed with `--workspace <path>` or as a positional argument. A helper script is also provided:

```bash
./swift-mcp.sh build
./swift-mcp.sh health
./swift-mcp.sh stdio
```

## Tools

Line and character arguments are **0-based**.

**OS version availability**

| Tool | Purpose | Arguments |
| --- | --- | --- |
| `check_availability` | Type-check a file at a minimum OS version and list every API that needs a newer OS (with the version it needs), deprecated APIs, and APIs that still work at that version but are deprecated in a newer OS | `file_path`, `minimum_version`, `platform`, `module_files` |
| `check_availability_matrix` | Same check at several versions at once, e.g. `["13", "15", "17", "26"]`, reporting the lowest that compiles | `file_path`, `versions`, `platform`, `module_files` |
| `api_availability` | When an SDK API was introduced, deprecated or removed — SwiftUI, UIKit, Foundation, SwiftData and more, including Objective-C frameworks | `symbol` (`Type`, `Type.member`, `Type.method(label:)`), `modules`, `platform` |

`platform` is `iOS` (default), `macOS`, `tvOS`, `watchOS` or `visionOS`.

**Navigation & search**

| Tool | Purpose | Arguments |
| --- | --- | --- |
| `find_symbols` | List symbols declared in a file, filtered by name | `file_path`, `name_pattern` |
| `search_workspace_symbols` | Find symbols by name across the whole workspace | `query` |
| `find_references` | Find every reference to the symbol at a position | `file_path`, `line`, `character` |
| `get_definition` | Resolve the definition of the symbol at a position | `file_path`, `line`, `character` |
| `get_implementations` | Find concrete implementations of a protocol requirement or method | `file_path`, `line`, `character` |

**Inspection**

| Tool | Purpose | Arguments |
| --- | --- | --- |
| `get_hover_info` | Type and documentation for the symbol at a position | `file_path`, `line`, `character` |
| `get_diagnostics` | Compiler errors and warnings for a file | `file_path` |

**Structure**

| Tool | Purpose | Arguments |
| --- | --- | --- |
| `call_hierarchy` | Callers (`incoming`) or callees (`outgoing`) of a function | `file_path`, `line`, `character`, `direction` |
| `type_hierarchy` | `supertypes` or `subtypes`/conformers of a type | `file_path`, `line`, `character`, `direction` |

**Editing** (writes to disk)

| Tool | Purpose | Arguments |
| --- | --- | --- |
| `format_document` | Format a file and return the resulting edits | `file_path` |
| `rename_symbol` | Rename a symbol across the workspace and apply the edits | `file_path`, `line`, `character`, `new_name` |
| `code_actions` | List compiler fix-its / refactorings on a line, or `apply` one by title | `file_path`, `line`, `apply` |

The server also implements `initialize`, `tools/list`, `tools/call`, `resources/list`, and `resources/read`, and exposes a `swift://workspace` resource describing the active workspace.

## How the availability tools work

- The file is compiled together with the rest of its SwiftPM target, or the app folder of its Xcode project, so types from other files resolve. Code inside `if #available` is understood, so correctly guarded code passes.
- For a SwiftPM package, the target's dependencies are built for the checked platform and version first (cached under `~/Library/Caches/swift-mcp-server`), so `import` works. If a dependency itself does not build at that version, the report says which API in it needs a newer OS.
- For an Xcode project, modules come from Xcode's last build in DerivedData. Build the app once if a module is reported missing.
- If an import still cannot be resolved, the result is marked **not checked** rather than passing, because the compiler stops at a missing module.
- `check_availability` also type-checks the file at the newest OS version of the SDK. An API that works at your deployment target but is deprecated in a newer OS is reported as a warning, with a fix: use the replacement API in an `if #available` branch and keep the old code in `else`. Code already in such an `else` branch is not reported.
- Errors in other files of the module do not hide errors in the checked file.
- `api_availability` reads the SDK's module interfaces, generating the Swift view of Objective-C frameworks with `swift-synthesize-interface`. The first lookup per SDK takes a few seconds; later lookups come from a cache.

## How the language tools work

The server keeps a single SourceKit-LSP session bound to the workspace and translates each MCP tool call into the matching LSP request:

| Tool | Request |
| --- | --- |
| `find_symbols` | `textDocument/documentSymbol` (filtered by name) |
| `search_workspace_symbols` | `workspace/symbol` |
| `find_references` | `textDocument/references` |
| `get_definition` | `textDocument/definition` |
| `get_implementations` | `textDocument/implementation` |
| `get_hover_info` | `textDocument/hover` |
| `get_diagnostics` | `textDocument/publishDiagnostics` |
| `call_hierarchy` | `textDocument/prepareCallHierarchy` + `callHierarchy/incomingCalls` \| `outgoingCalls` |
| `type_hierarchy` | `textDocument/prepareTypeHierarchy` + `typeHierarchy/supertypes` \| `subtypes` |
| `format_document` | `textDocument/formatting` |
| `rename_symbol` | `textDocument/rename` (edits applied to disk) |
| `code_actions` | `textDocument/codeAction` (an applied action writes its edits to disk) |
| `check_availability`, `check_availability_matrix` | `swiftc -typecheck` with the platform's SDK and deployment target (not LSP) |
| `api_availability` | The SDK's `.swiftinterface` files and `swift-synthesize-interface` (not LSP) |

> The index-backed tools use the global index of SourceKit-LSP. Right after startup, the index may still be building. These tools then wait, for a limited time, until the index is ready. At startup, the server also starts to build the index in the background, so the first call is not slower than the others. `rename_symbol` and an applied `code_actions` change files on disk.

The server deliberately wraps only operations that need the compiler. Summaries, explanations and code generation are left to the client, which already does them well from source text.

## Languages

Every tool works on Swift, including SwiftUI.

Objective-C, C, and C++ are also supported. The server selects the LSP `languageId` from the file extension (`.m` → objective-c, `.mm` → objective-cpp, `.h` → objective-c, `.c` → c, `.cpp`/`.cc`/… → cpp), so SourceKit-LSP routes those files to `clangd`. C-family files additionally require a `compile_commands.json` in the workspace so `clangd` can resolve compiler arguments — pure SwiftPM packages do not emit one, so generate it from your build (e.g. an Xcode or CMake export) for mixed Swift/Objective-C projects.

## Project layout

```text
Sources/
├── SwiftMCPServer/      CLI entry point
├── SwiftMCPCore/        MCP protocol, transports, and configuration
├── SourceKitLSP/        standalone SourceKit-LSP client
└── APIAvailability/     OS-version availability checks and SDK API lookup

Tests/
└── SwiftMCPServerTests/ protocol and SourceKit-LSP integration tests
```

`SourceKitLSP` depends only on Foundation and swift-log and knows nothing about MCP, so you can also use it on its own as a SourceKit-LSP client.

## Development

```bash
swift test
```

Tests cover the JSON-RPC / MCP request and response shapes, the exposed tool surface, and the SourceKit-LSP-backed operations end-to-end. Tests that require SourceKit-LSP skip automatically when it is unavailable.

## Notes

- Logs are written to `stderr` so STDIO MCP output stays clean.
- HTTP mode supports automatic port selection via `--port-min` / `--port-max`.
- Set `SOURCEKIT_LSP_PATH` to use a specific `sourcekit-lsp` binary (e.g. a custom toolchain); otherwise common install locations are probed.

## License

See [LICENSE](LICENSE).
