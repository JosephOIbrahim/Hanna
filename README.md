<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.png">
    <img src="assets/readme/wordmark-light.png" alt="HANNA" width="340">
  </picture>
</p>

# An AI producer for your creative projects.

Hanna tells you what's moving, what's stuck and what's next. **You make the decisions.**

<br>

<a href="#01-try-it"><img src="assets/readme/get-a-brief.svg" alt="Get a brief" height="64"></a>

<sub>v0.1.0, early build · Needs Python 3.12 or newer.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Try it](#01-try-it)** | Run your first brief |
| **[02 How it works](#02-how-it-works)** | See how a day works |
| **[03 Status](#03-status)** | Know what's built so far |
| **[04 Reference](#04-reference)** | Read the rules and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 4" width="100%" height="80">

## 01 Try it

**1. Get the code**

```bash
git clone https://github.com/JosephOIbrahim/Hanna.git
cd Hanna
```

There is nothing to install on Mac or Linux. On Windows, run `pip install tzdata`.

<br>

**2. Ask for a brief**

```bash
python3 -m scripts.first_hanna_brief
```

On Windows, use `python` in place of `python3`.

Hanna prints a short brief and saves it in `data/hanna.sqlite`.

<br>

**Weekday hours only.** Outside 9 to 5 New York time, Monday to Friday, there is no brief. That's family time.

**It works without [Harlo](https://github.com/JosephOIbrahim/Harlo).** The brief will say it can't see how you're doing. On Windows, connecting to Harlo doesn't work yet.

<br>

**3. Add your own projects**

Each project is one small file in `data/products/`. Copy one and change it, then remove the four that came with Hanna.

<img src="assets/readme/section-2.svg" alt="Section 2 of 4" width="100%" height="80">

## 02 How it works

```mermaid
flowchart TD
    accTitle: How Hanna makes a brief
    accDescr: You write project files. Hanna checks the time, reads your state from Harlo, ranks the projects and writes a brief. You decide what to do.
    A["You keep<br/>project files"] --> B["Time of day<br/>checked"]
    B --> C["Your state read<br/>from Harlo"]
    C --> D["Projects ranked,<br/>brief written"]
    D --> E["You decide"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Hanna. Gray is you.</sub>

<br>

| When | What you get |
|:---|:---|
| **Morning, midday, evening** | A brief, a check and a wrap-up |
| **Monday and Friday** | A weekly review and a harvest |
| **The 1st, if it is a weekday** | The wide view |
| **Evenings and weekends** | Nothing, on purpose |

<br>

Hanna reads from Harlo and never edits your memories. Harlo does log that Hanna asked.

<img src="assets/readme/section-3.svg" alt="Section 3 of 4" width="100%" height="80">

## 03 Status

| Part | State |
|:---|:---|
| **Daily and weekly rhythm** | Works |
| **Project files and ranked briefs** | Works |
| **Reading your state from Harlo** | Works |
| **Briefs on your calendar** | Next |
| **Tools for Claude** | Planned |
| **Handing work to [Octavius](https://github.com/JosephOIbrahim/Octavius)** | Planned |

<br>

You run Hanna by hand for now. The page in `web/templates/` is a design mockup, not live data.

**[See the roadmap](docs/ROADMAP.md)** · **[Report a problem](https://github.com/JosephOIbrahim/Hanna/issues)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 4" width="100%" height="80">

## 04 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every diagram, build step and folder |
| **[Rules](RULES.md)** | What Hanna may never do |
| **[Blueprint](HANNA_BLUEPRINT.md)** | The full design |
| **[Decisions](docs/DECISIONS.md)** | Why it works this way |

<br>

### License

[Apache 2.0](LICENSE). Hanna is built on [Harlo](https://github.com/JosephOIbrahim/Harlo). See the [notice](NOTICE) for credit.
