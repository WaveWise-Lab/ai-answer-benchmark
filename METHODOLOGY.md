# Methodology

## Questions

- Question set `geo12-us-en-purchase-v1.0`: 40 questions per industry, written as a US buyer would ask them, in English. 32 are **scored** questions, grouped into topics; 8 are **observation** questions, which no number here uses.
- The set is frozen. Each file carries its SHA-256 (`question_set_sha256`); changing a question makes a new version and starts a new series.
- The question texts are not published.

## Collection

- Platforms: ChatGPT (web, with search), Gemini (web), Google AI Mode. Market US, language English.
- Once a week, each scored question is asked once on each platform. A failed answer is retried under the collector's rules; an answer is never collected again because its result looked unfavourable.

## Which answers count

- An answer is **valid** when the platform returned a usable answer.
- A week **qualifies** on a platform when all 32 scored questions of the industry have a valid answer that week. Weeks that do not qualify are left out of every number and of `series`.
- The main numbers pool the **last 4 qualifying weeks** (`window`). With fewer, they use what there is and say how many (`window.weeks_used`). With none, the platform has no numbers (`status: "insufficient"`).

## The three numbers

All three are computed per platform, from scored questions only, with deterministic rules; no model judges an answer.

| Field | Numerator | Denominator |
| --- | --- | --- |
| `mention_rate` | valid answers that mention the brand (`mention_count`) | valid answers (`valid_answers`) |
| `avg_position` | sum of the brand's ranks | answers that rank it (`position_n`) |
| `citation_share` | cited links on the brand's own domain (`owned_citations`) | all cited links (`total_citations`) |

- **Mention**: any mention counts, favourable or not. Appearing only in a cited link is not a mention. Only registered brands and their registered aliases are matched.
- **Position**: the order in which brands first appear in the answer; 1 is first. Published only when `position_n` is at least 10, otherwise `null`.
- **Citation**: links are normalised before counting. A domain shared by several brands of one group is attributed to none of them.
- **No data**: a zero denominator gives `null`, never 0. A citation share of 0 means there were citations and none was on the brand's domain.
- `by_topic` gives mentions and valid answers per topic.
- `series` has one point per qualifying week (at most 12), named by its Monday (`week`); `collected_from` / `collected_to` are the days the answers were actually collected.

## What the numbers do not say

- No score across platforms, and no week-over-week change: one week has too few answers per platform.
- Not market share, sales or quality. The numbers describe how the AI platforms answered this question set on these days.

## Publication

1. The weekly batch passes the same quality gate as the official site: contract, file count, age, coverage of the stable platforms. Batches the gate rejects or holds are not published automatically.
2. The official site publishes the batch and checks it is live.
3. Only then is the same batch written here, built field by field from a fixed list (`schema/`), and scanned to make sure no answer text or question text is in it.

## Corrections

An error found later is fixed in a new batch and listed in [CHANGELOG.md](CHANGELOG.md). Earlier batches stay as they were published.
