Quiz Application

Projektbeskrivning
Detta projekt är en quiz-applikation som hämtar frågor från Open Trivia Database (OTDB) och presenterar dem för användaren. Applikationen är byggd med C# och WinForms, och syftar till att ge användarna en enkel och rolig upplevelse av att svara på frågor.

Funktioner
- Hämtar frågor från ett API: Använder Open Trivia DB för att få frågor i realtid.
- Enkelt användargränssnitt: Tydliga frågor och svarsalternativ i ett grafiskt gränssnitt.
- Objektorienterad design: Programmet är strukturerat med klasser och arv för att stödja framtida utvidgningar.
- Filhantering: Resultat sparas till fil för att hålla reda på användarens prestationer.
- Poängräkning: Denna funktion är frivillig och spårar antal korrekta svar.

Komma igång

Förutsättningar
- .NET Framework
- Visual Studio
- Git 

Installation
1. Klona projektet: git clone https://github.com/Glockiish/SlutprojektProgrammering2
2. Öppna projektet i Visual Studio.
3. Bygg och kör applikationen.

Användning
Starta programmet, och en fråga kommer att hämtas från API:et. Välj ett svar och tryck på "Nästa fråga" för att få nästa fråga. Resultatet sparas till en fil.

Teknologier
- C#: Programmeringsspråket för applikationen.
- WinForms: För det grafiska användargränssnittet.
- HttpClient: För att kommunicera med Open Trivia DB.
- JSON.NET: För att hantera JSON-data.

Projektstruktur
- ApiClient.cs: Klass för att hantera API-anrop.
- QuizQuestion.cs: Klass som representerar en quizfråga.
- MainForm.cs: Huvudgränssnittet för applikationen.
- results.txt: Fil där användarens resultat sparas.

Utvärdering
Detta projekt är en del av kursen Programmering 2 och syftar till att träna och examinera objektorienterad programmering, arv, polymorfism, filhantering, och nätverkskommunikation.
