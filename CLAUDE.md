# creslib.regex – Arbeitsstand

Bibliothek für reguläre Ausdrücke in Cres (nicht Teil der Standardbibliothek). Bis 8.12.2026 war
sie das Paket `cres.regex` der Standardbibliothek (Abschnitt 21, R-13.53 bis R-13.57,
Meilenstein M13). Sprache und Compiler: `C:\Users\Bernhard\claude\r++` (Spezifikation dort; die
Entscheidungen V-13.47 bis V-13.50 in `Cres Design Decisions.md` gelten weiter).

## Aufbau
- `cres.yaml`: Library `creslib.regex`, reiner Cres-Quelltext, nichts Natives.
- `src/creslib/regex/Regex.cres`: `Regex`, `Match`, `RegexException`; intern `Node`, `Program`
  (Übersetzung in höchstens 100.000 Anweisungen, Pike-VM in `Program.run`), `Parser`.
- Regeln RE-1 bis RE-5 in README.md / README.de.md (früher R-13.53 bis R-13.57).
- Tests: `tests/conformance/regex/{accepted,rejected,runtime}/` (Projekte mit `# Regel:`- und
  `# Erwartet:`-Kopf, früher `a14`, `n16`, `l57` bis `l63` in
  `r++/conformance/ch13_standard_library`), ausführen mit `crescc test tests` im
  Repo-Wurzelverzeichnis. Der Compiler benutzt das Paket nicht; anders als bei `creslib.http`
  gibt es keine Kopie in r++.

## Stand (08.12.2026)
- Version 0.1.0: aus der Standardbibliothek herausgelöst, Verhalten unverändert.
