# Diacritics

Version / verze 0.6.0

A Total Commander content plugin (WDX) that removes diacritics from file and
folder names, for Latin letters of all languages. It is used in the
Multi-Rename Tool (Ctrl+M), with a preview before renaming and Undo
afterwards.

- `Žlutý kůň.jpg` becomes `Zluty kun.jpg`
- `Łódź, Straße, Đoković.txt` becomes `Lodz, Strasse, Dokovic.txt`

A second option fixes diacritics broken by a wrong encoding:
`Kaffeebeh├ñlter.3mf` becomes `Kaffeebehälter.3mf`
(mask `[=diacritics.Name with fixed diacritics]`).

Install: download `wdx_diacritics.zip` from
[Releases](https://github.com/sourekv/DiacriticRemover/releases), press Enter
on it in Total Commander and confirm. Then use the mask
`[=diacritics.Name without diacritics]` in Ctrl+M.

Full guide in English: [README.en.md](README.en.md)

License: [GNU GPL v3 or later](LICENSE).

---

Obsahový plugin (WDX) pro Total Commander, který odstraní diakritiku z názvů
souborů a složek, z latinkových písmen všech jazyků. Používá se
v Hromadném přejmenování (Ctrl+M), s náhledem před přejmenováním
a možností vrátit změnu tlačítkem Undo.

- `Žlutý kůň.jpg` se změní na `Zluty kun.jpg`
- `Łódź, Straße, Đoković.txt` se změní na `Lodz, Strasse, Dokovic.txt`

Druhá varianta opraví diakritiku poškozenou špatným kódováním:
`pĹ™Ă­loha.doc` se změní na `příloha.doc`
(maska `[=diacritics.Name with fixed diacritics]`).

Instalace: stáhněte `wdx_diacritics.zip` z
[Releases](https://github.com/sourekv/DiacriticRemover/releases),
v Total Commanderu na něm stiskněte Enter a potvrďte. Pak v Ctrl+M použijte
masku `[=diacritics.Name without diacritics]`.

Podrobný návod česky: [README.cs.md](README.cs.md)

Licence: [GNU GPL v3 nebo novější](LICENSE).

## AI Disclosure

This project was developed with the assistance of AI tools (Anthropic's Claude), including help with code, documentation, and commit messages. All AI-generated output was reviewed and tested by the author, who remains responsible for the final result.

The software is provided "as is", without warranty of any kind. Because parts of it were AI-assisted, it may contain errors or unexpected behavior. Test it carefully before relying on it.
