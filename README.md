# Invariant

![Invariant (Dafny Ligature) Font preview](Image/invarianceIntro.png)

**Invariant** is a monospaced typeface designed to embody the solid, unyielding nature of *invariance* in formal program verification. Built upon the clean neo-grotesque structure of [Pretendard](https://github.com/orioncactus/pretendard) and [IBM Plex Mono](https://github.com/IBM/plex), it also features a specialized **Dafny Ligature** variant tailored for high-readability pseudocode and presentation slides.

---

## Font Variants

* **Invariant**: A clean, sturdy monospaced font designed for general code and technical writing.
* **Invariant (Dafny Ligature)**: An enhanced version featuring OpenType standard ligatures (`liga`) that automatically transform Dafny keywords and operators into bold, italic, and mathematical symbols out of the box.

> [!NOTE]
> **Invariant (Dafny Ligature)** is intended for improving readability when writing pseudocode using Dafny-like grammar; it is not intended for use in code editors or terminals.

---

## Dafny Ligature (`liga`) Overview

With standard ligatures (`liga`) enabled by default in most applications, **Invariant (Dafny Ligature)** establishes a clear visual hierarchy between program implementation, proof specifications, and logical operators without altering the underlying ASCII source code.

![Invariant (Dafny Ligature) Font ligature list](Image/overview.png)

### 1. Program Keywords (Bold)
Core structural and control-flow keywords are rendered in **bold** to anchor the program's execution flow:
`var`, `const`, `function`, `method`, `predicate`, `lemma`, `returns`, `if`, `then`, `else`, `match`, `case`, `while`, `for`, `break`, `continue`, `return`, `yield`, `opaque`, `reveal`, `ghost`

### 2. Proof & Specification Clauses (Italic)
Verification contracts and proof annotations are rendered in *italic* to visually separate specifications from executable logic:
`requires`, `ensures`, `invariant`, `decreases`, `reads`, `modifies`, `assert`, `assume`, `expect`

### 3. Operators & Quantifiers (Mathematical Symbols)
Dafny operators and quantifiers are substituted with mathematical symbols (with word-boundary context rules so identifiers like `print` or `invariant` remain intact):

| Input | Output | Description |
| :--- | :---: | :--- |
| `<=` / `>=` | `≤` / `≥` | Less/Greater than or equal to |
| `==` / `!=` | `⩵` / `≠` | Equality / Inequality |
| `==>` / `<==` / `<==>` | `⇒` / `⇐` / `⇔` | Implication / Reverse implication / Equivalence |
| `->` / `-->` / `=>` | `→` / `⟶` / `↦` | Function types / Lambda & case mapping |
| `::` / `:=` / `:\|` / `:-` | `∷` / `≔` / `:∣` / `:-` | Quantifier separator / Assignment / Such-that / Elephant operator |
| `&&` / `\|\|` | `∧` / `∨` | Logical AND / OR / NOT (context-aware) |
| `<<` / `>>` | `≪` / `≫` | Bitwise shift operators |
| `!!` / `..` | `!!` / `‥` | Set disjointness / Sequence slicing range |
| `forall` / `exists` | `∀` / `∃` | Universal / Existential quantifiers |
| `in` / `!in` | `∈` / `∉` | Element / Key membership |

---

## Usage in Presentation Slides

Because the substitutions are implemented using standard ligatures (`liga`), simply selecting **Invariant (Dafny Ligature)** as your font will automatically activate all transformations in Keynote, PowerPoint, Google Slides, and modern web browsers:

```css
code {
  font-family: "Invariant (Dafny Ligature)", monospace;
  font-variant-ligatures: common-ligatures; /* Enabled by default in most browsers */
}
```

---

## Building from Source

The font binaries (`.otf`) can be compiled from `.ufo` sources using [`fontmake`](https://github.com/googlefonts/fontmake):

```bash
pip install fontmake
fontmake -u Source/Invariant.ufo -o otf --keep-overlaps --output-path build/Invariant.otf
```

---

## License

This Font Software is licensed under the **SIL Open Font License, Version 1.1**. See [`OFL.txt`](OFL.txt) for full terms and conditions.

* **IBM Plex Mono**: Copyright 2017 IBM Corp. All rights reserved. (Reserved Font Names: `"IBM"`, `"Plex"`)
* **Pretendard**: Copyright (c) 2021-2024, Kil Hyung-jin. (Reserved Font Name: `"Pretendard"`)
* **Invariant**: Copyright (c) 2026, Woohyun Kang.