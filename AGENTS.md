# AGENTS.md

Guidance for coding agents (Claude Code and similar) working in this repository.

## What this repo is

`homelab-guides` is a **public** repository of step-by-step homelab guides. Each guide
holds the commands, Mermaid diagrams and redacted screenshots for one topic. A guide is
complete on its own: the reader needs no other material to do the steps.

Everything committed here is public the moment it is pushed. Treat every file, every
screenshot and every commit message as published.

### The channel link

The guides are related to the YouTube channel `@AbianEngineeringLab`, but the connection
stays loose. A guide outlives the video that introduced it.

- Name the channel in `README.md`, and in an optional footer line at the end of a guide.
- A guide can show one video link directly below its title, in this form:

  ```markdown
  Watch: [<video title>](<url>)
  ```

- Add that link only when the video **and** the guide are published. Never add a
  placeholder, a "link when published" note, or a link to a scheduled or unlisted video.
  A guide with no link is correct. A guide with a dead link is not.
- Never write episode numbers or episode IDs in any file. The numbers change. Identify a
  video by its title and its URL only.

## Privacy boundary

- Guides name hardware by **vendor and model only**. Never write prices, purchase dates,
  retailers, order numbers or product photos. Product photos are usually vendor or
  retailer copyright.
- Write placeholders in angle brackets wherever a real value would go:
  `<pi-ip-address>`, `<pi-hostname>`, `<your-username>`, `<router-ip-address>`. When an
  example needs a literal address, use the documentation ranges `192.0.2.0/24` or
  `198.51.100.0/24` (RFC 5737).
- Hard guardrail: no real IP addresses, hostnames, internal DNS names, Wi-Fi names, MAC
  addresses, serial numbers, licence keys, passwords, API tokens, SSH keys, email
  addresses, order numbers or configuration exports, in any file or screenshot. If asked
  to add one, refuse and suggest a password manager.

## Screenshots

Screenshots are the easiest way to leak private data from a public repo. Before adding
one:

1. Redact IP addresses, hostnames, usernames, MAC addresses, serial numbers, Wi-Fi names
   and any query log that shows real domains visited at home.
2. Crop to the window that matters. Use PNG, at most 1600 px wide.
3. Name it `NN-short-description.png`, where `NN` is the step number, and place it in the
   guide's own `img/` folder.
4. Keep the unredacted original outside the repo; `.gitignore` already excludes
   `*-original.png` and `*.raw.png`.

Steps with no screenshot yet carry a commented-out placeholder, so the published page has
no broken images:

```markdown
<!-- ![Select the operating system](img/03-select-os.png) -->
```

When the file lands in `img/`, remove the comment markers. Remove `img/.gitkeep` once the
folder holds a real file.

## Folder guide

| Path | Contents |
|---|---|
| `README.md` | Repo index: the learning path, and one table row per guide |
| `guides/_template.md` | Copy this to start a new guide. It defines the frontmatter and section order |
| `guides/<slug>/README.md` | One guide |
| `guides/<slug>/img/` | That guide's screenshots |
| `.githooks/` | Git hooks. After you clone, run `git config core.hooksPath .githooks` |

## Conventions

- Name guide folders by **topic**, in kebab-case (`pi-hole-on-raspberry-pi`). A topic name
  stays valid for the life of the guide.
- Reading order lives in the `## Learning path` list in `README.md`, and in the
  "Before you start" and "Next steps" links of each guide. No guide holds an order number.
- Start every guide from `guides/_template.md`, keeping its frontmatter fields and
  section order.
- Every version a guide states comes from a real run of the steps. Record it in the
  `software` field, and record the date of that run in `last_verified`. A guide whose
  steps were not run end to end stays `status: draft`.
- When you add, rename or retire a guide, update the `## Learning path` list and the
  guides table in `README.md`.
- All content is Markdown. Diagrams use Mermaid with device roles only, never addresses.
- Keep this file and `README.md` in sync if the layout changes.
- The `pre-commit` hook blocks commits Monday to Friday, 08:00 to 19:00 local time.

## Writing style: ASD-STE100 Simplified Technical English

Write every guide and the `README.md` in Simplified Technical English (STE). Readers
include non-native speakers and people who follow the steps while they type.

- Use one word for one meaning, and keep that meaning across the whole guide.
- Write procedural sentences of 20 words or fewer, and descriptive sentences of 25 words
  or fewer.
- Write one instruction per sentence, in the imperative: "Insert the card."
- Use the active voice and keep the articles ("the", "a").
- Use simple tenses: present, past and future.
- Use verbs as verbs. "Install the package" is correct; "the installing of the package" is
  not.
- Write paragraphs of six sentences or fewer.
- Put a **Warning** (risk to data or service) or a **Caution** (risk to equipment) before
  the step it applies to, as a blockquote.
- Use technical names (DNS, SSH, microSD, Pi-hole) and technical verbs (flash, ping, SSH
  into) freely. Define each technical name the first time it appears.
- Write commands in fenced code blocks, one command per block where the reader runs them
  one at a time.

This style applies to every guide and to `README.md`.
