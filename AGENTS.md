# AGENTS.md — Agent instructions for this repository

Mandatory development checklist
- Lint: `dotnet format` (or your preferred linter)
- Build: `dotnet build SocOps/SocOps.csproj`
- Test: `dotnet test` (repo has no tests by default)

Quick commands
- Run (dev): `dotnet run --project SocOps/SocOps.csproj` — Dev URL: http://localhost:5166

Key files (start here)
- App entry: `SocOps/Program.cs`
- Main layout: `SocOps/Layout/MainLayout.razor`
- Home page & examples: `SocOps/Pages/Home.razor`, `SocOps/Components/StartScreen.razor`
- Services: `SocOps/Services`

Docs (link, don't duplicate)
- Overview & run: [README.md](README.md)
- Workshop/lab guide: [workshop/](workshop/)

Conventions
- Keep edits minimal and focused; link to existing docs.
- Prefer updating `AGENTS.md` over creating `.github/copilot-instructions.md` unless requested.

If you'd like, I can commit this change and open a PR, or expand area-specific guidance.
