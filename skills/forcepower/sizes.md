# Forcepower: Sizes

The numbers the Size rule in `skills/forcepower/structure.md` uses: when to look at a file, never what to split.

| Language | Comfortable | Check | Record |
|---|---|---|---|
| Python, Ruby, JavaScript, TypeScript | up to 300 | over 500 | over 1,000 |
| Kotlin, Swift | up to 400 | over 600 | over 1,200 |
| Java, C#, PHP, and any language not listed | up to 500 | over 1,000 | over 2,000 |
| Dart | up to 800 | over 1,000 | over 2,000 |
| Go, Rust | up to 800 | over 1,500 | over 2,500 |
| C, C++ | up to 1,000 | over 2,000 | over 3,000 |

- **Function size**: 100 lines, or 200 for a UI build method or a declarative tree (a widget tree, a JSX return, a SwiftUI body).
- **Counting**: a file's line count as it stands, blank lines and comments included. Not counted: generated code (a header saying so, or a generated-file name pattern the project's build uses, such as `*.g.dart` or `*.pb.go`), data, configuration, migrations and documentation. A test file counts half its lines.
- **The project's own rule**: look for a size rule in the CLAUDE.md and AGENTS.md at the repository root. It replaces the rows of the languages it names, or every row when it names none. A rule with one number (for example "keep files under 400 lines") is both the Comfortable and the Check size, and the Record size is twice it.
