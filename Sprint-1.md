## Sprint Planning – 20-10-2026

- 🎯 **Product Owner:** Hvad er værdien i dette sprint?
- 👨‍💻 **Developer:** Et fundament med lag og DI, så alle stories kan bygges ovenpå uden at blande SQL ind i UI'et.
- 🧭 **Scrum Master:** Er sprintet realistisk? Er tasks små nok?
- 👨‍💻 **Developer:** Ja, 6 tasks på 15–60 minutter hver.

**Sprint goal:** Projektet har en lagdelt struktur, og bøger kan hentes fra databasen gennem et repository.

**Sprint backlog:** TS1 (#1) → 0.1.1–0.1.6 (#12–#17)

**Branch:** `feature/TS1-architecture`

<details>
<summary>📷 Vis board ved sprint start</summary>
<img width="100%" alt="Sprint 1 – board ved sprint start" src="https://github.com/user-attachments/assets/51dc43e9-1bda-4de7-b356-fa6d7dd2ffb2" />
</details>

---

## Daily Scrum

### 20-10-2026
- **I går:** Kravspec og sprintplan
- **I dag:** Board, workflows, branch og wiki sat op. 0.1.1–0.1.6 implementeret
- **Forhindringer:**
  - Auto-close workflow lukkede TS1 ved fejl, fordi den gamle Done-kolonne var omdøbt til Sprint Backlog → rettet til Status: Done
  - `library.db` blev ikke ignoreret af Git → `*.db` tilføjet i `.gitignore`

---

## Sprint Review – 20-10-2026

- 🎯 **Product Owner:** Er sprint goal nået?
- 👨‍💻 **Developer:** Ja. Siden `/books` viser bøger, der hentes fra SQLite gennem `IBookRepository` → `BookRepository`. Komponenten kender ikke til SQL.

**Færdige tasks:** 6/6
- 0.1.1 Blazor-projekt + mappestruktur (#12)
- 0.1.2 Models: Book, Loan, User (#13)
- 0.1.3 Connection string + SQLite-pakke (#14)
- 0.1.4 DbInitializer: tabeller + seed af testbøger (#15)
- 0.1.5 IBookRepository + BookRepository.GetAllBooks() (#16)
- 0.1.6 DI-registrering + testside /books (#17)

**Ikke nået:** –

**Leveret via:** PR #18 → merget til `main`, tag `v0.1.0`

<details>
<summary>📷 Vis board ved sprint slut</summary>
(indsæt screenshot her)
<img width="2559" height="1384" alt="Skærmbillede 2026-10-20 144142" src="https://github.com/user-attachments/assets/304a9a48-e136-487a-b527-b5f051dbdf49" />

</details>

<details>
<summary>📷 Vis /books-siden</summary>
(indsæt screenshot her)

<img width="2204" height="524" alt="Skærmbillede 2026-10-20 143338" src="https://github.com/user-attachments/assets/3c0b9514-7ee7-4250-b9b1-b8ae5a749da0" />
</details>

<details>
<summary>📷 Vis Insights</summary>
(indsæt screenshot her)
<img width="1264" height="956" alt="Skærmbillede 2026-10-20 145011" src="https://github.com/user-attachments/assets/62fa3ebb-19d8-4f25-869c-a746c8f310a5" />

</details>

---

## Sprint Retrospective – 20-10-2026

- 🧭 **Scrum Master:** Hvad gik godt?
- 👨‍💻 **Developer:** Lagdelingen er tydelig, og hver task fik sit eget commit med issue-nummer, så man kan følge hele vejen fra story til kode. WIP-limit på 1 holdt fokus på én ting ad gangen.
- 🧭 **Scrum Master:** Hvad var svært?
- 👨‍💻 **Developer:** Opsætningen af board, workflows og wiki tog lang tid. I koden drillede citationstegn i verbatim strings, felter vs. properties, og filer der ikke var gemt før test.
- 🧭 **Scrum Master:** Hvad ændrer vi i næste sprint?
- 👨‍💻 **Developer:** Gem alt (Ctrl+Shift+S) før test. Tjek Error List for 0 errors og 0 warnings før commit. Feature branch oprettes ved sprint start.