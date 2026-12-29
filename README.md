# Ultimate Coding Belt

One expert belt with a chamber for each of 14 top programming languages, for local AI assistants that load the pin0-pack/2 format. Part of the expert belts family (see the expert-belts repo).

## Download

**[Download coding-belt.zip](https://github.com/indicaindependent/coding-belt/releases/latest/download/coding-belt.zip)** from the [latest release](https://github.com/indicaindependent/coding-belt/releases/latest). Check it against that release's `SHA256SUMS`.

In PHD Gatlin, click **Add belts** in the drum on the left and choose the zip. Don't unzip it first.

## Why these 14

Chosen from the TIOBE index for December 2026 (Python, C, Java, C++, C#, JavaScript, R, Rust, PHP, Go, Swift, Dart rank in its top 20) and the Stack Overflow 2026 developer survey (TypeScript and PowerShell are in its top 10). SQL and Bash are left out on purpose. PowerShell is included because no published belt covers it. Languages that are niche, legacy or aimed at children (Visual Basic, Scratch, MATLAB, Perl, Fortran, Assembly, Delphi) are out.

| Slot | Chamber |
|---|---|
| 01 | Python |
| 02 | JavaScript |
| 03 | TypeScript |
| 04 | Java |
| 05 | C# |
| 06 | C++ |
| 07 | C |
| 08 | R |
| 09 | Rust |
| 10 | PHP |
| 11 | Go |
| 12 | Swift |
| 13 | Dart and Flutter |
| 14 | PowerShell |

## Format

- Each chamber is `<cartridge_id>.pack.json` with a markdown brief, routing signals, scope lines, sources, and tests: five in-scope prompts and one off-topic prompt the host must refuse.
- `code-languages/belt.json` lists the 14 chambers with the sha256 of each file. `SHA256SUMS` covers every file.
- Version and support facts come from official pages and go stale fast: `ttl_days` is 30 from `refreshed_at`, and `fresh_until` gives the same date.

## Limits

No malware, exploits, credential theft or bypassing security on systems you don't own. Secrets stay out of code. Code is marked untested unless the user ran it.

## License

CC-BY-4.0. Written by The Balladeer.

Built with the Gunslinger multi-agent orchestrator.
Developer credit: [github.com/indicaindependent/ka-tet](https://github.com/indicaindependent/ka-tet)
