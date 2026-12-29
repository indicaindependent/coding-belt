<p align="center"><img src="assets/banner.svg" alt="Coding Belt: 14 programming-language experts in one belt for PHD Gatlin, the offline local AI tool" width="100%"></p>

<p align="center"><a href="https://github.com/indicaindependent/coding-belt/releases/latest/download/coding-belt.zip"><b>Download coding-belt.zip</b></a> &nbsp;·&nbsp; <a href="https://github.com/indicaindependent/coding-belt/releases/latest">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/indicaindependent/phd-gatlin">Get PHD Gatlin</a> &nbsp;·&nbsp; <a href="https://github.com/indicaindependent/expert-belts">More belts</a></p>

# Coding Belt

One expert belt with a chamber for each of 14 top programming languages, for [PHD Gatlin](https://github.com/indicaindependent/phd-gatlin), the offline local AI tool for your own Windows PC. Ask a coding question and PHD Gatlin hands it to the matching language expert, on your own machine.

Part of the [expert belts](https://github.com/indicaindependent/expert-belts) family.

## Add it to PHD Gatlin

1. Install PHD Gatlin from its [releases page](https://github.com/indicaindependent/phd-gatlin/releases/latest). This belt is built for 0.4.0.
2. [Download coding-belt.zip](https://github.com/indicaindependent/coding-belt/releases/latest/download/coding-belt.zip). Don't unzip it.
3. In PHD Gatlin, click **Add belts** in the drum on the left and choose the zip.

To check the download, compare it with `SHA256SUMS` on the [release](https://github.com/indicaindependent/coding-belt/releases/latest).

## The 14 chambers

| Chamber | Language | What it covers |
|---|---|---|
| 01 | **Python** | Writes, explains and fixes Python: scripts, packages, typing, async and data work. |
| 02 | **JavaScript** | Writes and debugs JavaScript in the browser and in Node.js. |
| 03 | **TypeScript** | Adds and fixes types, configs and migrations in TypeScript. |
| 04 | **Java** | Writes and debugs Java: language, JVM, build tools and testing. |
| 05 | **C#** | Writes and debugs C# and .NET apps. |
| 06 | **C++** | Writes and fixes modern C++: memory, templates, build systems. |
| 07 | **C** | Writes and fixes C: memory, pointers, embedded and systems code. |
| 08 | **R** | Writes R for statistics, data wrangling and plots. |
| 09 | **Rust** | Writes and explains Rust: ownership, lifetimes, cargo and async. |
| 10 | **PHP** | Writes and fixes PHP, including Laravel and WordPress code. |
| 11 | **Go** | Writes and fixes Go: modules, goroutines, servers and tooling. |
| 12 | **Swift** | Writes and fixes Swift for Apple platforms. |
| 13 | **Dart and Flutter** | Writes and fixes Dart, mainly for Flutter apps. |
| 14 | **PowerShell** | Writes and fixes PowerShell scripts for Windows and cross-platform admin. |

## Why these 14

Chosen from the TIOBE index for December 2026 (Python, C, Java, C++, C#, JavaScript, R, Rust, PHP, Go, Swift and Dart rank in its top 20) and the Stack Overflow 2026 developer survey (TypeScript and PowerShell are in its top 10). SQL and Bash are left out on purpose. PowerShell is included because no published belt covers it. Languages that are niche, legacy or aimed at children (Visual Basic, Scratch, MATLAB, Perl, Fortran, Assembly, Delphi) are out.

## How each chamber is built

- Each chamber is `<cartridge_id>.pack.json`: a markdown brief, routing signals, what it covers and what it doesn't, sources, and tests (five in-scope prompts and one off-topic prompt the host must refuse).
- `code-languages/belt.json` lists the 14 chambers with the SHA-256 of each file. `SHA256SUMS` covers every file in this repo.
- Version and support facts come from official pages and go stale fast: each chamber is good for 30 days from `refreshed_at`, and `fresh_until` gives the same date.

## Limits

- No malware, exploits, credential theft or getting around security on systems you don't own.
- Secrets stay out of code.
- Code is marked untested unless you ran it. Run it yourself before you rely on it.

## Check it yourself

```
python3 tools/check_belt.py code-languages    # the same rules Add belts applies
sha256sum -c SHA256SUMS                       # every file matches
```

The `check` workflow runs both on every change, and also builds the zip and checks it the way Add belts does.

## Files

| Path | What it is |
|---|---|
| `code-languages/` | The belt: `belt.json` and 14 chamber files |
| `tools/check_belt.py` | Checks a belt folder or zip with PHD Gatlin's rules |
| `tools/make_belt.py` | Builds the zip you add in PHD Gatlin |
| `assets/banner.svg` | The banner above |
| `SHA256SUMS` | Fingerprints of every file |

Found a wrong or out-of-date answer? [Report it](../../issues/new?template=report-wrong-answer.yml). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

CC-BY-4.0. Written by The Balladeer.

Built with the Gunslinger multi-agent orchestrator.
Developer credit: [github.com/indicaindependent/ka-tet](https://github.com/indicaindependent/ka-tet)
