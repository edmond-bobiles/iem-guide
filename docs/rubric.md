# Rating Rubric (v1)

How I rate IEMs for this project so the catalog stays consistent. I'm not an audio expert, so I'm relying on one graph source and a simple averaging rule instead of trying to judge everything by ear.

## The basics
- The three band ratings (bass, mids, treble) are what actually matter. Matching runs only on the stored dB numbers, never on tags.
- Tags are just shorthand generated from those numbers for display. An IEM can end up with more than one tag if it fits more than one rule.
- All ratings are relative to one rig and one target so entries are actually comparable to each other.

## Reference setup
- **Source:** `graph.hangout.audio` (B&K 5128 / 4620 rig)
- **Target:** `Harman IE 2019 (B&K 5128)`
- Stick to this source only—don't mix in graphs from 711 couplers or other sites. Save the graph share URL for every IEM.

## Bands and sample points
For each band, I read how far the curve sits from the target at these points:

| Band | Range | Frequencies read |
| --- | --- | --- |
| Bass | 20–200 Hz | 40, 80, 150 Hz |
| Mids | 200 Hz–3 kHz | 250, 500, 1k, 2k, 3k |
| Treble | 4–10 kHz | 4k, 5k, 6k, 8k, 10k |

A few reading rules:
- Read the deviation from the target at each frequency and average the left and right channels.
- Round each point to the nearest 0.5 dB.
- Average the points in each band and save that number in dB.
- Ignore anything above 10 kHz and skip narrow coupler peaks (they vary too much across units and ears).
- Don't move band edges around just to force a label I expected.

## Band levels
These are computed in code from the stored dB averages:

| Level | Rule |
| --- | --- |
| `on_target` | within ±2.0 dB |
| `high` | above +2.0 dB |
| `low` | below -2.0 dB |

## Neutral (Balanced)
The plain-language blurb shown on the site:
> Nothing is noticeably pushed forward or pulled back. Bass, mids, and treble sound even and natural. It doesn't mean perfectly flat, and there can still be a slight bass lift or lighter low end as long as nothing stands out.

I combined "neutral" and "balanced" into one tag since reviewers tend to use both terms loosely and mean slightly different things.

- **Graph rule:** none of the three band averages can be more than **3.0 dB** away from the target (`max(|bass|, |mids|, |treble|) <= 3.0`).
- **Review check (3 reviews per IEM):**
  - If 2 or more reviews call it clearly coloured (warm, bright, V-shaped, bass-heavy, etc.), drop `Neutral (Balanced)` and note why.
  - If only 1 review does, keep the tag but cap confidence at `medium`.

The 3.0 dB cutoff is provisional for now. Once around 15 IEMs are in, I'll check whether sets reviewers consistently call neutral pass and clearly warm or V-shaped sets fail—if not, I'll tweak the cutoff and log it below.

## Tags
More than one tag can apply at the same time:

| Tag | Rule | Plain meaning |
| --- | --- | --- |
| Neutral (Balanced) | See above | Even and natural, nothing sticks out |
| Warm | `bass` is `on_target` or `high`, and `treble` is `low` | Fuller and smoother, softer treble |
| Bright | `treble` is `high`, and `bass` is not `high` | Extra treble detail and sparkle |
| V-shaped | `bass` is `high` and `treble` is `high` | Strong bass and treble, vocals pushed back |
| Bass-boosted | `bass` is `high`, and `treble` is not `high` | Heavy bass emphasis |
| Vocal-forward | `mids` is `high` | Vocals and instruments up front |
| Lean | `bass` is `low` | Light, tight bass; less low-end weight |

Display rules:
- Show at most 3 tags, in the same order as the table above.
- If no tag applies, show `Mixed`.
- Always show the three band ratings too, so visitors can see what's behind the tags.

## Confidence
Pick the lowest level that applies:
- **Graph (`medium` max):** any band average is within 0.5 dB of ±2.0, or the largest deviation is within 0.5 dB of 3.0 when it decides `Neutral (Balanced)`.
- **Reviews (`medium` max):** reviewers disagree on a band, or 1 review contradicts a tag.
- **Unit variance (`low`):** noticeable sample-to-sample spread in measurements or reviews.
- **Both graph and reviews trigger (`low`):** drop confidence to `low`.

## Catalog conventions
- Rate with stock silicone tips unless noted otherwise.
- `priceUsd` is the regular (non-sale) price at the linked store, along with `priceChecked` (date) and `storeName`. Put sales in notes.
- `availability`: `in_stock` | `preorder` | `discontinued`. Stick to `in_stock` where possible.
- `connector`: `3.5mm` | `4.4mm` | `other`. Add a warning when it isn't `3.5mm`.
- Price tiers: **Budget** under $50, **Mid** $50–$150, **Upper** $150–$300.
- Every IEM needs at least 1 graph share URL and 3 review URLs.
- Summarize in my own words—no copied review text.

## Worked examples (provisional)
These numbers came from screenshot estimates, so I still need to verify the exact hover values and save the share/review URLs before adding them to `data/iems.json`.

| IEM | Bass | Mids | Treble | Tags | Confidence |
| --- | --- | --- | --- | --- | --- |
| Tangzu Wan'er 2 | +0.1 (`on_target`) | +0.8 (`on_target`) | -3.2 (`low`) | Warm | `medium` |
| Truthear Hexa | -2.5 (`low`) | +0.8 (`on_target`) | -1.6 (`on_target`) | Neutral (Balanced), Lean | `medium` |
| Tanchjim Kasier | +0.1 (`on_target`) | +0.4 (`on_target`) | -1.0 (`on_target`) | Neutral (Balanced) | `low` |

Notes:
- **Wan'er 2:** treble (`-3.2`) is just past the 3.0 cutoff, so it skips `Neutral (Balanced)`, and being within 0.5 dB of that cutoff caps confidence at `medium`.
- **Hexa:** bass (`-2.5`) sits within 0.5 dB of both `-2.0` and the `3.0` cutoff.
- **Kasier:** confidence is `low` because of unit-to-unit variance around 8 kHz.

## Known limitations
- Sample points aren't octave-weighted, so this is a quick approximation rather than a full acoustic model.
- Ratings are relative to one target, and actual sound shifts with fit and ear shape.
- Three levels (`low` / `on_target` / `high`) are pretty coarse—confidence is there to flag borderline cases.
- The 3.0 dB `Neutral (Balanced)` cutoff is provisional until I calibrate it around 15 IEMs.

## Change log
- **v1:** Initial rubric, allowed overlapping tags, and defined `Neutral (Balanced)`.