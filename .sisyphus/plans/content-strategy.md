# Content Strategy — ADHD m8 Blog

> **Single source of truth** for SEO and content planning. Replaces the old
> `traffic-optimization.md` and per-post plan files.
> **Last reviewed**: 2027-01-02 · **Published posts**: 116

---

## 0. How to Use This Doc

This doc holds **data and priorities only**: what to work on and which post
owns which keyword. **All rules live in `AGENTS.md`** (start at §0 Ground Rules).
If anything here seems to conflict with AGENTS.md, AGENTS.md wins; fix this doc.

- **Picking work**: lowest-numbered open task in the earliest open phase
  (AGENTS.md §9, "Work a Backlog Item"). Don't start Phase 2 while Phase 1 is
  open unless the user asks.
- **Recording work** (same commit): task status in §3, the post's row in §4, and
  the "Published posts" count and "Last reviewed" date in the header.
- **Adding work**: audits and new ideas become new rows in §3 with the next free
  ID in that phase. Never create separate plan files.

Status markers: `⬜ open` · `🔄 in progress` · `✅ done` · `⏸ blocked (reason)`

---

## 1. Current State (audit 2026-09-28)

| Finding | Detail | Fixed by |
|---|---|---|
| Orphan posts | 9 posts had zero inbound internal links (list below) | P1-03 ✅ |
| Keyword cannibalization | Two ~650-word time-blindness posts target the same query | P1-01 |
| Overlapping focus posts | 3 posts compete for "improve focus ADHD" | P1-02 |
| Overlapping resource lists | 5 list-style resource posts, 2 of them thin | P1-05 |
| Thin YMYL content | Health/clinical posts under 800 words | P1-04 |
| No hub pages | Clusters exist (quizzes, pens, focus) with no page linking them | P1-02 |
| Tag drift | `books` and `safety` used but not in approved tag list | P1-06 |
| Broken engagement prompts | 11 posts say "share in the comments", but the site has no comment system | P1-08 |
| Inconsistent callouts | 6 different pro-tip callout spellings | P1-08 |
| Old posts miss closing structure | 33 posts lack Key Takeaways, 27 lack Conclusion | Fix on next update (AGENTS.md §6) |
| Topic drift | Last 3 posts are pen content (low search volume) vs Pillar #1 priority | Phase 2 queue |
| No search data | No Search Console data — keyword priorities are informed guesses | P0-01 |
| Anonymous author on health topics | Weak E-E-A-T signals | P3-01, P3-02 |

**Orphans as of 2026-09-28, before P1-03 (0 inbound links)**: `adhd-and-minimalism-souna-decluttering-guide`,
`adhd-pen-refill-hack-zebra-f701-budget`, `adding-new-post`,
`adhd-number-1-trick-to-focus-now`, `adhd-travel-planning-guide`,
`dr-russell-barkley-adhd-quiz-baars-bdefs-explained`, `how-to-read-books-with-adhd`,
`pilot-fineliner-review-best-felt-tip-pen-for-adhd`, `inattentive-adhd-quiz-for-adults`

Re-run the orphan check from repo root:

```bash
cd src/data/blog && for f in *.md; do s=$(basename $f .md); \
  n=$(grep -l "/posts/$s" *.md | grep -v "^$f$" | wc -l); echo "$n $s"; done | sort -n | head -15
```

---

## 2. Content Hubs

Every post belongs to exactly one hub (column "Hub" in §4). Each hub gets one
**pillar post** (2000+ words) that links to every post in the hub; every post in
the hub links back to its pillar.

| Hub ID | Hub | Pillar post | Priority |
|---|---|---|---|
| `time` | Time & Executive Function | New merged time-blindness guide (P1-01) | 🔴 1 |
| `focus` | Focus & Treatment | New "ADHD focus" pillar (P1-02) | 🔴 2 |
| `diagnosis` | Diagnosis & Self-Screening | `adult-adhd-diagnosis-guide` (expand, P1-02) | 🔴 3 |
| `work` | ADHD at Work | `the-adhd-career-guide-...` (expand) | 🟡 4 |
| `health` | Health & Life | TBD — candidate: sleep guide | 🟡 5 |
| `tools` | Analog Tools & Resources | `adhd-resources-2026-comprehensive-guide` | 🟢 6 |
| `books` | Book Reviews | none needed — tag page is enough | 🟢 7 |

---

## 3. Backlog

### Phase 0 — Measure

| ID | Task | Done when | Status |
|---|---|---|---|
| P0-01 | Verify `www.adhdm8.com` in Google Search Console and submit `/sitemap-index.xml` | Property verified, sitemap accepted. **User task** — agents can't do this | ⬜ |
| P0-02 | After 4–6 weeks of data: export queries at position 8–30 and add as "quick win" rows to §5 | §5 has a GSC-sourced section | ⏸ needs P0-01 |

### Phase 1 — Fix Existing Content (do before new posts)

| ID | Task | Done when | Status |
|---|---|---|---|
| P1-00 | **Decide the redirect method** (blocks P1-01, P1-05). The site is on GitHub Pages, so `_redirects` files don't work. Option: Astro's `redirects` option in `astro.config.ts`, which generates static redirect pages. That file is locked, so the user must approve | User approves a method; this row records it | ⏸ needs user decision |
| P1-01 | Merge `the-mystery-of-time-blindness-...` and `the-science-of-time-blindness-...` into one pillar "ADHD Time Blindness" guide (2000+ words). Keep the higher-linked slug (`the-mystery-...`, 10 inbound) and redirect the other using the P1-00 method | One post, redirect live, links in the 16 posts that point at either URL updated to the kept slug | ⏸ needs P1-00 |
| P1-02 | Create/expand hub pillars for `focus` and `diagnosis`. The `focus` pillar must clearly differentiate `adhd-and-how-anyone-can-improve-their-focus`, `improve-focus-with-behavioral-tools-and-medication-for-adhd`, and `adhd-number-1-trick-to-focus-now` | Each pillar links to every post in its hub (§4), and each links back | ⬜ |
| P1-03 | Add 2+ inbound links to every orphan in §1 from topically related posts | Orphan check (§1) shows no published post with 0 inbound | ✅ 2026-09-28. All 8 content orphans have 2+ inbound links. `adding-new-post` is deliberately left for the About page (P3-01). 11 posts still have only 1 inbound link; P1-02 hub pillars will cover most of them, so re-check after P1-02 |
| P1-04 | Expand thin YMYL posts to 1200+ words with cited sources: `adhd-and-life-expectancy-...` (672w), `understanding-the-clinical-landscape-...` (693w), `fueling-the-adhd-brain-...supplements` (759w) | Each ≥1200 words, ≥3 authoritative citations, `modDatetime` updated | ⬜ |
| P1-05 | Consolidate thin resource posts: merge `useful-resources` (251w) into `adhd-resources-2026-comprehensive-guide` + redirect (P1-00 method); expand `book-review-spark` (261w) to 600+ words. Unpublishing instead needs explicit user approval | No published post under 400 words except `adding-new-post` | ⏸ needs P1-00 |
| P1-06 | Tag cleanup: `books` → `book-review`; `safety` → remove (keep `driving`) | All tags match the AGENTS.md §12 approved list | ✅ 2026-09-28 |
| P1-07 | Bring `adhd-pen-refill-hack-zebra-f701-budget` up to the closing structure: add `### Conclusion` after Key Takeaways, ending with **Next step** | Matches AGENTS.md §3 closing structure | ⬜ |
| P1-08 | Consistency sweep across all posts: replace "in the comments" wording with the Instagram engagement line (11 posts); normalize callouts to `> **Pro-tip from ADHD m8:**` | `grep -l "in the comments" src/data/blog/*.md` returns nothing; only one callout spelling remains | ⬜ |

### Phase 2 — New Content Queue (1 post/week)

Write in this order. Each fills a gap no existing post covers. Keywords are
starting points — confirm against GSC once P0-02 is done.

| ID | Primary keyword | Hub | Suggested long-tails | Status |
|---|---|---|---|---|
| P2-01 | ADHD medication for adults | focus | what to expect starting ADHD medication; stimulant vs non-stimulant ADHD; ADHD medication side effects adults | ✅ 2026-10-08 |
| P2-02 | ADHD paralysis | time | why do I freeze with ADHD; how to get unstuck ADHD paralysis; ADHD task paralysis vs procrastination | ✅ 2026-10-09 |
| P2-03 | ADHD and anxiety | diagnosis | ADHD or anxiety how to tell; ADHD anxiety depression overlap adults; treating ADHD with anxiety | ✅ 2026-10-10 |
| P2-04 | rejection sensitive dysphoria ADHD | health | RSD symptoms adults; how to cope with RSD; RSD in relationships ADHD | ✅ 2026-10-11 |
| P2-05 | ADHD time management | time | time blocking for ADHD; ADHD time management techniques adults; ADHD planner system | ✅ 2026-10-12 |
| P2-06 | ADHD burnout | work | ADHD burnout symptoms; ADHD burnout recovery; ADHD masking at work | ✅ 2026-10-13 |
| P2-07 | best ADHD apps for adults | tools | ADHD focus apps 2026; ADHD reminder apps; free ADHD apps | ✅ 2026-10-14 |
| P2-08 | ADHD emotional dysregulation | focus | ADHD anger outbursts adults; ADHD emotional regulation strategies; why ADHD emotions feel so intense | ✅ 2026-10-15 |
| P2-09 | ADHD coaching | focus | what does an ADHD coach do; ADHD coach vs therapist; is ADHD coaching worth it | ✅ 2026-10-16 |
| P2-10 | adult ADHD assessment Hong Kong | diagnosis | ADHD assessment cost Hong Kong; private vs public ADHD diagnosis HK | ✅ 2026-10-17 |
| P2-11 | ADHD medication Hong Kong | focus | ADHD medication availability HK; how to get ADHD medication Hong Kong | ✅ 2026-10-18 |
| P2-12 | ADHD hyperfocus | focus | why does ADHD cause hyperfocus; hyperfocus vs flow ADHD; how to stop ADHD hyperfocus | ✅ 2026-10-19 |
| P2-13 | ADHD impulse spending | health | ADHD money management; why do I impulse buy ADHD; ADHD budgeting tips adults | ✅ 2026-10-20 |
| P2-14 | ADHD morning routine | time | how to wake up with ADHD; ADHD morning routine checklist; why is it so hard to get out of bed ADHD | ✅ 2026-10-21 |
| P2-15 | ADHD dopamine menu | focus | how to make a dopamine menu for ADHD; ADHD low dopamine activities; ADHD motivation when everything feels boring | ✅ 2026-10-22 |
| P2-16 | ADHD cleaning tips | time | how to clean a messy house with ADHD; why is cleaning so hard with ADHD; ADHD cleaning schedule; how to start cleaning when frozen | ✅ 2026-10-23 |
| P2-17 | ADHD procrastination | time | why do I procrastinate with ADHD; ADHD procrastination vs laziness; how to stop procrastinating with ADHD; ADHD procrastination tips for adults | ✅ 2026-10-24 |
| P2-18 | ADHD working memory | focus | why does ADHD cause forgetfulness; ADHD forgetfulness adults; how to cope with ADHD forgetting things; working memory vs short-term memory ADHD | ✅ 2026-10-25 |
| P2-19 | ADHD executive dysfunction | time | signs of executive dysfunction adults; why can't I start tasks I want to do ADHD; executive dysfunction vs laziness; ADHD executive function strategies | ✅ 2026-10-26 |
| P2-20 | ADHD sensory overload | health | ADHD sensory overload signs adults; why am I so sensitive to noise ADHD; how to cope with sensory overload ADHD; ADHD or autism sensory sensitivity | ✅ 2026-10-27 |
| P2-21 | ADHD doomscrolling | health | why can't I stop doomscrolling ADHD; ADHD social media addiction adults; how to stop doomscrolling with ADHD; ADHD screen time tips | ✅ 2026-10-28 |
| P2-22 | ADHD and caffeine | health | does caffeine help ADHD; why does coffee calm me ADHD; caffeine with ADHD medication; how much caffeine is too much ADHD | ✅ 2026-10-29 |
| P2-23 | ADHD and alcohol | health | why does alcohol feel different with ADHD; ADHD and drinking risk adults; alcohol and ADHD medication; how to cut back on alcohol with ADHD | ✅ 2026-10-30 |
| P2-24 | ADHD revenge bedtime procrastination | health | why do I stay up late when tired ADHD; ADHD delayed sleep phase adults; how to stop revenge bedtime procrastination ADHD; ADHD bedtime routine tips | ✅ 2026-10-31 |
| P2-25 | ADHD masking in adults | work | signs of ADHD masking; why do adults with ADHD mask; ADHD masking women late diagnosis; how to unmask ADHD safely | ✅ 2026-11-01 |
| P2-26 | ADD vs ADHD | diagnosis | is ADD the same as ADHD; inattentive ADHD vs ADD; ADHD presentations adults; why was ADD renamed ADHD | ✅ 2026-11-02 |
| P2-27 | ADHD wall of awful | time | wall of awful ADHD meaning; why can't I start tasks ADHD shame; how to overcome wall of awful; ADHD task initiation | ✅ 2026-11-03 |
| P2-28 | ADHD brown noise | focus | does brown noise help ADHD focus; brown noise vs white noise ADHD; best background noise for ADHD | ✅ 2026-11-03 |
| P2-29 | ADHD object permanence | focus | ADHD out of sight out of mind; why do I forget friends exist ADHD; ADHD forgetting people adults; ADHD reminders visible cues | ✅ 2026-11-05 |
| P2-30 | ADHD and emotional eating | health | ADHD and binge eating; why do I crave sugar ADHD; ADHD medication appetite; boredom eating ADHD | ✅ 2026-11-06 |
| P2-31 | ADHD overthinking | health | ADHD overthinking vs anxiety; why can't I stop ruminating with ADHD; how to stop overthinking with ADHD; overthinking at night ADHD | ✅ 2026-11-07 |
| P2-32 | ADHD perfectionism | health | why does ADHD cause perfectionism; how to stop being a perfectionist with ADHD; ADHD perfectionism vs procrastination; why do I abandon projects when not perfect | ✅ 2026-11-08 |
| P2-33 | ADHD and menopause | health | does menopause make ADHD worse; ADHD or menopause brain fog; undiagnosed ADHD at midlife; perimenopause ADHD symptoms | ✅ 2026-11-09 |
| P2-34 | ADHD seasonal depression | health | ADHD and seasonal affective disorder; why does winter make ADHD worse; ADHD winter blues adults; light therapy for ADHD | ✅ 2026-11-10 |
| P2-35 | ADHD stimming | focus | ADHD stimming in adults; is stimming a sign of ADHD; ADHD vs autism stimming; ADHD fidgeting and skin picking | ✅ 2026-11-11 |
| P2-36 | AuDHD | diagnosis | AuDHD signs in adults; ADHD and autism together; AuDHD vs ADHD; how is AuDHD diagnosed | ✅ 2026-11-12 |
| P2-37 | ADHD study tips | focus | ADHD study tips for adults; how to study with ADHD; active recall ADHD; how long should I study with ADHD; ADHD exam preparation | ✅ 2026-11-13 |
| P2-38 | ADHD lateness | time | why am I always late with ADHD; how to stop being late with ADHD; ADHD time blindness lateness; ADHD running late even when leaving early | ✅ 2026-11-14 |
| P2-39 | ADHD not replying to texts | health | why do I never reply to texts ADHD; is ignoring texts a sign of ADHD; how to reply to texts on time with ADHD; ADHD leaving people on read | ✅ 2026-11-15 |
| P2-40 | ADHD interrupting | health | why do I interrupt people ADHD; how to stop interrupting with ADHD; ADHD blurting out; finishing other people's sentences ADHD | ✅ 2026-11-16 |
| P2-41 | ADHD decision fatigue | time | why do I get decision fatigue with ADHD; signs of decision fatigue adults; how to make decisions faster with ADHD; decision fatigue vs ADHD paralysis | ✅ 2026-11-17 |
| P2-42 | ADHD zoning out | focus | why do I zone out with ADHD; ADHD zoning out in conversations; zoning out vs dissociation ADHD; how to stay present with ADHD | ✅ 2026-11-18 |
| P2-43 | ADHD hygiene | health | why is showering so hard with ADHD; ADHD shower avoidance adults; ADHD hygiene tips; ADHD teeth brushing and self-care; ADHD or depression not showering | ✅ 2026-11-19 |
| P2-44 | ADHD friendships | health | why do I lose friends with ADHD; ADHD and keeping friends; how to make friends as an adult with ADHD; ADHD ghosting friends | ✅ 2026-11-20 |
| P2-45 | ADHD and menstrual cycle | health | why does ADHD get worse before my period; ADHD PMS vs PMDD; ADHD symptoms during luteal phase; cycle syncing for ADHD | ✅ 2026-11-21 |
| P2-46 | ADHD dating | health | why is dating so hard with ADHD; ADHD dating tips for adults; should I tell a date I have ADHD; ADHD ghosting dating | ✅ 2026-11-22 |
| P2-47 | ADHD holiday stress | health | why do holidays overwhelm ADHD; ADHD Christmas shopping procrastination; ADHD family gatherings overstimulation; how to survive the holidays with ADHD | ✅ 2026-11-24 |
| P2-48 | ADHD New Year's resolutions | time | why do I never keep resolutions ADHD; how to set realistic goals with ADHD; ADHD goal setting for adults; ADHD habit stacking | ✅ 2026-11-27 |
| P2-49 | ADHD resolution ideas | time | ADHD New Year's resolution ideas for adults; realistic goals ADHD; small habits ADHD; how to choose one resolution ADHD | ✅ 2026-11-28 |
| P2-50 | ADHD meal planning | health | ADHD grocery shopping; why do I forget to eat ADHD; ADHD meal prep ideas; easy dinners with ADHD | ✅ 2026-11-23 |
| P2-51 | ADHD cooking | health | why is cooking so hard with ADHD; how to start cooking dinner with ADHD; ADHD cooking tips; ADHD kitchen timers and prep | ✅ 2026-11-26 |
| P2-52 | ADHD gift ideas | tools | gifts for adults with ADHD; ADHD gifts for partner; fidget gifts for ADHD; best gadgets as ADHD gifts | ✅ 2026-11-29 |
| P2-53 | ADHD shame | health | why do I feel so much shame with ADHD; ADHD shame vs guilt; ADHD shame spiral; how to stop feeling ashamed with ADHD | ✅ 2026-11-30 |
| P2-54 | ADHD life admin | time | why is paperwork so hard with ADHD; why do I ignore mail and bills ADHD; ADHD admin system; how to tackle admin backlog ADHD | ✅ 2026-12-01 |
| P2-55 | ADHD working from home | work | why is working from home hard with ADHD; ADHD remote work tips; how to stay focused working from home ADHD; ADHD start work at home | ✅ 2026-12-02 |
| P2-56 | ADHD tax | health | what is the ADHD tax; ADHD tax examples; hidden costs of ADHD; how to reduce the ADHD tax | ✅ 2026-12-04 |
| P2-57 | ADHD job interview tips | work | how to prepare for an interview with ADHD; ADHD interview anxiety; should I tell an employer I have ADHD; why do I ramble in interviews ADHD | ✅ 2026-12-06 |
| P2-58 | ADHD and laziness | health | is ADHD just laziness; ADHD vs laziness how to tell; why do I feel lazy but guilty ADHD; why can I focus on games but not chores ADHD | ✅ 2026-12-07 |
| P2-59 | ADHD overwhelm | time | ADHD overwhelm symptoms; why do I shut down when overwhelmed ADHD; how to cope with ADHD overwhelm; ADHD overwhelm vs burnout | ✅ 2026-12-08 |
| P2-60 | ADHD Sunday scaries | time | why do I get Sunday scaries with ADHD; how to stop dreading Monday with ADHD; ADHD Sunday anxiety routine; Sunday scaries vs anxiety | ✅ 2026-12-09 |
| P2-61 | ADHD phone anxiety | health | why do I hate phone calls ADHD; ADHD phone call anxiety adults; how to make phone calls with ADHD; ADHD avoiding voicemail | ✅ 2026-12-10 |
| P2-62 | ADHD hobbies | focus | why do I start so many hobbies ADHD; ADHD hobby hopping; why do I abandon hobbies ADHD; best hobbies for ADHD adults | ✅ 2026-12-11 |
| P2-63 | ADHD boredom | focus | why do I get bored so easily ADHD; ADHD boredom vs depression; how to cope with boredom ADHD; ADHD boredom at work | ✅ 2026-12-10 |
| P2-64 | ADHD waiting mode | time | why can't I do anything before an appointment ADHD; ADHD waiting mode vs paralysis; how to get out of waiting mode; is waiting mode an ADHD symptom | ✅ 2026-12-29 |
| P2-65 | ADHD and depression | diagnosis | ADHD or depression how to tell; can ADHD medication cause depression; why do I lose interest in everything with ADHD; which to treat first ADHD or depression | ✅ 2026-12-30 |
| P2-66 | high functioning ADHD | diagnosis | high functioning ADHD signs in adults; can smart people have ADHD; is high functioning ADHD a diagnosis; how to cope with high functioning ADHD | ✅ 2026-12-31 |
| P2-67 | ADHD vs bipolar | diagnosis | ADHD vs bipolar in adults; can you have ADHD and bipolar disorder; ADHD mood swings vs bipolar; ADHD hyperfocus vs mania | ✅ 2027-01-01 |
| P2-68 | ADHD symptoms in women | diagnosis | ADHD symptoms in adult women; why are ADHD symptoms missed in women; ADHD or anxiety or depression in women; how to get assessed for ADHD as a woman | ✅ 2027-01-02 |

**Deprioritized** (don't write unless the user asks): more pen/stationery
reviews, generic productivity posts, parenting/children (off-audience for now).

### Phase 3 — Trust Signals (E-E-A-T) & Technical

| ID | Task | Done when | Status |
|---|---|---|---|
| P3-01 | About page: who writes ADHD m8, lived experience vs research, editorial standards. Link the intro post `adding-new-post` ("Why am I starting this blog") from it | `/about` states author background + sourcing policy and links `adding-new-post` | ⬜ |
| P3-02 | Add a "Sources" section to every `health`/`diagnosis`/`focus` post | All posts in those hubs have ≥2 linked sources | ⬜ |
| P3-03 | Per-post SEO overrides (carried over from old plan) — schema already has `ogImage`, `canonicalURL`; confirm layouts use them | Documented in AGENTS.md or confirmed working | ⬜ |
| P3-04 | Refresh cycle: re-review any post whose `modDatetime` is >12 months old | Recurring — check quarterly | ⬜ |

### Phase 4 — Hong Kong Niche (decision needed)

Hong Kong ADHD content has almost no competition and is a credible moat.
P2-10 and P2-11 cover it in English. **Chinese-language versions are a user
decision** (larger commitment, needs i18n routing) — don't start without approval.

---

## 4. Keyword Registry

One primary keyword per post. Keywords for older posts are inferred from titles;
correct them when GSC data (P0-02) shows what each post actually ranks for.

| Post (slug) | Primary keyword | Hub |
|---|---|---|
| `the-mystery-of-time-blindness-why-the-adhd-brain-struggles-with-the-future` | ADHD time blindness | time |
| `the-science-of-time-blindness-why-the-adhd-brain-operates-in-now-or-not-now` | ⚠️ cannibalizes above — merge (P1-01) | time |
| `time-estimation-drills-for-adhd-brain` | ADHD time estimation | time |
| `adhd-time-management-techniques-for-adults` | ADHD time management | time |
| `how-to-fix-your-entire-adhd-life-in-one-day` | ADHD life reset | time |
| `adhd-travel-planning-guide` | ADHD travel planning | time |
| `adhd-and-minimalism-souna-decluttering-guide` | ADHD decluttering | time |
| `adhd-number-1-trick-to-focus-now` | ADHD focus trick | time |
| `adhd-paralysis-how-to-get-unstuck-guide` | ADHD paralysis | time |
| `adhd-cleaning-tips-how-to-clean-your-home-guide` | ADHD cleaning tips | time |
| `adhd-procrastination-why-you-delay-and-how-to-stop-guide` | ADHD procrastination | time |
| `adhd-executive-dysfunction-signs-and-strategies-guide` | ADHD executive dysfunction | time |
| `adhd-morning-routine-for-adults-that-actually-works` | ADHD morning routine | time |
| `adhd-wall-of-awful-what-it-is-and-how-to-get-past-it` | ADHD wall of awful | time |
| `adhd-overwhelm-why-everything-feels-too-much-and-how-to-cope-guide` | ADHD overwhelm | time |
| `adhd-sunday-scaries-why-sunday-dread-hits-and-what-helps-guide` | ADHD Sunday scaries | time |
| `adhd-life-admin-why-paperwork-and-bills-pile-up-and-what-helps-guide` | ADHD life admin | time |
| `adhd-lateness-why-youre-always-late-and-what-helps-guide` | ADHD lateness | time |
| `adhd-waiting-mode-why-you-cant-start-before-appointments-guide` | ADHD waiting mode | time |
| `adhd-decision-fatigue-why-every-choice-feels-heavy-and-what-helps-guide` | ADHD decision fatigue | time |
| `adhd-new-years-resolutions-why-they-fail-and-goals-that-stick-guide` | ADHD New Year's resolutions | time |
| `adhd-resolution-ideas-small-new-year-goals-that-fit-your-brain-guide` | ADHD resolution ideas | time |
| `bridging-the-knowing-doing-gap-science-backed-tools-for-managing-adhd` | ADHD knowing-doing gap | time |
| `how-to-read-books-with-adhd` | how to read with ADHD | time |
| `improve-focus-with-behavioral-tools-and-medication-for-adhd` | ADHD medication and behavioral tools | focus |
| `adhd-and-how-anyone-can-improve-their-focus` | improve focus ADHD | focus |
| `adhd-focus-timer-smartwatch-vibration-10-3-method` | ADHD focus timer | focus |
| `body-doubling-for-adhd-best-apps-and-how-it-works` | body doubling ADHD | focus |
| `adhd-medication-for-adults-what-to-expect-guide` | ADHD medication for adults | focus |
| `adhd-emotional-dysregulation-adults-guide` | ADHD emotional dysregulation | focus |
| `adhd-coaching-what-it-is-and-is-it-worth-it` | ADHD coaching | focus |
| `adhd-hyperfocus-how-to-use-it-and-stop-it-guide` | ADHD hyperfocus | focus |
| `adhd-dopamine-menu-how-to-build-one-guide` | ADHD dopamine menu | focus |
| `adhd-boredom-why-boredom-feels-painful-and-what-helps-guide` | ADHD boredom | focus |
| `adhd-brown-noise-does-it-help-focus-guide` | ADHD brown noise | focus |
| `adhd-hobbies-why-you-start-many-and-finish-few-guide` | ADHD hobbies | focus |
| `adhd-stimming-in-adults-signs-types-and-what-helps-guide` | ADHD stimming | focus |
| `adhd-working-memory-why-you-forget-and-what-helps-guide` | ADHD working memory | focus |
| `adhd-zoning-out-why-your-mind-drifts-and-how-to-stay-present-guide` | ADHD zoning out | focus |
| `adhd-object-permanence-why-out-of-sight-means-out-of-mind-guide` | ADHD object permanence | focus |
| `adhd-study-tips-for-adults-methods-that-actually-work-guide` | ADHD study tips | focus |
| `understanding-the-clinical-landscape-of-adhd-a-comprehensive-overview` | ADHD treatment overview | focus |
| `fueling-the-adhd-brain-a-science-backed-guide-to-supplements` | ADHD supplements | focus |
| `adult-adhd-diagnosis-guide` | adult ADHD diagnosis | diagnosis |
| `adhd-and-anxiety-how-to-tell-the-difference-guide` | ADHD and anxiety | diagnosis |
| `adhd-and-depression-how-to-tell-them-apart-and-what-helps-guide` | ADHD and depression | diagnosis |
| `adhd-quiz-for-adults-self-screening-test` | ADHD quiz for adults | diagnosis |
| `add-vs-adhd-whats-the-difference-explained` | ADD vs ADHD | diagnosis |
| `audhd-adhd-and-autism-together-signs-and-what-helps-guide` | AuDHD | diagnosis |
| `adhd-test-for-women-self-screening-guide` | ADHD test for women | diagnosis |
| `adhd-symptoms-in-women-signs-that-get-missed-guide` | ADHD symptoms in women | diagnosis |
| `inattentive-adhd-quiz-for-adults` | inattentive ADHD quiz | diagnosis |
| `adhd-vs-bipolar-how-to-tell-the-difference-in-adults-guide` | ADHD vs bipolar | diagnosis |
| `high-functioning-adhd-signs-in-adults-and-hidden-costs-guide` | high functioning ADHD | diagnosis |
| `dr-russell-barkley-adhd-quiz-baars-bdefs-explained` | Barkley ADHD quiz (BAARS-IV) | diagnosis |
| `adhd-public-services-hong-kong` | ADHD support Hong Kong | diagnosis |
| `adult-adhd-assessment-hong-kong-cost-and-process` | adult ADHD assessment Hong Kong | diagnosis |
| `adhd-medication-hong-kong-availability-and-how-to-get-it` | ADHD medication Hong Kong | focus |
| `the-adhd-career-guide-finding-your-niche-and-avoiding-the-boredom-trap` | ADHD careers | work |
| `coding-with-a-bionic-brain-success-tips-for-software-engineers-with-adhd` | software engineer with ADHD | work |
| `adhd-workplace-accommodations-guide` | ADHD workplace accommodations | work |
| `adhd-and-hong-kong-work-culture` | ADHD Hong Kong work culture | work |
| `adhd-working-from-home-why-its-hard-and-what-helps-guide` | ADHD working from home | work |
| `adhd-job-interview-tips-for-adults-how-to-prepare-and-stand-out-guide` | ADHD job interview tips | work |
| `adhd-burnout-symptoms-and-recovery-guide` | ADHD burnout | work |
| `adhd-masking-in-adults-signs-costs-and-how-to-unmask-guide` | ADHD masking in adults | work |
| `adhd-and-sleep-hygiene-science-backed-guide` | ADHD sleep hygiene | health |
| `adhd-and-exercise-how-fitness-helps-the-adhd-brain` | ADHD and exercise | health |
| `adhd-revenge-bedtime-procrastination-why-you-stay-up-guide` | ADHD revenge bedtime procrastination | health |
| `adhd-and-caffeine-does-coffee-help-or-hurt-guide` | ADHD and caffeine | health |
| `adhd-and-alcohol-why-drinking-hits-different-guide` | ADHD and alcohol | health |
| `adhd-and-emotional-eating-why-it-happens-and-what-helps-guide` | ADHD and emotional eating | health |
| `adhd-overthinking-why-your-mind-wont-stop-and-what-helps-guide` | ADHD overthinking | health |
| `rejection-sensitive-dysphoria-adhd-symptoms-and-coping-guide` | rejection sensitive dysphoria ADHD | health |
| `adhd-sensory-overload-adults-signs-and-coping-guide` | ADHD sensory overload | health |
| `adhd-doomscrolling-why-you-cant-stop-and-how-to-break-the-loop` | ADHD doomscrolling | health |
| `adhd-impulse-spending-why-it-happens-and-how-to-stop-guide` | ADHD impulse spending | health |
| `adhd-not-replying-to-texts-why-it-happens-and-how-to-fix-it-guide` | ADHD not replying to texts | health |
| `adhd-phone-anxiety-why-calls-feel-so-hard-and-what-helps-guide` | ADHD phone anxiety | health |
| `adhd-interrupting-why-you-cut-people-off-and-how-to-stop-guide` | ADHD interrupting | health |
| `adhd-perfectionism-why-good-enough-feels-impossible-guide` | ADHD perfectionism | health |
| `adhd-shame-why-it-runs-so-deep-and-how-to-loosen-it-guide` | ADHD shame | health |
| `adhd-and-menopause-why-symptoms-get-worse-and-what-helps-guide` | ADHD and menopause | health |
| `adhd-seasonal-depression-winter-blues-and-what-helps-guide` | ADHD seasonal depression | health |
| `adhd-and-menstrual-cycle-why-symptoms-change-monthly-guide` | ADHD and menstrual cycle | health |
| `adhd-hygiene-why-showering-feels-hard-and-what-helps-guide` | ADHD hygiene | health |
| `adhd-friendships-why-keeping-friends-is-hard-and-what-helps-guide` | ADHD friendships | health |
| `adhd-dating-why-it-feels-hard-and-how-to-date-with-adhd-guide` | ADHD dating | health |
| `adhd-meal-planning-how-to-eat-well-without-the-overwhelm-guide` | ADHD meal planning | health |
| `adhd-cooking-why-starting-dinner-feels-hard-and-what-helps-guide` | ADHD cooking | health |
| `adhd-and-laziness-why-youre-not-lazy-and-what-is-really-going-on-guide` | ADHD and laziness | health |
| `adhd-tax-the-hidden-costs-of-adhd-and-how-to-reduce-them-guide` | ADHD tax | health |
| `adhd-holiday-stress-why-the-festive-season-overwhelms-and-what-helps-guide` | ADHD holiday stress | health |
| `adhd-and-life-expectancy-understanding-the-real-world-risks` | ADHD life expectancy | health |
| `adhd-and-relationships-why-connection-feels-hard-and-how-to-make-it-easier` | ADHD relationships | health |
| `navigating-the-road-safely-driving-with-adhd` | driving with ADHD | health |
| `embracing-the-bionic-brain-why-life-with-adult-adhd-gets-better` | adult ADHD gets better | health |
| `adhd-resources-2026-comprehensive-guide` | ADHD resources | tools |
| `adhd-gift-ideas-thoughtful-gifts-for-adults-with-adhd-guide` | ADHD gift ideas | tools |
| `best-adhd-apps-for-adults-guide` | best ADHD apps for adults | tools |
| `navigating-the-adhd-internet-top-reliable-resources-for-adults` | reliable ADHD websites | tools |
| `tuning-into-your-brain-top-science-backed-adhd-podcasts-and-digital-resources` | ADHD podcasts | tools |
| `useful-resources` | ⚠️ thin — merge into resources guide (P1-05) | tools |
| `gadgets-and-tools-to-support-the-adhd-brain` | ADHD gadgets | tools |
| `the-paper-brain-why-analog-tools-work-better-for-adhd` | analog tools ADHD | tools |
| `zebra-f701-the-perfect-pen-for-adhd-brain-dump-journaling` | Zebra F-701 ADHD | tools |
| `zebra-f701-refill-guide-upgrade-your-writing-experience` | Zebra F-701 refill | tools |
| `adhd-pen-refill-hack-zebra-f701-budget` | ADHD pen refill hack | tools |
| `adhd-task-capture-pocket-pen-system-zebra-f701` | ADHD task capture | tools |
| `anki-for-adhd-beginners-guide-spaced-repetition` | Anki for ADHD | tools |
| `adhd-mnemonics-memory-tricks-that-stick` | ADHD mnemonics | tools |
| `pilot-fineliner-review-best-felt-tip-pen-for-adhd` | best pen for ADHD | tools |
| `beyond-the-diagnosis-a-summary-of-gabor-mats-scattered` | Scattered Gabor Maté review | books |
| `embracing-the-divergent-mind-a-review-of-your-brains-not-broken` | Your Brain's Not Broken review | books |
| `book-review-ADHD-advantage` | ADHD Advantage book review | books |
| `book-review-spark` | Spark book review | books |
| `adding-new-post` | — (personal intro, not targeted) | — |

---

## 5. Quick-Win Keywords (from Search Console)

_Empty until P0-02. Format: `query | current position | impressions | target post | action`._

---

## 6. Post Brief Template

Paste into the draft's top HTML comment before writing; delete before publishing.

```
<!--
keywords: primary: X | long-tail: a, b, c
hub: <hub id from §2>   backlog: <P2-xx>
angle: one sentence on what this post says that existing posts don't
links out (2+): /posts/..., /posts/...
links in (add 2+ after publishing): pillar for hub + 1 related post
sources (1+ for general, 3+ for health/clinical): ...
-->
```

---

## 7. Completed Milestones

- ✅ `robots.txt`, `og:type`, `og:site_name`, JSON-LD `BlogPosting`, `/llms.txt`
- ✅ Old roadmap posts shipped: sleep hygiene, relationships, adult diagnosis guide,
  time estimation drills, workplace accommodations, exercise, paper brain,
  Zebra F-701 guide, driving, career guide, coding with ADHD
- ✅ 2026-09-28: consolidated `traffic-optimization.md` + `post-plan-adhd-sleep-hygiene.md` into this doc;
  moved all rules into AGENTS.md §0 (CLAUDE.md is now a pointer only)
