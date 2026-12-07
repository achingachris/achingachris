# Profile README Guide

Advice for `achingachris/achingachris`, based on the profile READMEs of
well-known developers (Dec 2026 snapshot): simonw, tiangolo, willmcgugan,
kentcdodds, antfu, karpathy, ThePrimeagen, addyosmani, DenverCoder1, jessfraz.

## 1. What the top profiles actually do

| User | Style | Takeaway |
|------|-------|----------|
| **tiangolo** (FastAPI) | ~10 lines: who, where, what I built, where to find me | Name your flagship projects in bold with links. |
| **simonw** (Datasette) | 1 line of "currently working on" + 3 auto-updated columns: releases, blog, TILs | Automation that shows *real, recent output* beats static text. |
| **willmcgugan** (Rich) | Bio + project tree with stars, rendered by his own library | Showcase your skill *in* the README itself. |
| **ThePrimeagen** | Short bio, fun facts, links to courses/content | Personality is fine; keep it brief. |
| **addyosmani** | 5 bullet lines (role, collaborate, contact) | Minimal works if the work speaks. |
| **antfu / kentcdodds** | One row of links / one banner image to their site | The README routes traffic to a portfolio site. |
| **karpathy** | "I like deep neural nets." | Only works when you are already famous. |
| **DenverCoder1 / jessfraz** | Heavy badges, typing SVGs, stats cards | Looks busy; signal-to-noise is low. Not recommended as the main content. |

**Pattern:** The most respected engineers keep it short, specific and
link-driven. Heavy widget walls are mostly seen on newer accounts.

## 2. What to include (priority order)

1. **One-line headline** – role + specialty.
   e.g. *"Python/Django software & data engineer in Mombasa, Kenya. Remote."*
2. **Currently** – 1–3 bullets on what you're building/learning now.
3. **Featured projects (3–5)** – name, one-line outcome, stack, link.
   Prefer outcomes/numbers ("serves X users", "cut job time 60%") over adjectives.
4. **Writing / talks** – auto-updated latest blog posts (Hashnode RSS).
   Proof you can communicate = strong hiring signal.
5. **Tech stack** – a plain comma list, grouped (Languages / Frameworks / Data / Cloud).
   Skip 30 logo badges; list only what you'd be happy to be interviewed on.
6. **Open to** – what work you want (remote roles, contracts, OSS collab).
7. **Contact** – website, LinkedIn, X/Bluesky, email. One line.

Optional: a single GitHub stats card *or* WakaTime block — pick one, not both.

## 3. What to avoid

- Placeholder/joke content as the whole README (current state: `m o n k e y`).
- Badge walls, visitor counters, typing animations, snake games.
- Listing every language you've touched.
- Broken automation (see §4).
- "Keep-alive" dummy commits — they add noise to your history.

## 4. Issues in this repo right now

| Issue | Fix |
|-------|-----|
| `README.md` has no real content | Replace with the template below. |
| `waka-readme.yml` runs daily but README has no `<!--START_SECTION:waka-->` / `<!--END_SECTION:waka-->` markers, so it does nothing | Add markers or delete the workflow. |
| `fetch-blog-articles.yml` is fully commented out | Re-enable it with `<!-- BLOG-POST-LIST:START -->` / `<!-- BLOG-POST-LIST:END -->` markers; bump `actions/checkout@v2` → `v4`. |
| `athul/waka-readme@master`, `gautamkrishnar/blog-post-workflow@master` pinned to a moving branch | Pin to a release tag (supply-chain safety). |
| `devcard.svg` (288 KB) + `chrisachinga.png` (294 KB) in repo, devcard not referenced in README | Use them or remove; daily.dev devcard is low value for hiring. |

## 5. Template (fill in the `<...>` parts)

```markdown
### Hi, I'm Chris Achinga 👋

Python/Django software & data engineer based in Mombasa, Kenya — working remotely.
I build <backend APIs / data pipelines / ...> and write about what I learn.

**Currently**
- Building <project> — <one line>
- Learning <topic>

**Featured projects**
- **[<name>](<link>)** — <what it does + outcome>. *<Django, PostgreSQL, ...>*
- **[<name>](<link>)** — <...>
- **[<name>](<link>)** — <...>

**Latest writing**
<!-- BLOG-POST-LIST:START -->
<!-- BLOG-POST-LIST:END -->

**Stack:** Python, Django, DRF, FastAPI · PostgreSQL, <...> · Docker, <cloud> · <data tools>

**Open to:** remote backend / data engineering roles and contracts.

[Website](<url>) · [Blog](https://chrisdevcode.hashnode.dev) · [LinkedIn](<url>) · [X](<url>)
```

## 6. Also update outside the README

- Pin your 6 best repos; each needs a description, topics, and its own README with a screenshot/demo link.
- Fill in profile fields: name, bio, location, website, hireable.
- Archive or make private stale tutorial/fork repos that dilute the signal.
