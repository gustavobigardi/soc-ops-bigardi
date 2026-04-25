Welcome — Quick Workspace Tour

- What: This is a small Blazor WebAssembly demo (SocOps) used for the workshop.
- Run: The app is started with `dotnet run --project SocOps/SocOps.csproj`.
- URL: http://localhost:5166 (already opened in your browser).

Key places to look:
- Home page: [SocOps/Pages/Home.razor](SocOps/Pages/Home.razor)
- Main layout and navigation: [SocOps/Layout/MainLayout.razor](SocOps/Layout/MainLayout.razor)
- App entry: [SocOps/Program.cs](SocOps/Program.cs)
- Components to explore: [SocOps/Components/StartScreen.razor](SocOps/Components/StartScreen.razor), [SocOps/Components/GameScreen.razor](SocOps/Components/GameScreen.razor)
- Services and logic: [SocOps/Services/BingoGameService.cs](SocOps/Services/BingoGameService.cs), [SocOps/Services/BingoLogicService.cs](SocOps/Services/BingoLogicService.cs)

Quick ideas to try:
- Change a string in the home page and refresh the browser.
- Modify a component in `SocOps/Components` and observe hot reload behavior.

If you want, I can commit this file and run the app in a terminal task for you.
