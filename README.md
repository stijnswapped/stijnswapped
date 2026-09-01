# Stijn van den Dool

**Security researcher and anti-cheat engineer.** Kernel-level game security, a Lua
anti-cheat running in production, MoonSec deobfuscation and web security.

[stijn.tf](https://stijn.tf) · [What I work on](https://stijn.tf/about) · [hello@stijn.tf](mailto:hello@stijn.tf)

---

Nineteen, with five of those years spent inside other people's software. The
offensive history is documented publicly because it is where the instinct came
from, not because it is the part I sell.

The work now is defensive: anti-cheat and detection engineering, kernel-level
development, machine learning applied to behavioural detection, and the front of
the stack that has to carry all of it.

## Current work

**[Shroud](https://github.com/stijnswapped/Shroud)** · Python, JavaScript, Lua
A correctness-first source-to-source obfuscator. It parses each language with a
real frontend, applies scope-aware transformations, emits native source that
still runs on the normal runtime, then runs the original and the transformed
program and compares their output. Renames only what it can prove is safe:
locals, never globals, object properties or exported names.

**[Myrqen](https://github.com/stijnswapped/Myrqen)** · TypeScript
Security testing that runs inside the coding agent you already use.
Source-available.

Earlier security tooling lives on [@zyphcore](https://github.com/zyphcore):
a web-security scanner, a website checker, a WPA deauthentication tool, and a
malware behaviour simulation built for an isolated lab.

## Writing

**[How Lua VM obfuscators work, and how MoonSec comes apart](https://stijn.tf/writing/moonsec-deobfuscation)**
Why virtualisation beats renaming, the structural reason an interpreter cannot
protect itself, and the four-stage method for recovering readable source from
MoonSec v1, v2 and v3.

## Elsewhere

- [stijn.tf](https://stijn.tf)
- [LinkedIn](https://www.linkedin.com/in/stijnvdd)
- [Instagram](https://www.instagram.com/stijncx)
- [@zyphcore](https://github.com/zyphcore)
