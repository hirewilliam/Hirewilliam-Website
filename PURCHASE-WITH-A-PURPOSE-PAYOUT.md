# Purchase With a Purpose: payout plan for additional original paintings

Working document, 5 December 2026. Nothing in the repo defines how a sale is split, so every number marked **(assumption)** is a placeholder to confirm before it goes on the site.

## 1. What the page sells today

Source of truth: `public/art/gallery.html` (the framed gallery), `seo/art-static.html` (crawler copy and Product schema), `public/pricing.md`, `public/llms.txt`, `README.md`, `index.html` (homepage Offer), `public/hirewilliam-aeo-domination-v2.html`, `public/sitemap.xml`.

| Item | Qty | Price | Status on site |
|---|---|---|---|
| Ngoma (The Dance) (dancer, yellow and green ground) | 1 | $8,000 | InStock |
| Kayamba (The Rattle) (dancer, red, orange and green ground) | 1 | $8,000 | InStock |
| Prints: Threshold, The Mantle, She Is Many, Mended, Phoenix | 5 titles | $80 each | InStock, no edition limit stated |
| Engineer placement registration fee | per placement | $300 | "donated in full" to the programme |

Maximum from the originals as listed: **$16,000**. Every page says proceeds "help cover a survivor's training, resources, feeding scheme, study guides and equipment", but no page says what share of a sale reaches the programme or what one survivor costs.

## 1b. The six additional paintings (sent 5 December 2026)

Swahili titles with English meanings set 6 December; descriptions from the photos. Signatures are visible on five of the six; the artist names need confirming before they go on the page. Orientation notes matter because the gallery frame crops to a tall 2:5 slot.

Pricing confirmed 5 December: the two Worker canvases are $8,000 each; the other works range from $12,000 to $28,000.

| # | Working title | What it shows | Photo orientation | Price |
|---|---|---|---|---|
| III | Chini ya Mibuyu (Under the Baobabs) | Baobab trees over two thatched huts, a watchtower, villagers, birds, sunset sky in green, yellow and orange | Landscape, as painted | $19,000 (confirmed) |
| IV | Dada Watatu (Three Sisters) | Three figures in green, blue and yellow robes with red sashes on a black ground | Photo is rotated 90°; painting is portrait | $14,000 (confirmed) |
| V | Kwaheri (Goodbye) | Profile of a woman in a red dress, black skin, white beads and earring, on an orange-to-red ground | Photo is rotated 90°; painting is portrait | $12,000 (confirmed) |
| VI | Mkulima (The Farmer) | Black-and-white figure with a hoe over the shoulder, splatter strokes on grey | Photo is rotated 90°; painting is tall and narrow | $8,000 (confirmed) |
| VII | Pamoja (Together) | Two tall Maasai figures in pink and white, beaded, on a crimson ground | Photo was upside down; corrected | $17,000 (confirmed) |
| VIII | Simba (Lion) | Lion and lioness among acacia trees under a pale sun, red and yellow sky | Photo is rotated 90°; painting is wide landscape | $16,000 (confirmed) |
| IX | Tumaini (Hope) | Four figures in rose robes on a pale blue ground framed in deep blue, signed bottom right | Portrait, as painted | $28,000 (confirmed) |
| X | Jembe na Panga (Hoe and Machete) | Tall figure with a hoe over the shoulder and a machete in hand, red vest and yellow trousers on blue | Photo is rotated 90°; painting is tall and narrow | $8,000 (confirmed); hung beside Mkulima (The Farmer) |

All ten works are priced. Tumaini (Hope) was set at $28,000 on 5 December after a market review: comparable East African originals list at roughly $1,000 to $3,000 on the open market, and the collection is priced on what reaches the programme.

Collection totals with the two originals already listed at $8,000 each:

| | Added by the eight new works | Full collection (10 works) |
|---|---|---|
| At the confirmed prices | $122,000 | $138,000 |

The page copy "Two works, $8,000 each" and the single-price Offer blocks no longer hold: every original needs its own price on the page and in the Product schema.

Two things to settle on the images themselves:

- **Files:** the photos came through chat, not as files. Drop the six originals into `public/art/` (or this folder) so they can be rotated, cropped and sized like the existing `painting-1.jpg` and `painting-2.jpg`.
- **Frame shape:** the originals section only fits tall 2:5 works. Chini ya Mibuyu (Under the Baobabs) and Simba (Lion) are landscapes and will need either their own wide frame style or a rework of the originals grid (section 7).

## 2. Decisions the payout plan depends on

| # | Decision | Recommended default |
|---|---|---|
| 1 | How many additional originals, and at what price | Settled for all ten works (section 1b), $122,000 added |
| 2 | Who the artist is and what they are paid | See the three scenarios in section 3 |
| 3 | Who pays shipping, crating and insurance | Buyer pays at cost, quoted by email, so it never dilutes the payout |
| 4 | How buyers pay | Bank transfer or invoice (near-zero fees) rather than card (about 3%) |
| 5 | What one survivor's full package costs | Needed to say "this painting funds N survivors" |
| 6 | How the programme share splits across the five buckets | Proposal in section 4 |

## 3. Payout per painting: three artist scenarios

Buyer pays shipping, bank transfer (assumption: $0 fees). If card payments are accepted, subtract about 3% of the sale price first. Programme share shown per scenario; the artist payout is the remainder.

| Painting | Price | Artist donates (100%) | 30% to artist (70%) | 50/50 (50%) |
|---|---|---|---|---|
| Tumaini (Hope) | $28,000 | $28,000 | $19,600 | $14,000 |
| Chini ya Mibuyu (Under the Baobabs) | $19,000 | $19,000 | $13,300 | $9,500 |
| Pamoja (Together) | $17,000 | $17,000 | $11,900 | $8,500 |
| Simba (Lion) | $16,000 | $16,000 | $11,200 | $8,000 |
| Dada Watatu (Three Sisters) | $14,000 | $14,000 | $9,800 | $7,000 |
| Kwaheri (Goodbye) | $12,000 | $12,000 | $8,400 | $6,000 |
| Mkulima (The Farmer) | $8,000 | $8,000 | $5,600 | $4,000 |
| Jembe na Panga (Hoe and Machete) | $8,000 | $8,000 | $5,600 | $4,000 |
| **Eight new works** | **$122,000** | **$122,000** | **$85,400** | **$61,000** |
| Ngoma (The Dance) and Kayamba (The Rattle) | $16,000 | $16,000 | $11,200 | $8,000 |
| **Full collection** | **$138,000** | **$138,000** | **$96,600** | **$69,000** |

Recommendation: fix one scenario for the whole collection and publish the percentage on the page ("70% of every sale goes to the programme" or "100%"). A single stated share is easier to defend than a per-painting deal, and buyers of an $8,000 work will ask.

## 4. Where the programme share goes (per survivor)

Proposed split across the five buckets the page already names **(assumption)**:

| Bucket | Share | Rationale |
|---|---|---|
| Training | 40% | The core cost: course fees, instructors, certification |
| Equipment | 25% | Laptop and connectivity, a one-off per survivor |
| Feeding scheme | 15% | Daily meals for the training period |
| Resources | 10% | Software, learning platforms, data |
| Study guides | 10% | Printed and digital materials |

Worked example at a package cost of **$1,500 per survivor (assumption)**:

| Programme receives per painting | Survivors funded per painting |
|---|---|
| $8,000 (artist donates) | 5.3 |
| $5,600 (30% to artist) | 3.7 |
| $4,000 (50/50) | 2.7 |

Replace $1,500 with the real package cost and the table updates: survivors per painting = programme share ÷ package cost.

## 5. What the collection funds

Survivors funded if every work sells, at a package cost of **$1,500 per survivor (assumption)** and the confirmed prices in section 1b.

| | Artist donates | 30% to artist | 50/50 |
|---|---|---|---|
| Eight new works ($122,000) | 81 | 56 | 40 |
| Full collection ($138,000) | 92 | 64 | 46 |

Each $300 registration fee adds a fifth of a survivor at that package cost, so five placements fund one more.

## 6. Payout timing and record keeping

- **Trigger:** payout to the artist and transfer to the programme happen only after funds clear, not on the email agreement.
- **Artist:** pay within 14 days of cleared funds; keep a one-line ledger per painting (title, buyer initials, date, gross, artist payout, programme transfer).
- **Programme:** transfer the programme share monthly in one batch, tagged by bucket per section 4, so a donor can be told what their painting paid for.
- **Registration fees:** the $300 placement fees already go to the programme in full; put them in the same ledger so the programme total is one number.
- **Sold works:** once a painting sells, mark it sold on the page (see section 7) rather than removing it, so past buyers and crawlers still find it.

## 7. What changes on the site when the paintings are added

Each new original touches the same eight places. Nothing is automated across them, so this is the checklist.

1. **Image:** `public/art/painting-N.jpg`, progressive JPEG, about 2:5 portrait (the two existing files are 646x1600 and 642x1600). The frame slot uses `aspect-ratio: 2 / 5` with `object-fit: cover`, so a squarer painting will be cropped.
2. **`public/art/gallery.html`:** add a `<figure class="original">` per painting with real alt text. The `.pair` grid is two columns and `max-width: 34rem`; with four or more originals it needs a wider grid (three or four columns) and a mobile rule. Update "Two original works of African art" and the "Two works, $8,000 each" terms line.
3. **`seo/art-static.html`:** add a Product block per painting (`#original-3`, `#original-4`...), with `offers.price`, and set `dateModified` on the WebPage. Mark sold originals `https://schema.org/SoldOut`.
4. **`README.md`** and **`public/pricing.md`:** update the count and the list of names.
5. **`public/llms.txt`:** three mentions (programme section, the "AI art prints that fund a cause" answer, the "Buy African art online" answer) all say "two original works".
6. **`index.html`:** the homepage Offer description and itemOffered description both say "Two original works".
7. **`public/hirewilliam-aeo-domination-v2.html`:** the "What is for sale" paragraph.
8. **`public/sitemap.xml`:** one `image:image` entry per painting, and bump `lastmod`.

Also worth adding while in there: a title, medium, dimensions and year per original (buyers of $8,000 works expect them), and the published programme share from section 3.

## 8. Open questions to settle before publishing

1. Titles were set on 6 December, Swahili with the English meaning beneath (Ngoma (The Dance), Kayamba (The Rattle), Mkulima (The Farmer), Jembe na Panga (Hoe and Machete), Chini ya Mibuyu (Under the Baobabs), Dada Watatu (Three Sisters), Kwaheri (Goodbye), Pamoja (Together), Simba (Lion), Tumaini (Hope)).
2. Artist name and payout scenario (section 3).
3. Real per-survivor package cost and bucket split (section 4).
4. Whether the originals should carry dimensions and medium on the page.
5. Whether to keep selling by email only or add a payment link (fees change the maths).
