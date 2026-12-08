# creslib.regex

[English](README.md)

Reguläre Ausdrücke für [Cres](https://github.com/thecodemonkey86/cres_lang) in linearer Zeit zur Länge des Textes: Das Muster wird in ein Programm übersetzt, und eine Pike-VM führt alle Alternativen nebeneinander aus, statt zurückzusetzen (eine Teilmenge von RE2: keine Rückverweise, kein Lookaround). Ganz in Cres geschrieben, nichts Natives. Die Bibliothek gehört nicht zur Standardbibliothek: Bis zum 8.12.2026 war sie das Paket `cres.regex` (Standardbibliothek, Abschnitt 21, Regeln R-13.53 bis R-13.57).

## Verwendung

```yaml
dependencies:
  - name: creslib.regex
    path: ../cres_regex
```

```cres
using creslib.regex.Regex;
using creslib.regex.Match;

i32 main(string[] args) {
    Regex r = Regex::compile("(?<year>\\d{4})-(?<month>\\d{2})");
    Match? m = r.find("released 2026-12", 0);
    if (m != null) {
        print((m.named("year") ?? "") + " " + (m.named("month") ?? ""));
    }
    print(r.replace("2026-12 and 2027-01", "${month}/${year}"));
    return 0;
}
```

## Tests

```
crescc test tests
crescc test --interp tests
cresc test tests
```

`tests/conformance/regex/{accepted,rejected,runtime}` sind Projekte mit den Kopfzeilen der Konformitätstestsuite von Cres (`# Regel:`, `# Erwartet:`).

## Regeln

Die Regeln RE-1 bis RE-5 waren R-13.53 bis R-13.57 der Standardbibliothek. Verweise auf andere Regeln (R-x.y) und Entscheidungen (V-13.x) meinen die Spezifikation von Cres.

**RE-1 (Schnittstelle).** `creslib.regex` enthält:

```
export class RegexException : FormatException {
public:
    i64 position;
    constructor(string message, i64 position);
}

export class Regex {
public:
    static own Regex compile(string pattern);
    static string escape(string text);
    nodiscard string pattern();
    nodiscard i64 groupCount();
    nodiscard bool matches(string text);
    nodiscard own Match? find(string text, i64 from);
    nodiscard own Match[] findAll(string text);
    nodiscard string replace(string text, string replacement);
    nodiscard string replaceFirst(string text, string replacement);
    nodiscard string[] split(string text);
}

export class Match {
public:
    nodiscard i64 start();
    nodiscard i64 end();
    nodiscard string text();
    nodiscard i64 groupCount();
    nodiscard string? group(i64 index);
    nodiscard i64? groupStart(i64 index);
    nodiscard i64? groupEnd(i64 index);
    nodiscard string? named(string name);
}
```

`compile` wirft eine `RegexException`, deren `position` der Index im Muster ist, an dem der Fehler gefunden wurde. `escape(text)` liefert ein Muster, das genau `text` trifft. Ein `Regex` ändert sich nach `compile` nicht und ist übertragbar (R-16.7).

**RE-2 (Syntax).** Ein Muster besteht aus:

| Form | Bedeutung |
|---|---|
| ein Zeichen | sich selbst; die Metazeichen `\ . + * ? ( ) [ ] { } | ^ $` müssen mit `\` maskiert werden |
| `.` | jeder Skalarwert außer LF |
| `[abc]`, `[a-z]`, `[^…]` | eine Klasse: aufgezählte Zeichen und Bereiche, `^` am Anfang verneint; innen maskiert `\`, und `\d`, `\w`, `\s`, `\D`, `\W`, `\S` sind erlaubt; ein `]` direkt nach `[` oder `[^` und ein `-` am Anfang oder Ende stehen für sich selbst |
| `\d`, `\w`, `\s`, `\D`, `\W`, `\S` | Ziffer, Wortzeichen, Leerraum und ihre Ergänzungen (V-13.49) |
| `\t`, `\n`, `\r`, `\f`, `\v`, `\xhh`, `\x{h…}` | Tabulator, LF, CR, Seitenvorschub, vertikaler Tabulator, ein Skalarwert in Hex (höchstens `10FFFF`, kein Surrogat) |
| `^`, `$` | Anfang und Ende des Textes |
| `\b`, `\B` | Wortgrenze und ihre Ergänzung (ASCII) |
| `x*`, `x+`, `x?` | null oder mehr, eins oder mehr, null oder eins |
| `x{n}`, `x{n,}`, `x{n,m}` | genau `n`, mindestens `n`, `n` bis `m` Wiederholungen (`n ≤ m ≤ 1000`, V-13.50) |
| ein Quantor, gefolgt von `?` | seine genügsame Form |
| `xy`, `x|y` | Folge, Alternative (niedrigster Vorrang) |
| `(x)` | nummerierte Gruppe, gezählt nach ihrer öffnenden Klammer ab 1 |
| `(?<name>x)`, `(?P<name>x)` | benannte Gruppe; sie wird auch nummeriert; Namen folgen den Regeln für Bezeichner, höchstens einmal je Muster |
| `(?:x)` | Gruppe ohne Nummer |

Jede andere Verwendung von `\` vor einem Buchstaben oder einer Ziffer, eine nicht geschlossene Klammer oder Klasse, ein Quantor ohne Operand, ein umgekehrter Bereich und ein wiederholter Gruppenname sind Fehler des Musters.

**RE-3 (Suchen).** `matches(text)` ist `true`, wenn der ganze Text passt. `find(text, from)` liefert den ersten Treffer, der bei Index `from` oder später beginnt, gewählt nach V-13.47, oder `null`; `from` außerhalb von `0` bis `text.length` ist ein `IndexError`. `findAll(text)` liefert die Treffer von links nach rechts, ohne Überlappung: Die nächste Suche beginnt am Ende des vorigen Treffers, nach einem leeren Treffer ein Zeichen später; ein leerer Treffer direkt am Ende des vorigen Treffers entfällt. In einem `Match` ist Gruppe 0 der ganze Treffer; eine Gruppe, die nicht beteiligt war, ist `null`; eine Gruppe in einer Wiederholung hält ihren letzten Durchlauf. `group`, `groupStart` und `groupEnd` mit einem Index außerhalb von `0` bis `groupCount()` sind ein `IndexError`, `named` mit einem unbekannten Namen ist ein Programmfehler (`fail`).

**RE-4 (Ersetzen und Teilen).** `replace` ersetzt jeden Treffer von `findAll`, `replaceFirst` nur den ersten. In `replacement` setzen `$n` (eine oder mehr Ziffern) und `${n}` Gruppe `n` ein, `${name}` die benannte Gruppe, `$$` ein `$`; eine nicht beteiligte Gruppe setzt nichts ein. Ein `$` in anderer Form oder eine Gruppe, die es nicht gibt, ist eine `ArgumentException`. `split(text)` liefert die Stücke vor, zwischen und nach den Treffern von `findAll`; ein leerer Treffer am Anfang oder Ende des Textes ergibt kein leeres Stück. Der leere Text ergibt `[""]`.

**RE-5 (Laufzeit).** `matches`, `find` und jeder Schritt von `findAll`, `replace` und `split` brauchen höchstens Zeit proportional zur Länge des Programms mal der Länge des untersuchten Textes. `compile` braucht Zeit proportional zur Länge des Musters mal den Wiederholungszahlen darin (begrenzt durch V-13.50).
