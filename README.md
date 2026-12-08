# creslib.regex

[Deutsch](README.de.md)

Regular expressions for [Cres](https://github.com/thecodemonkey86/cres_lang) in time linear in the length of the text: the pattern is compiled into a program, and a Pike VM runs all alternatives side by side instead of backtracking (an RE2 subset: no backreferences, no lookaround). Written entirely in Cres, nothing native. It is not part of the standard library: until 8.12.2026 it was the package `cres.regex` (Standard Library, Section 21, rules R-13.53 to R-13.57).

## Use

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

`tests/conformance/regex/{accepted,rejected,runtime}` are projects with the headers of the Cres conformance suite (`# Regel:`, `# Erwartet:`).

## Rules

The rules RE-1 to RE-5 were R-13.53 to R-13.57 of the standard library. References to other rules (R-x.y) and decisions (V-13.x) point to the Cres specification.

**RE-1 (Interface).** `creslib.regex` contains:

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

`compile` throws a `RegexException` whose `position` is the index in the pattern where the error was found. `escape(text)` returns a pattern that matches exactly `text`. A `Regex` does not change after `compile` and is transferable (R-16.7).

**RE-2 (Syntax).** A pattern consists of:

| Form | Meaning |
|---|---|
| a character | itself; the metacharacters `\ . + * ? ( ) [ ] { } | ^ $` must be escaped with `\` |
| `.` | any scalar value except LF |
| `[abc]`, `[a-z]`, `[^…]` | a class: listed characters and ranges, `^` at the start negates; inside, `\` escapes and `\d`, `\w`, `\s`, `\D`, `\W`, `\S` are allowed; a `]` right after `[` or `[^` and a `-` at the start or end are literal |
| `\d`, `\w`, `\s`, `\D`, `\W`, `\S` | digit, word character, white space and their complements (V-13.49) |
| `\t`, `\n`, `\r`, `\f`, `\v`, `\xhh`, `\x{h…}` | tab, LF, CR, form feed, vertical tab, a scalar value in hex (at most `10FFFF`, no surrogate) |
| `^`, `$` | start and end of the text |
| `\b`, `\B` | word boundary and its complement (ASCII) |
| `x*`, `x+`, `x?` | zero or more, one or more, zero or one |
| `x{n}`, `x{n,}`, `x{n,m}` | exactly `n`, at least `n`, `n` to `m` repetitions (`n ≤ m ≤ 1000`, V-13.50) |
| a quantifier followed by `?` | the lazy form of it |
| `xy`, `x|y` | sequence, alternative (lowest precedence) |
| `(x)` | numbered group, counted by its opening parenthesis from 1 |
| `(?<name>x)`, `(?P<name>x)` | named group; it is numbered as well; names follow the rules for identifiers, at most once per pattern |
| `(?:x)` | group without number |

Every other use of `\` before a letter or digit, an unclosed parenthesis or class, a quantifier without operand, a reversed range or a repeated group name is an error of the pattern.

**RE-3 (Matching).** `matches(text)` is `true` if the whole text matches. `find(text, from)` returns the first match that starts at index `from` or later, chosen by V-13.47, or `null`; `from` outside `0` to `text.length` is an `IndexError`. `findAll(text)` returns the matches from left to right that do not overlap: the next search begins at the end of the previous match, and after an empty match one character later; an empty match directly at the end of the previous match is skipped. In a `Match`, group 0 is the whole match; a group that took no part is `null`; a group inside a repetition holds its last iteration. `group`, `groupStart` and `groupEnd` with an index outside `0` to `groupCount()` are an `IndexError`, `named` with an unknown name is a program error (`fail`).

**RE-4 (Replacing and splitting).** `replace` replaces every match of `findAll`, `replaceFirst` only the first. In `replacement`, `$n` (one or more digits) and `${n}` insert group `n`, `${name}` the named group, `$$` a `$`; a group that took no part inserts nothing. A `$` in any other form or a group that does not exist is an `ArgumentException`. `split(text)` returns the pieces before, between and after the matches of `findAll`; an empty match at the start or the end of the text adds no empty piece. The empty text gives `[""]`.

**RE-5 (Running time).** `matches`, `find` and every step of `findAll`, `replace` and `split` take time proportional to the length of the program times the length of the examined text, never more. `compile` takes time proportional to the length of the pattern times the repetition counts in it (bounded by V-13.50).
