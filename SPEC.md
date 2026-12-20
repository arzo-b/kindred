# Kindred — Version 1 Specification

Status: draft for review · Last updated: 2026-12-20

Kindred turns what you remember about your family's health into a simple family tree and a one-page summary to bring to your doctor. It runs as a Cloudflare Worker with a D1 database. Version 1 is a demo: it only ever holds made-up families.

Throughout this document, **"Decision"** marks something the brief did not specify. Every one of them is also listed in [Section 10](#10-decisions-not-in-the-brief), so they can be reviewed in one place.

---

## 1. Problem and goal

Doctors ask "any family history?" at almost every visit, and most people answer from memory on the spot. They forget who had what, and especially **at what age**, which is the detail that can move screening earlier (for example, a parent with colorectal cancer before 60). Tools such as My Family Health Portrait and MeTree work, but their long clinical forms mean most people never finish them.

**Goal for v1:** a person can type what they know in plain words and, in about ten minutes on a phone, leave with a one-page summary showing who had what, at what age, and what is worth asking the doctor about.

### 1.1 Primary user

A 28-year-old booking their first physical in years. They know "grandpa had a heart attack when he was 52" and "an aunt had diabetes", but not the details. They're on their phone, texting their mom to fill in gaps.

### 1.2 Success measures (demo)

- A first-time user can go from empty tree to printed summary without help.
- Every flag on the tree and summary can be traced to one row of the rules table and its published source.
- No screen, flag or question uses alarming language (see 7.3).

---

## 2. Scope

### 2.1 In scope for v1

- Building a family tree of up to 20 relatives around "You". *(Decision: 20-relative cap.)*
- Recording **three conditions** for any relative, each with age at onset and how sure the user is:
  1. **Heart disease** — heart attack, coronary artery disease, or a stent or bypass for it.
  2. **Type 2 diabetes.**
  3. **Colorectal cancer** (bowel or colon cancer).

  *(Decision: which three conditions. See 10.2.)*
- Plain-language entry parsed by AI into a confirm card; nothing is saved until the user confirms.
- Deterministic rules, written from published guidelines, that produce "Worth asking your doctor about" flags.
- A printable one-page doctor summary.
- Sample made-up families to explore the app. *(Decision.)*

### 2.2 Out of scope for v1 (from the brief)

- Login, accounts and saving real people's data.
- Diagnosis, risk scores or reading genetic test results.
- Relatives adding to the tree through a shared link.
- Full clinical pedigree symbols, FHIR export, and more than three conditions.

### 2.3 Conflict in the brief: "Join My Tree" links

The brief describes personalised "Join My Tree" links (core task and screen 3) **and** lists "relatives adding to the tree through a shared link" as out of scope for v1.

**Decision:** the explicit out-of-scope list wins. v1 does **not** ship Join My Tree links, and no button for them appears in the UI (no "coming soon" placeholders). The feature is drafted in [Appendix A](#appendix-a-join-my-tree-links-drafted-for-v11-not-in-v1) so it is ready for v1.1, including the consent flow the brief asks for. **This needs your confirmation** — if you want the links in v1, Appendix A becomes screen 3b and the scope list changes.

---

## 3. How the demo handles data

The brief says the demo uses made-up families only, there is no login, and no real personal or health information goes in the app.

- **Demo sessions.** *(Decision.)* Each visitor gets an anonymous demo session: a random, unguessable ID stored in a first-party, HttpOnly cookie. All people and conditions belong to that session. There are no accounts.
- **Automatic deletion.** *(Decision.)* A demo session and everything in it is deleted 7 days after its last use, by a scheduled Worker job. The user can also tap **Start over** to delete it at once.
- **Made-up data notice.** *(Decision.)* A short, persistent line in the header on every screen: "Demo — please use made-up names and details." The first screen repeats it in the body. The Add a relative form uses placeholder names such as "Aunt Rosa", never real-looking full names.
- **What the AI sees.** *(Decision.)* Only the one sentence the user typed, plus the list of relative labels already in their tree (for example "Dad", "Grandpa (dad's side)"). Never the whole tree, never the session ID.
- **What is stored.** *(Decision.)* Only the confirmed, structured fields (who, condition, age, sureness). The raw text the user typed is **not** stored in D1 and **not** written to logs.
- **AI key.** The model API key is a Worker secret. It never appears in client code, responses, the repository or logs.
- **Repository.** Contains only made-up sample families and synthetic test sentences.

---

## 4. Screens

Mobile-first: designed at 375 px wide, works up to desktop. *(Decision.)*
Every screen has the header (wordmark "Kindred" in text, demo notice, and a **Start over** link inside a menu).

Navigation map:

```
My family (empty) ──Add a relative──▶ Add a relative ──Save──▶ Tell us what you know
      │                                                              │
      └──Try a sample family──▶ Family tree ◀──Confirm──────────────┘
                                   │   ▲
                       tap a card  │   │ back
                                   ▼   │
                             Relative details ──Add what you know──▶ Tell us what you know
                                   │
             Family tree ──Make my doctor summary──▶ Doctor summary ──Print──▶ (browser print)
```

### Screen 1 — My family (empty state)

Screens 1 and 4 are the same route; screen 1 is what the tree looks like before any relatives exist. *(Decision.)*

**Content**
- Heading: "Your family" *(Decision: copy. No "Welcome to Kindred".)*
- One line: "Add the relatives you know about. A rough idea is fine — you can fill in gaps later."
- An empty tree: a single "You" card in the centre, with faint, empty slots above it for parents and grandparents.
- Primary button: **Add a relative**.
- Secondary link: **Try a sample family** (loads one of the made-up families). *(Decision.)*
- The demo notice.

**User stories**
- As a first-time user, I want to see straight away that I start from me and add relatives, so I know what to do without reading instructions.
- As someone just exploring, I want to load a sample family, so I can see what the finished summary looks like before typing anything.

**Acceptance criteria**
- AC1.1 With no relatives, the screen shows exactly one person card, labelled "You", horizontally centred.
- AC1.2 **Add a relative** is visible without scrolling on a 375 × 667 viewport.
- AC1.3 Tapping an empty slot (for example the "Mom" slot) opens Add a relative with that relationship pre-selected.
- AC1.4 **Try a sample family** replaces the empty tree with a sample family in under 1 second and shows a dismissible note: "This is a made-up family. Start over to build your own."
- AC1.5 The page contains no "Welcome" headline, no gradient, no emoji, and no chart or dashboard widgets.

### Screen 2 — Add a relative

**Content**
- Field **Name or nickname** (optional; placeholder "e.g. Aunt Rosa"). If left empty, the relationship label is used ("Dad's brother"). *(Decision: name is optional.)*
- Field **Relationship**, chosen in two plain steps *(Decision: picker design)*:
  1. **Whose side?** Mine / Mom's side / Dad's side. ("Mine" covers my parents and siblings.)
  2. **Who?** A short list for that side, written as people say it:
     - Mine: Mom, Dad, Brother, Sister.
     - Mom's side: Grandma, Grandpa, Mom's sister, Mom's brother.
     - Dad's side: Grandma, Grandpa, Dad's sister, Dad's brother.
- Primary button: **Save and add what I know** (goes to screen 3 for this relative).
- Secondary button: **Save** (back to the tree).

**Relationships supported in v1** *(Decision)*: parents, full siblings, the four grandparents, and aunts and uncles on both sides (biological). Not in v1: children, half-siblings, cousins, great-grandparents, step and adoptive relatives. A one-line hint under the picker says: "Family history is about blood relatives. If you're adopted or don't know a side of your family, that's fine — add who you can." *(Decision.)*

Each relationship implies the relative's sex (for example "Mom's brother" is male), which the heart disease rule needs. *(Decision: infer sex from gendered relationship words rather than asking.)*

**User stories**
- As a user, I want to pick "Dad's brother" in words I'd actually say, so I don't have to think in clinical terms like "paternal uncle".
- As a user who only knows "an aunt", I want to add her without a name, so missing details don't stop me.

**Acceptance criteria**
- AC2.1 A relative can be saved with only a relationship chosen.
- AC2.2 Only one Mom, one Dad and one of each grandparent can be added; their options are disabled with the hint "Already added" once used.
- AC2.3 Aunts, uncles and siblings can be added more than once; duplicates without names are labelled "Dad's brother (2)".
- AC2.4 Names are limited to 40 characters and are stored as plain text (no HTML).
- AC2.5 After saving, the new card appears in the correct generation row and side of the tree (see screen 4 layout).
- AC2.6 Adding a 21st relative is blocked with: "The demo holds up to 20 relatives."

### Screen 3 — Tell us what you know

Opened either for one relative (from screen 2 or from their card) or from the tree with no relative chosen. *(Decision: both entry points.)*

**Content**
- Heading: "What do you know about {Name}?" or, with no relative chosen, "What do you know about your family's health?"
- A large text box. Placeholder: "e.g. my grandpa had a heart attack at 60".
- Hint: "Rough ages are fine — 'in his 50s' works. You can text family and come back."
- Button: **Check what I wrote**.
- Below, after the AI responds: one **confirm card** per fact it found. *(Decision: one sentence can yield several cards, up to 3.)*

**Confirm card** (modelled on a bank app's "Is this right?" transaction card)
- Title line: "Here's what we understood"
- Three rows, large text:
  - **Who:** Grandpa (dad's side)
  - **Condition:** Heart disease — heart attack
  - **Age when it started:** about 60
- A sureness choice, preset from the wording *(Decision: three levels)*: **I'm sure** / **I think so** / **Not sure**. Words such as "I think" or "maybe" preset "I think so".
- Buttons: **Confirm** (primary, one tap) and **Edit**.
- **Edit** turns the card into a small form: Who (dropdown of relatives, plus "Add someone new"), Condition (dropdown of the three conditions), Age (number 1–110, plus "about" toggle and "I don't know the age" checkbox), Sureness.

**How the AI is used here**
- The AI only turns the sentence into structured fields: who, condition, age, whether the age is approximate, sureness hints. It does not decide flags or give advice.
- If the person mentioned is not in the tree yet (for example "my mom's sister" when no such aunt exists), the card shows **Who:** "Mom's sister (new)" and confirming adds her. *(Decision.)*
- If "who" is ambiguous ("grandpa" when both grandfathers exist, or no side given), the Who row shows a choice instead of a guess: "Which grandpa? Dad's side / Mom's side". Confirm stays disabled until one is picked. *(Decision.)*
- Approximate ages are stored as a number plus an "about" marker: "in his 50s" → about 55; "late 40s" → about 47; "young" or no age → age unknown. *(Decision: decade-to-number mapping.)*
- If the condition is one of the three, it is mapped to it. "Diabetes" with no type is treated as type 2, and the card says "Type 2 diabetes (the most common kind — tap Edit if it was type 1)". *(Decision.)*
- If the condition is **not** one of the three (for example asthma, breast cancer), no card is offered. Instead: "Kindred's first version only covers heart disease, type 2 diabetes and colorectal cancer. It's still worth mentioning {condition} to your doctor yourself." *(Decision: other conditions are not stored.)*
- If nothing health-related is found: "We couldn't find a health detail in that. Try something like 'Dad had type 2 diabetes in his 40s'."
- If the AI is slow (over 8 seconds) or fails, the user sees "That didn't work this time" and an empty Edit form so they can enter it by hand. *(Decision: manual fallback.)*

**User stories**
- As a user, I want to type "grandpa had a heart attack at 60" and have it filled in for me, so I don't fill in a form.
- As a user, I want to see what the app understood and confirm it with one tap, so nothing wrong gets saved.
- As a user who isn't sure of an age, I want to say "about" or "don't know", so I can still record what I know.
- As a user texting my mom, I want to come back later and add the age when she replies, so gaps can be filled over time.

**Acceptance criteria**
- AC3.1 Nothing is written to D1 until the user taps **Confirm** on a card.
- AC3.2 For each sentence in the parsing test set (Section 8.2), the card's who, condition and age match the expected values in at least 90% of cases, and never invent an age that was not in the text.
- AC3.3 When "who" is ambiguous, Confirm is disabled until the user resolves it.
- AC3.4 An unsupported condition never produces a card and always shows the "first version only covers…" message naming the condition the user typed.
- AC3.5 If the AI call errors or takes over 8 s, the manual form appears; the user can still save.
- AC3.6 The request to the AI contains only the typed sentence and relative labels — verified by a test that inspects the outgoing payload.
- AC3.7 Typed text longer than 500 characters is rejected with "Please keep it to a sentence or two." *(Decision: 500-char limit.)*
- AC3.8 Each demo session can make at most 30 AI requests per hour; over that, the manual form is shown with "Let's enter this one by hand." *(Decision: rate limit.)*
- AC3.9 The same relative can't have the same condition twice; confirming a duplicate updates the existing entry and says "Updated."
- AC3.10 After Confirm, the user can type another fact or tap **Done** to return to the tree.

### Screen 4 — Family tree

**Layout** (works like Ancestry's tree: a card per person, tap to expand — same layout idea, none of its name, logo or colours)
- Three generation rows *(Decision)*: grandparents on top, then parents with aunts and uncles, then You with siblings.
- Dad's side on the left, Mom's side on the right, with small text labels "Dad's side" and "Mom's side". *(Decision.)*
- Thin lines connect parents to children.
- On a phone, the tree scrolls sideways and opens centred on You. *(Decision.)*

**Person card (collapsed)**
- Name or relationship in large text (e.g. "Grandpa Joe", with "Dad's dad" underneath).
- Up to three condition chips, e.g. "Heart disease · 52". "Not sure" entries show the chip with a dotted outline. *(Decision.)*
- A small coral marker if this person contributes to a flag.

**Person card (expanded, on tap)**
- Each condition with age, "about" marker and sureness, each with an **Edit** and **Remove** link.
- **Add what you know** (opens screen 3 for this person).
- **Edit name or relationship**, **Remove this person** (asks to confirm).

**Flags panel** (below the tree)
- Heading: "Worth asking your doctor about"
- One item per flag, e.g.:
  > **Early heart disease on your dad's side.**
  > Your dad had heart disease at 50. When a father has it before 55, guidelines say it's worth mentioning when your doctor checks your heart health.
  > Source: 2018 AHA/ACC Guideline on the Management of Blood Cholesterol.
- If no flags: "Nothing here stands out under the guidelines Kindred checks. It's still good to share this with your doctor." *(Decision: copy.)*
- **Details worth finding out** (gap prompts, see 6.3), e.g. "Find out how old your mom was when she was diagnosed with colorectal cancer — the age changes what doctors suggest." *(Decision: gap prompts.)*
- Primary button: **Make my doctor summary**.

**User stories**
- As a user, I want to see my whole family at a glance with conditions marked, so I can spot gaps.
- As a user, I want to tap a relative to see and fix details, so the tree stays tidy.
- As a user, I want flags in calm, plain words with a reason and a source, so I understand why it matters without being scared.
- As a user, I want to know which missing details matter, so I know what to text my mom.

**Acceptance criteria**
- AC4.1 Every relative appears in the row and side matching their relationship.
- AC4.2 Tapping a card expands it in place; tapping again or tapping another card collapses it. Only one card is expanded at a time.
- AC4.3 Every flag shows a title, a one- or two-sentence reason naming the relative(s) and age(s), and a source name, all coming from the rules table.
- AC4.4 Flags update immediately after a condition is confirmed, edited or removed.
- AC4.5 No text anywhere in the app contains "high risk", "risk score", "danger", "warning", "alarming" or "diagnosis" (enforced by a test over UI strings and rule texts).
- AC4.6 Coral is used for flag markers and flag-panel borders only, never as body-text colour (see 7.2).
- AC4.7 Removing a person removes their conditions and any flags that depended only on them.
- AC4.8 Tap targets are at least 44 × 44 px.

### Screen 5 — Doctor summary

Reads like Apple Health's shareable summary: short sections, plain labels, nothing to scroll past.

**Content, in order**
1. Title: "Family health history" and the date. No patient name field. *(Decision: no name, to avoid real data.)*
2. **Worth asking about** — the flags, each with one-line reason and source.
3. **Questions to ask** — 3 to 5 numbered questions (see 6.4).
4. **Family tree** — a compact version of the tree: every relative with conditions and ages; relatives with nothing recorded shown as "nothing known".
5. **Good to know** — gap prompts (if any) and "Entries marked 'not sure' are the person's best recollection."
6. Footer: "Made with Kindred from what the patient remembers. This is not a diagnosis. Guidelines checked: {list of sources}." *(Decision: footer copy.)*

**Buttons (screen only, hidden in print):** **Print or save as PDF** (opens the browser print dialog) and **Back to tree**. *(Decision: no server-side PDF; the browser's "Save as PDF" covers it.)*

**User stories**
- As a patient, I want one page I can hand over or show on my phone, so the doctor gets the facts in seconds.
- As a doctor reading it, I want who, condition, age and source on one page, so I can act on it quickly.
- As a patient, I want a few ready questions, so I don't freeze when asked "any questions?"

**Acceptance criteria**
- AC5.1 With up to 20 relatives and the maximum number of flags, the printed page fits on one US Letter **and** one A4 page in Chrome and Safari print preview.
- AC5.2 The summary always has between 3 and 5 questions.
- AC5.3 Every flag on the summary matches a flag on the tree, word for word.
- AC5.4 Print output is black-and-white readable: flags are distinguishable without colour (they carry a text label and a border).
- AC5.5 On screen at 375 px, the summary needs no horizontal scrolling.
- AC5.6 The page contains no interactive controls when printed.

---

## 5. Data model (Cloudflare D1)

Table and column names are indicative; the build plan may refine them.

**demo_sessions** *(Decision: session table, not in the brief)*
| column | type | notes |
|---|---|---|
| id | text PK | random 128-bit ID |
| created_at | integer | unix seconds |
| last_used_at | integer | used for 7-day cleanup |
| is_sample | integer | 1 if loaded from a sample family |

**people**
| column | type | notes |
|---|---|---|
| id | text PK | |
| session_id | text FK | |
| display_name | text | optional, ≤40 chars |
| is_self | integer | 1 for "You" |
| created_at | integer | |

**relationships** — one row per relative, describing how they relate to "You". *(Decision: relationship-to-You codes rather than a general parent/child graph.)*
| column | type | notes |
|---|---|---|
| person_id | text FK | |
| relationship_code | text | e.g. `father`, `mother`, `brother`, `sister`, `paternal_grandfather`, `maternal_aunt`, `paternal_uncle` |
| side | text | `self`, `paternal`, `maternal` (derived) |
| degree | integer | 1 = first-degree (parents, siblings), 2 = second-degree (grandparents, aunts, uncles) (derived) |
| sex | text | `male` / `female`, derived from the relationship word |

**conditions**
| column | type | notes |
|---|---|---|
| id | text PK | |
| person_id | text FK | |
| condition_code | text | `heart_disease`, `type2_diabetes`, `colorectal_cancer` |
| age_at_onset | integer null | null = unknown |
| age_is_approximate | integer | 1 for "about" |
| certainty | text | `sure`, `think_so`, `not_sure` |
| entered_via | text | `ai_confirmed`, `manual` |
| updated_at | integer | |

**rules** (see Section 6)
| column | type | notes |
|---|---|---|
| id | text PK | e.g. `crc_fdr_under_60` |
| condition_code | text | |
| relative_degree | integer | max degree that counts |
| relative_sex | text | `any`, `male`, `female` |
| age_cutoff | integer null | onset must be **below** this; null = any age |
| min_relatives | integer | e.g. 2 for "two or more" |
| flag_title | text | plain-language title template |
| reason_text | text | template with `{relative}`, `{age}` |
| question_text | text | question for the summary |
| source_name | text | |
| source_url | text | |
| source_year | integer | |
| reviewed_on | text | date someone checked it against the source |

---

## 6. Rules and how flags are produced

### 6.1 Principle (from the brief)

Ordinary code applies the rules table to the confirmed data. The AI never decides whether a flag appears. *(Decision: the AI also does not write the flag reasons or the questions — see 10.3.)*

### 6.2 Seed rules

**Every row must be checked against the cited publication before launch and its `reviewed_on` filled in.** The ones below are my reading of the guidelines; they are not yet verified. *(Decision: these specific rules and sources.)*

| id | condition | who counts | age cutoff | count | source |
|---|---|---|---|---|---|
| `crc_fdr_under_60` | Colorectal cancer | First-degree relative | before 60 | 1 | US Multi-Society Task Force on Colorectal Cancer, *Colorectal Cancer Screening: Recommendations for Physicians and Patients*, 2017 |
| `crc_two_fdr_any_age` | Colorectal cancer | First-degree relatives | any age | 2 | Same as above |
| `heart_fdr_male_under_55` | Heart disease | Male first-degree relative | before 55 | 1 | 2018 AHA/ACC Guideline on the Management of Blood Cholesterol (family history of premature ASCVD as a risk-enhancing factor) |
| `heart_fdr_female_under_65` | Heart disease | Female first-degree relative | before 65 | 1 | Same as above |
| `t2d_fdr_any_age` | Type 2 diabetes | First-degree relative | any age | 1 | American Diabetes Association, *Standards of Care in Diabetes*, Section 2 (current edition) |

Example flag text for `crc_fdr_under_60`:
- Title: "Colorectal cancer in a close relative before 60"
- Reason: "Your {relative} had colorectal cancer at {age}. When a parent, brother or sister has it before 60, guidelines suggest screening may start earlier than usual."
- Question: "My {relative} had colorectal cancer at {age}. When should I start colorectal screening?"

**Second-degree relatives** (grandparents, aunts, uncles) do not trigger any seed rule, because none of these guidelines count them. They still appear on the tree and the summary. *(Decision. Note: this means the brief's example — grandpa's heart attack at 52 — appears on the summary but does **not** raise a flag on its own. Flagging it would need a guideline that supports it.)*

### 6.3 How the engine treats uncertain data *(Decisions)*

- **Approximate ages** ("about 55") are compared as written. If an "about" age is within 5 years of a cutoff and on the wrong side of it, the engine adds a gap prompt: "Worth checking the exact age — it's close to the age guidelines use."
- **Unknown ages:** if a rule has an age cutoff and the relative's age is unknown, no flag is raised; a gap prompt asks the user to find out the age.
- **"Not sure" entries** still count toward flags; the flag and summary mark them "(not sure)".
- **Flag grouping:** when several rules fire for the same condition on the same side, they are shown as one flag listing all relatives. Flag titles mention the side when all contributing relatives are on one side ("on your dad's side"); siblings are "in your immediate family".

### 6.4 Doctor questions *(Decisions)*

- One question per flag, from the rule's `question_text`, filled in with the relative and age.
- If there are fewer than 3, fill from a fixed list in this order:
  1. "Based on my family history, is there any screening I should start earlier?"
  2. "Is there anything in my family history you'd like me to find out more about?"
  3. "Should I let you know if I learn more about my relatives' health?"
- If more than 5, keep the 5 from the highest-priority flags (priority order: colorectal, heart, diabetes; then lowest onset age).

---

## 7. Look, tone and accessibility

### 7.1 From the brief

- Colours (placeholder until Figma): deep green `#2F5D50`, warm off-white `#FAF7F2`, soft coral `#E07A5F` for flags.
- Font: Inter, with large text for names and conditions.
- Tone: warm and calm, like a nurse explaining something.
- Avoid: gradient backgrounds, emoji as icons, a "Welcome to Kindred" headline, dashboards.

### 7.2 Additions *(Decisions)*

- **Contrast:** coral `#E07A5F` on off-white is about 2.9:1, below the 4.5:1 WCAG AA minimum for text. Coral is used only for flag markers, borders and tinted backgrounds; flag text is deep green or near-black (`#1F2A26`). Deep green on off-white passes AA.
- **Type scale:** names and conditions 20 px / semibold; body 17 px; nothing below 14 px. Text resizes to 200% without loss of content.
- **Font loading:** Inter is served from the Worker's own static assets, not a third-party font CDN, so no visitor data goes to a font host.
- **Icons:** simple line icons (SVG) only where they aid meaning (expand chevron, edit pencil). No emoji anywhere.
- **Accessibility target:** WCAG 2.2 AA. The tree is also exposed to screen readers as a list grouped by side and generation; cards are buttons with `aria-expanded`.
- **Motion:** card expand animates under 200 ms and is disabled when the user prefers reduced motion.

### 7.3 Words to use and avoid *(Decisions)*

| Use | Avoid |
|---|---|
| Worth asking your doctor about | High risk, at risk, risk score |
| Guidelines suggest… | You should / you must / you need |
| Had heart disease at 52 | Suffered from, victim of |
| Not sure | Unverified, invalid |
| Find out | Missing data, incomplete |

---

## 8. AI component

### 8.1 Behaviour *(Decisions)*

- Model: a current Claude model called from the Worker using structured (tool) output, so the response is validated JSON, never free text shown directly to the user.
- Output per fact: `relative_ref` (existing person ID, or a new relationship code, or `ambiguous` with options), `condition_code` (one of three, or `unsupported` with the user's word for it), `age_at_onset` (number or null), `age_is_approximate`, `certainty_hint`.
- Any field that fails validation is shown blank on the card for the user to fill in, never guessed.
- The Worker strips nothing from the user's sentence and adds nothing about the user beyond relative labels.

### 8.2 Parsing test set *(Decision)*

A file of at least 40 made-up sentences with expected outputs, covering: exact ages, decades ("in her 40s"), no age, ambiguous grandparents, new relatives, unsupported conditions, two facts in one sentence, hedged wording ("I think"), and non-health sentences. AC3.2 is measured against it.

---

## 9. Non-functional requirements

- **Platform:** one Cloudflare Worker serving static assets and a JSON API; Cloudflare D1 for storage; a Cron Trigger for 7-day cleanup.
- **Secrets:** the AI API key is a Worker secret; a test asserts it is absent from all built client assets.
- **Performance:** screens other than AI parsing respond in under 500 ms at the 95th percentile; AI parsing shows a "Reading…" state immediately and times out at 8 s.
- **Browsers:** current Safari on iOS, Chrome on Android, and current desktop Chrome, Safari, Firefox and Edge.
- **Logging:** request logs contain no typed text, names or conditions.
- **Security:** all D1 queries are parameterised; every API call checks the person or condition belongs to the caller's session; output is escaped.

---

## 10. Decisions not in the brief

Every choice below was made by me to fill a gap in the brief. Please confirm or change.

### 10.1 Scope and conflicts
1. **Join My Tree links are not in v1**, because the brief lists them as out of scope while also describing them. Drafted in Appendix A for v1.1. *(Needs your call.)*
2. **Demo sessions:** anonymous, cookie-based, no accounts.
3. **Data deleted 7 days** after last use, plus a **Start over** button.
4. **Persistent "please use made-up names" notice** on every screen.
5. **Sample made-up families** available from the empty state.
6. **Maximum 20 relatives** per session.

### 10.2 Conditions and relatives
7. **The three conditions are heart disease, type 2 diabetes and colorectal cancer**, chosen because they match the brief's examples and have clear family-history guidelines. Notably excluded: breast and ovarian cancer, stroke, high cholesterol.
8. **"Heart disease" means** heart attack, coronary artery disease, or a stent or bypass. Stroke is not included.
9. **"Diabetes" with no type is treated as type 2**, shown on the card so the user can change it; type 1 is not tracked.
10. **Unsupported conditions are not stored**; the user is told to mention them to their doctor.
11. **Relationships in v1:** parents, full siblings, grandparents, aunts and uncles (biological). Not: children, half-siblings, cousins, great-grandparents, step or adoptive relatives.
12. **Sex is inferred** from the relationship word (e.g. "Mom's brother"), not asked.
13. **Relationship stored as a code relative to You**, not a general family graph.
14. **Name is optional**; relationship label is used instead.
15. **One entry per condition per relative**; re-entering updates it.
16. **Age at death and living/deceased status are not tracked.**

### 10.3 AI and rules
17. **The AI only parses text.** Flag titles, reasons and doctor questions come from fixed, reviewed templates in the rules table. The brief says the AI "explains the result"; I narrowed this so no generated medical wording reaches the user. If you want AI-written explanations, they could be added on top of the templates.
18. **Seed rules and sources** as listed in 6.2, to be verified against the publications before launch.
19. **Second-degree relatives raise no flags** (so the grandpa-at-52 example does not flag on its own).
20. **Unknown ages raise "find out" prompts** instead of flags.
21. **"About" ages within 5 years of a cutoff** produce a "check the exact age" prompt.
22. **"Not sure" entries still count** and are labelled.
23. **Flags are grouped** by condition and side.
24. **Question fill-in list and priority order** for reaching 3–5 questions.
25. **Decade mapping** ("in his 50s" → about 55, "late 40s" → about 47).
26. **One sentence can produce up to 3 confirm cards.**
27. **Ambiguous relatives** require a choice before Confirm.
28. **Unknown relatives can be added from the confirm card.**
29. **Raw typed text is not stored or logged**; only confirmed fields are saved.
30. **The AI sees only the sentence and relative labels.**
31. **500-character input limit, 30 AI requests per hour, 8-second timeout with manual fallback.**
32. **Model choice:** a current Claude model with structured output.
33. **A 40-sentence parsing test set** with a 90% accuracy bar.

### 10.4 Screens and design
34. **Screens 1 and 4 are one route** with an empty state.
35. **Screen 3 has two entry points** (from a relative, or from the tree).
36. **Three sureness levels:** I'm sure / I think so / Not sure.
37. **Relationship picker** as "whose side?" then "who?".
38. **Tree layout:** three generation rows, Dad's side left, Mom's side right, horizontal scroll on phones centred on You.
39. **Only one card expanded at a time.**
40. **"Not sure" chips** have a dotted outline.
41. **Mobile-first at 375 px.**
42. **Summary has no patient name**, prints on one Letter or A4 page, and uses the browser's print / Save as PDF rather than a server-generated PDF.
43. **Summary section order and footer disclaimer** as in screen 5.
44. **Coral is never used for text** because it fails contrast; flag text is green or near-black.
45. **Type sizes, WCAG 2.2 AA target, reduced-motion support.**
46. **Inter self-hosted** from the Worker.
47. **Line SVG icons** where needed.
48. **Words-to-avoid list** enforced by an automated test.
49. **All UI copy** in this spec (headings, hints, empty states, error messages) is mine and is a first draft.

### 10.5 Technical
50. **Cron-based cleanup** of old demo sessions.
51. **Performance targets** and **supported browsers** as in Section 9.
52. **Logs exclude** typed text, names and conditions.
53. **The front-end framework** is left to the build plan (not decided here).

---

## Appendix A — Join My Tree links (drafted for v1.1, not in v1)

Kept here so the design is ready if you move it into scope.

**Flow**
1. On a relative's card, the user taps **Ask {Name} to add their own details**. Kindred creates a personal link for that one relative (random token, expires in 14 days, single relative).
2. The user shares it with their phone's share sheet (text message, etc.). Kindred never sends messages itself.
3. The relative opens the link and first sees a **consent screen**: who asked ("{User's label for themselves} asked you to add your health details to their family tree"), exactly what will be shared (the three conditions and ages, nothing else), that they can skip any question, and two buttons: **I agree to share** / **No thanks**.
4. Only after agreeing, they see a version of screen 3 limited to themselves. Each confirmed entry is marked "Added by {Name}".
5. The relative can withdraw: the link page shows **Remove what I shared**, which deletes their entries.

**Data additions:** `invite_links` (token, person_id, expires_at, used_at), `consents` (person_id, agreed_at, withdrawn_at, text_version). `conditions.entered_via` gains `relative_self`.

**Acceptance criteria (draft)**
- A link opens only the consent screen until consent is given; declining saves nothing.
- A link can only add or change entries for its own relative, never view the rest of the tree.
- Withdrawing consent removes that relative's self-entered data and any flags that depended only on it.
- Expired or used-up links show a calm message and no data.
