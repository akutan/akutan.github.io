---
layout: post
title:  "MTG draft overview"
date:   2026-11-26 09:00:00 +0100
categories: magic
tags: mtg, draft
---

<div markdown="0">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&family=Source+Sans+3:wght@400;600;700&family=JetBrains+Mono:wght@400;600&display=swap">
<style>
.mtg-ledger{
  --ml-bg:#eef0f3; --ml-panel:#fff; --ml-fg:#1c2129; --ml-muted:#5b6470; --ml-line:#d5d9e0; --ml-accent:#7a4cc2;
  --ml-w:#efe6c4; --ml-u:#2e78c0; --ml-b:#3a3137; --ml-r:#c9442f; --ml-g:#3c8a4c; --ml-c:#9aa1aa;
  --ml-ex:#1f7a4a; --ml-good:#3f8f3a; --ml-mix:#a37410; --ml-poor:#c0571b; --ml-vpoor:#b3261e; --ml-on-chip:#fff;
  --ml-tag:#e7e9ee;
  --ml-display:"Barlow Condensed","Arial Narrow",Arial,sans-serif;
  --ml-body:"Source Sans 3","Segoe UI",system-ui,sans-serif;
  --ml-mono:"JetBrains Mono",ui-monospace,Menlo,Consolas,monospace;
  background:var(--ml-bg); color:var(--ml-fg); font-family:var(--ml-body); font-size:15px; line-height:1.5;
  max-width:1100px; margin:0 auto; padding:28px 16px 40px; border-radius:10px;
  display:flex; flex-direction:column; gap:20px; box-sizing:border-box;
}
@media (prefers-color-scheme: dark){
  .mtg-ledger--auto-dark{
    --ml-bg:#14171c; --ml-panel:#1c2027; --ml-fg:#e6e9ee; --ml-muted:#9aa3af; --ml-line:#2e343d; --ml-accent:#b08cf0;
    --ml-w:#e8ddb0; --ml-u:#4b95dc; --ml-b:#8a7f86; --ml-r:#e2614b; --ml-g:#58a868; --ml-c:#7d848d;
    --ml-ex:#4cc283; --ml-good:#7cc46d; --ml-mix:#e0a93a; --ml-poor:#ef8a4e; --ml-vpoor:#f0645b; --ml-on-chip:#111;
    --ml-tag:#262b33; color-scheme:dark;
  }
}
.mtg-ledger *,.mtg-ledger *::before,.mtg-ledger *::after{box-sizing:border-box}
.mtg-ledger h1{font-family:var(--ml-display);font-weight:700;font-size:2.5rem;line-height:1.05;margin:0;color:var(--ml-fg);text-wrap:balance;letter-spacing:.01em}
.mtg-ledger h2{font-family:var(--ml-display);font-weight:600;font-size:1.3rem;margin:0 0 8px;letter-spacing:.03em;text-transform:uppercase;color:var(--ml-fg)}
.mtg-ledger h3{font-family:var(--ml-body);font-size:.75rem;letter-spacing:.1em;text-transform:uppercase;color:var(--ml-muted);margin:0 0 4px;font-weight:700}
.mtg-ledger a{color:var(--ml-accent);word-break:break-word}
.mtg-ledger p{margin:0}
.ml-lede{color:var(--ml-muted);max-width:68ch;margin-top:6px!important}
.ml-grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(300px,100%),1fr));gap:16px}
.ml-box{background:var(--ml-panel);border:1px solid var(--ml-line);border-radius:8px;padding:14px 16px;min-width:0}
.ml-box ul{margin:0;padding-left:18px;display:flex;flex-direction:column;gap:6px}
.ml-box ul.ml-legend{list-style:none;padding-left:0;color:var(--ml-muted);font-size:.9rem}
.ml-conf{font-family:var(--ml-mono);font-size:.72rem;font-weight:600;padding:1px 6px;border-radius:4px;border:1px solid currentColor;white-space:nowrap;margin-right:4px}
.ml-conf-V{color:var(--ml-ex)} .ml-conf-R{color:var(--ml-mix)} .ml-conf-X{color:var(--ml-vpoor)}
.ml-pip{display:inline-block;width:14px;height:14px;border-radius:50%;border:1px solid rgba(0,0,0,.25);flex:none}
.ml-pip-W{background:var(--ml-w)} .ml-pip-U{background:var(--ml-u)} .ml-pip-B{background:var(--ml-b)} .ml-pip-R{background:var(--ml-r)} .ml-pip-G{background:var(--ml-g)} .ml-pip-C{background:var(--ml-c)}
.ml-verdict{font-family:var(--ml-display);font-weight:600;font-size:.95rem;letter-spacing:.04em;text-transform:uppercase;padding:2px 9px;border-radius:999px;color:var(--ml-on-chip);white-space:nowrap}
.ml-v-ex{background:var(--ml-ex)} .ml-v-good{background:var(--ml-good)} .ml-v-mix{background:var(--ml-mix)} .ml-v-poor{background:var(--ml-poor)} .ml-v-vpoor{background:var(--ml-vpoor)} .ml-v-early{background:var(--ml-muted)}
.ml-controls{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.ml-controls[hidden]{display:none}
.ml-chips{display:flex;flex-wrap:wrap;gap:6px;margin-right:8px}
.ml-lbl{font-size:.78rem;text-transform:uppercase;letter-spacing:.08em;color:var(--ml-muted)}
.ml-chip{font:inherit;font-size:.9rem;background:var(--ml-panel);color:var(--ml-fg);border:1px solid var(--ml-line);border-radius:999px;padding:4px 12px;cursor:pointer;line-height:1.3}
.ml-chip[aria-pressed="true"]{background:var(--ml-accent);border-color:var(--ml-accent);color:var(--ml-on-chip)}
.ml-chip:focus-visible,.ml-set>summary:focus-visible{outline:2px solid var(--ml-accent);outline-offset:2px}
.ml-list{display:flex;flex-direction:column;gap:8px}
.ml-set{background:var(--ml-panel);border:1px solid var(--ml-line);border-radius:8px}
.ml-set[hidden]{display:none}
.ml-set>summary{list-style:none;cursor:pointer;display:grid;grid-template-columns:minmax(170px,1.3fr) 120px minmax(200px,2fr) auto;gap:12px;align-items:center;padding:12px 16px}
.ml-set>summary::-webkit-details-marker{display:none}
.ml-name{font-family:var(--ml-display);font-weight:600;font-size:1.25rem;line-height:1.1}
.ml-date{font-family:var(--ml-mono);font-size:.78rem;color:var(--ml-muted)}
.ml-size{font-size:.88rem}
.ml-size small{display:block;color:var(--ml-muted);font-size:.78rem}
.ml-best{display:flex;flex-direction:column;gap:3px;font-size:.9rem;min-width:0}
.ml-deck{display:flex;align-items:center;gap:5px}
.ml-vcell{justify-self:end;display:flex;gap:6px;align-items:center}
.ml-body{border-top:1px solid var(--ml-line);padding:14px 16px 16px;display:grid;grid-template-columns:repeat(auto-fit,minmax(min(260px,100%),1fr));gap:14px 22px;font-size:.93rem}
.ml-full{grid-column:1/-1}
.ml-conflict{border-left:3px solid var(--ml-vpoor);padding-left:10px}
.ml-tag{display:inline-block;background:var(--ml-tag);border-radius:4px;padding:0 6px;margin:2px 4px 2px 0;font-size:.85rem}
.ml-tblwrap{overflow-x:auto}
.ml-speed{border-collapse:collapse;width:100%;font-size:.9rem;margin:0}
.ml-speed th,.ml-speed td{padding:5px 8px;border:0;border-bottom:1px solid var(--ml-line);text-align:left;background:none;color:var(--ml-fg)}
.ml-speed .ml-n{text-align:right;font-family:var(--ml-mono);font-variant-numeric:tabular-nums}
.ml-foot{font-size:.85rem;color:var(--ml-muted);margin-top:6px!important}
@media (max-width:760px){
  .ml-set>summary{grid-template-columns:1fr auto}
  .ml-size,.ml-best{grid-column:1/-1}
  .ml-vcell{grid-row:1;grid-column:2}
  .mtg-ledger h1{font-size:2rem}
}
</style>
<div class="mtg-ledger">
  <section class="ml-controls" aria-label="Filters" hidden>
    <span class="ml-lbl">Year</span>
    <span class="ml-chips" data-filter="year">
      <button type="button" class="ml-chip" aria-pressed="true" data-v="all">All</button>
      <button type="button" class="ml-chip" aria-pressed="false" data-v="2026">2026</button>
<button type="button" class="ml-chip" aria-pressed="false" data-v="2025">2025</button>
<button type="button" class="ml-chip" aria-pressed="false" data-v="2024">2024</button>
<button type="button" class="ml-chip" aria-pressed="false" data-v="2023">2023</button>
<button type="button" class="ml-chip" aria-pressed="false" data-v="2022">2022</button>
    </span>
    <span class="ml-lbl">Size</span>
    <span class="ml-chips" data-filter="size">
      <button type="button" class="ml-chip" aria-pressed="true" data-v="all">All</button>
      <button type="button" class="ml-chip" aria-pressed="false" data-v="Full">Full</button>
      <button type="button" class="ml-chip" aria-pressed="false" data-v="Small">Small</button>
    </span>
    <button type="button" class="ml-chip ml-toggle" aria-pressed="false">Expand all</button>
  </section>
  <section class="ml-list">
<details class="ml-set" id="set-trk" data-year="2026" data-size="Full">
<summary>
<div><div class="ml-name">Star Trek</div><div class="ml-date">TRK · Nov 13, 2026</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Gruul landfall 58.3%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos Klingons 58.0%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari graveyard 57.6%</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-early">Too early</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Beam me up (recast spells from graveyard by bouncing a creature)</span><span class="ml-tag">Federation (counts creature types)</span><span class="ml-tag">Strange new worlds (differently named lands)</span><span class="ml-tag">Spacecraft / station</span><span class="ml-tag">Borg</span><span class="ml-tag">Dilemma (UB)</span></p></div>
<div><h3>Best decks</h3><p>After the first week on 17lands (88k games), red is in four of the top five colour pairs. Dimir is last at 49.3%, six points under the 55.3% average. It is a fast format: 8.65 turns per game, with a 54.3% win rate on the play.</p></div>
<div><h3>Reception</h3><p>Draftsim ranks it 5th of 2026: functional core-set-style gameplay with reasonable colour balance, but bland board play and a poor Universes Beyond fit for Magic.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgazone.com/limited-weekend-update-star-trek-red-alert-the-red-shirts-are-winning/" rel="noopener">MTG Arena Zone: Red Alert (17lands)</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a> · <a href="https://magic.wizards.com/en/news/feature/star-trek-prerelease-guide" rel="noopener">Wizards: Star Trek prerelease guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-fra" data-year="2026" data-size="Full">
<summary>
<div><div class="ml-name">Reality Fracture</div><div class="ml-date">FRA · Oct 2, 2026</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius surveil (best 2-colour)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Dimir self-mill</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari graveyard</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-ex">Excellent</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Empower Jace (grows a Jace planeswalker token)</span><span class="ml-tag">Heartwood tokens (R/G mana rocks)</span><span class="ml-tag">Prepared (returning)</span><span class="ml-tag">Echoed pairs (paired versions of iconic cards)</span><span class="ml-tag">Surveil</span></p></div>
<div><h3>Best decks</h3><p>Draftsim tier list: WU, UB, BG, RG, UR, GW, GU, BR, RW, WB. Splashing is easy and rewarding, so good-stuff piles act as an eleventh archetype. Aggro (RW, WB, BR) is weak. Slowest format of the period: 9.85 turns per game.</p></div>
<div><h3>Reception</h3><p>Clear #1 of 2026 for Draftsim (an &#39;all-timer&#39;); Card Kingdom calls it &#39;really incredible&#39;. Main criticism: aggro is underpowered and some bombs (Ajani Unrelenting) are absurd.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-reality-fracture-draft-guide/" rel="noopener">Draftsim: Ultimate FRA draft guide</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-hob" data-year="2026" data-size="Small">
<summary>
<div><div class="ml-name">The Hobbit</div><div class="ml-date">HOB · Aug 14, 2026</div></div>
<div class="ml-size">Small<small>~193 cards; 5 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos amass (tier 1)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari ferocious</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros dwarves</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-poor">Poor</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Storied / enduring story</span><span class="ml-tag">Recruit</span><span class="ml-tag">Adventures</span><span class="ml-tag">Amass</span><span class="ml-tag">Ferocious</span><span class="ml-tag">Landfall</span><span class="ml-tag">Hone counters</span></p></div>
<div><h3>Best decks</h3><p>Black is overpowered and red second; green is worst. Draftsim tiers: BR alone in tier 1; BG, RW and WU tier 2; GU elves and off-pairs bottom. WU became more competitive later in the format.</p></div>
<div><h3>Reception</h3><p>A dud. Early impressions were positive, with Card Kingdom saying it felt like classic Draft, but the format was solved within days and is badly colour-imbalanced. Games are repetitive, many rares are unplayable and storied fell flat. Draftsim ranks it last of 2026, and MTGRocks calls it &#39;one of the worst Limited experiences in the past decade&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-hob-draft-guide/" rel="noopener">Draftsim: Ultimate HOB draft guide</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a> · <a href="https://blog.cardkingdom.com/the-hobbit-draft-guide/" rel="noopener">Card Kingdom: Hobbit draft guide</a> · <a href="https://www.magic.wizards.com/en/news/feature/the-tale-of-the-hobbit-vision-design" rel="noopener">Wizards: Hobbit vision design</a></p></div>
</div>
</details>
<details class="ml-set" id="set-msh" data-year="2026" data-size="Full">
<summary>
<div><div class="ml-name">Marvel Super Heroes</div><div class="ml-date">MSH · Jun 26, 2026</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius fliers / good stuff</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Selesnya heroes</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span>Green-based splash midrange</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Power-up (mana sink)</span><span class="ml-tag">Teamwork (tap creatures as a cost)</span><span class="ml-tag">Plans (new card type)</span><span class="ml-tag">Connive</span><span class="ml-tag">Transforming double-faced mythics</span></p></div>
<div><h3>Best decks</h3><p>White and blue are overpowered, red is underpowered, and heroes beat villains. Per 17lands via Draftsim, red&#39;s best common (Lightning Strike) wins only 55.2%. Archetypes are soft, so card quality and splashing bombs matter more than synergy.</p></div>
<div><h3>Reception</h3><p>Draftsim&#39;s guide author enjoyed it more than any other 2026 set, yet calls it &#39;fun but poorly balanced&#39;; Draftsim&#39;s year ranking puts it 4th, &#39;good, not great&#39;. The Universes Beyond theme drew notable online negativity.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-msh-draft-guide/" rel="noopener">Draftsim: Ultimate MSH draft guide</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-sos" data-year="2026" data-size="Full">
<summary>
<div><div class="ml-name">Secrets of Strixhaven</div><div class="ml-date">SOS · Apr 24, 2026</div></div>
<div class="ml-size">Full<small>5 college archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Lorehold graveyard midrange</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Silverquill repartee aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-C" title="C"></span><span>4–5 colour converge &#39;soup&#39;</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Prepare</span><span class="ml-tag">Repartee (WB)</span><span class="ml-tag">Opus (UR)</span><span class="ml-tag">Infusion (BG)</span><span class="ml-tag">Flashback (RW)</span><span class="ml-tag">Increment (GU)</span><span class="ml-tag">Paradigm</span><span class="ml-tag">Converge</span><span class="ml-tag">Mystical Archive bonus sheet</span></p></div>
<div><h3>Best decks</h3><p>&#39;White aggro vs. value piles&#39;: Lorehold and Silverquill go under; converge soups go over. Witherbloom is clearly worst and Quandrix mostly gets absorbed into soups. Removal is very strong.</p></div>
<div><h3>Reception</h3><p>Opinion is mixed, but Draftsim ranks it 2nd of 2026 and recommends it. Praised: the Mystical Archive bonus sheet and prepared spells. Criticised: samey soup decks.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-sos-draft-guide/" rel="noopener">Draftsim: Ultimate SOS draft guide</a> · <a href="https://magic.gg/news/secrets-of-strixhaven-draft-overview-the-secret-is-out" rel="noopener">magic.gg: SOS draft overview</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-tmt" data-year="2026" data-size="Small">
<summary>
<div><div class="ml-name">Teenage Mutant Ninja Turtles</div><div class="ml-date">TMT · Mar 6, 2026</div></div>
<div class="ml-size">Small<small>~185–190 cards; 5 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Orzhov sneak</span></span><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Izzet artifacts</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span>5-colour green (Everything Pizza)</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Sneak (ninjutsu variant)</span><span class="ml-tag">Mutagen tokens</span><span class="ml-tag">Disappear</span><span class="ml-tag">Alliance</span><span class="ml-tag">Classes</span><span class="ml-tag">Pick-Two Draft supported</span></p></div>
<div><h3>Best decks</h3><p>Draftsim&#39;s &#39;Big Three&#39; are WB Sneak, UR Artifacts and green midrange. RW Alliance is fine; BG Disappear and GU Mutagen underperform. Cheap deathtouchers overperform (Squirrelanoids 57.7% GIH).</p></div>
<div><h3>Reception</h3><p>Panned at first for the IP, then came around. Draftsim ranks it 3rd of 2026; Wargamer calls it the clear winner of the three small sets. Main limit: short shelf life of a small set.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-tmnt-draft-guide/" rel="noopener">Draftsim: Ultimate TMT draft guide</a> · <a href="https://www.wargamer.com/magic-the-gathering/the-hobbit-small-sets" rel="noopener">Wargamer: small sets</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-ecl" data-year="2026" data-size="Full">
<summary>
<div><div class="ml-name">Lorwyn Eclipsed</div><div class="ml-date">ECL · Jan 23, 2026</div></div>
<div class="ml-size">Full<small>5 typal + 5 minor archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari elves (#1)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius merfolk</span></span><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Izzet elementals</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Vivid (counts colours among permanents)</span><span class="ml-tag">Blight (-1/-1 counters as a cost)</span><span class="ml-tag">Kindred returns</span><span class="ml-tag">Changelings</span><span class="ml-tag">Convoke</span><span class="ml-tag">Hybrid mana</span></p></div>
<div><h3>Best decks</h3><p>Five typal pairs carry the set: GW Kithkin, WU Merfolk, BR Goblins, UR Elementals, BG Elves. Elves was the best deck at the Pro Tour (magic.gg). The five non-typal pairs are largely traps. Slow, board-stall-heavy games.</p></div>
<div><h3>Reception</h3><p>Polarizing. Loved for nostalgia and flavour, criticised for on-rails drafting. Card Kingdom&#39;s guide says it is better than first impressions suggest, with success possible in all colours. Draftsim ranks it 6th of 7 in its year-end list: &#39;palatable for about five drafts&#39;, and a poor Sealed format.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://magic.gg/news/lorwyn-eclipsed-draft-overview" rel="noopener">magic.gg: ECL draft overview</a> · <a href="https://blog.cardkingdom.com/lorwyn-eclipsed-draft-guide/" rel="noopener">Card Kingdom: ECL draft guide</a> · <a href="https://draftsim.com/mtg-2026-draft-formats-ranked/" rel="noopener">Draftsim: 2026 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-tla" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Avatar: The Last Airbender</div><div class="ml-date">TLA · Nov 2025</div></div>
<div class="ml-size">Full</div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius (early favourite)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>Mono-colour payoffs viable</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Airbend</span><span class="ml-tag">Waterbend</span><span class="ml-tag">Earthbend</span><span class="ml-tag">Firebend</span><span class="ml-tag">Lessons</span><span class="ml-tag">Allies</span><span class="ml-tag">Mono-colour payoff cycle</span></p></div>
<div><h3>Best decks</h3><p>White is the best colour (Draftsim); WU was magic.gg&#39;s early favourite; mono-colour decks are a real option. Tempo-driven and very bomb-heavy.</p></div>
<div><h3>Reception</h3><p>Card Kingdom: B, best mechanic design of 2025, but games often decided by tempo or unbeatable rares. CoolStuffInc: a fine set that &#39;isn&#39;t anything special&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a> · <a href="https://www.coolstuffinc.com/a/michaelongsmith-seo-12292025-a-look-back-at-the-best-and-worst-of-2025-for-limited" rel="noopener">CoolStuffInc: best and worst of 2025</a> · <a href="https://magic.gg/news/magic-the-gathering-avatar-the-last-airbender-draft-overview" rel="noopener">magic.gg: TLA draft overview</a></p></div>
</div>
</details>
<details class="ml-set" id="set-spmom1" data-year="2025" data-size="Small">
<summary>
<div><div class="ml-name">Marvel&#39;s Spider-Man</div><div class="ml-date">SPM / OM1 · Sep 26, 2025</div></div>
<div class="ml-size">Small<small>188–193 cards; 5 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>No standout; avoid red</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-vpoor">Very poor</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Web-slinging</span><span class="ml-tag">Mayhem (madness variant)</span><span class="ml-tag">Connive</span><span class="ml-tag">Villains</span><span class="ml-tag">Debut of Pick-Two Draft</span><span class="ml-tag">Digital version renamed &#39;Through the Omenpaths&#39;</span></p></div>
<div><h3>Best decks</h3><p>Red was unplayable: per 17lands, only one non-rare red card beat the average win rate. Worst-performing set ever on Arena by one measure.</p></div>
<div><h3>Reception</h3><p>Card Kingdom: F, &#39;one of the worst Limited formats of all time&#39;. CoolStuffInc agrees.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a> · <a href="https://draftsim.com/mtg-spm-draft-guide/" rel="noopener">Draftsim: SPM draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-eoe" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Edge of Eternities</div><div class="ml-date">EOE · Aug 1, 2025</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-C" title="C"></span><span>No dominant pair (3-point spread)</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Station / Spacecraft</span><span class="ml-tag">Warp</span><span class="ml-tag">Void</span><span class="ml-tag">Lander tokens</span><span class="ml-tag">Landfall</span></p></div>
<div><h3>Best decks</h3><p>Best-balanced set of 2025: about 3 percentage points between the best and worst pair on 17lands, versus a typical 7. Slow; games often decided by game-changing uncommons.</p></div>
<div><h3>Reception</h3><p>Card Kingdom: B−, balanced but samey games. CoolStuffInc: &#39;pretty solid&#39;, with one of the best Limited bonus sheets ever.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a> · <a href="https://www.coolstuffinc.com/a/michaelongsmith-seo-12292025-a-look-back-at-the-best-and-worst-of-2025-for-limited" rel="noopener">CoolStuffInc: best and worst of 2025</a></p></div>
</div>
</details>
<details class="ml-set" id="set-fin" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Final Fantasy</div><div class="ml-date">FIN · Jun 2025</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Izzet 57.5% (best)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari + splash (early leader)</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-ex">Excellent</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Job select</span><span class="ml-tag">Saga creatures (Summons)</span><span class="ml-tag">Towns (fixing lands)</span><span class="ml-tag">Equipment</span></p></div>
<div><h3>Best decks</h3><p>Only Gruul (53.4%) was below average on 17lands; several pairs within 1 point of the top. Aggro, midrange and true control all viable.</p></div>
<div><h3>Reception</h3><p>Best Limited format of 2025 for both Card Kingdom (the year&#39;s only A) and CoolStuffInc.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://www.coolstuffinc.com/a/michaelongsmith-seo-12292025-a-look-back-at-the-best-and-worst-of-2025-for-limited" rel="noopener">CoolStuffInc: best and worst of 2025</a> · <a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-tdm" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Tarkir: Dragonstorm</div><div class="ml-date">TDM · Apr 2025</div></div>
<div class="ml-size">Full<small>5 clan archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari stall + lifegain</span></span><span class="ml-deck"><span class="ml-pip ml-pip-C" title="C"></span><span>5-colour dragon soup</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Clan mechanics: mobilize, flurry, endure, renew, harmonize</span><span class="ml-tag">Behold</span><span class="ml-tag">Omen cards</span><span class="ml-tag">Dragonstorm</span></p></div>
<div><h3>Best decks</h3><p>Boros aggro was the top deck. Card Kingdom saw only Boros aggro and five-colour dragon soup as consistently viable, while CoolStuffInc had Golgari close behind Boros and found the dragon decks &#39;fairly mediocre&#39;.</p></div>
<div><h3>Reception</h3><p>Card Kingdom: C, too few viable decks. CoolStuffInc: serviceable, but a three-colour clan set whose best decks were two colours.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a> · <a href="https://www.coolstuffinc.com/a/michaelongsmith-seo-12292025-a-look-back-at-the-best-and-worst-of-2025-for-limited" rel="noopener">CoolStuffInc: best and worst of 2025</a></p></div>
</div>
</details>
<details class="ml-set" id="set-dft" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Aetherdrift</div><div class="ml-date">DFT · Feb 2025</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari 59.5%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Simic 59.3%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span>Mono-green + splash ~61%</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Start your engines! / speed</span><span class="ml-tag">Exhaust</span><span class="ml-tag">Vehicles</span><span class="ml-tag">Cycling</span></p></div>
<div><h3>Best decks</h3><p>Green was clearly best (early 17lands via MTGRocks). Boros was worst at 52.3%; vehicles and speed fell flat. Fun build-arounds: Push the Limit, Aether Syphon.</p></div>
<div><h3>Reception</h3><p>Maligned for flavour, praised as Limited: Card Kingdom B; CoolStuffInc &#39;one of the best Limited formats of the year&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgrocks.com/mtg-aetherdrift-draft-has-a-major-color-balance-problem/" rel="noopener">MTGRocks: Aetherdrift colour balance</a> · <a href="https://blog.cardkingdom.com/ranking-the-limited-formats-of-2025/" rel="noopener">Card Kingdom: 2025 formats ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-inr" data-year="2025" data-size="Full">
<summary>
<div><div class="ml-name">Innistrad Remastered</div><div class="ml-date">INR · Jan 2025</div></div>
<div class="ml-size">Full<small>Remaster</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos madness</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Orzhov aristocrats</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Innistrad greatest hits: flashback, transform cards, disturb, madness, decayed</span></p></div>
<div><h3>Best decks</h3><p>Draftsim&#39;s preview picks Black-Red vampires and madness as one of the best-supported archetypes, with White-Black aristocrats also well supported. Red-Green gets the most pessimistic outlook. Finding your lane early pays off.</p></div>
<div><h3>Reception</h3><p>GamingTrend scores it 91/100 and calls it &#39;among the best draft sets I&#39;ve ever seen&#39;. The catch is that there are a lot of mechanics to manage.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-inr-draft-guide/" rel="noopener">Draftsim: INR draft guide</a> · <a href="https://gamingtrend.com/reviews/magic-the-gathering-innistrad-remastered-review-a-bloody-good-time/" rel="noopener">GamingTrend: INR review</a></p></div>
</div>
</details>
<details class="ml-set" id="set-fdn" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Foundations</div><div class="ml-date">FDN · Nov 2024</div></div>
<div class="ml-size">Full<small>Core set, 10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>Mono-white + splash (top on 17lands)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Dimir threshold</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius fliers</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">No new mechanics</span><span class="ml-tag">Threshold (UB)</span><span class="ml-tag">Raid (BR)</span><span class="ml-tag">Morbid (BG)</span><span class="ml-tag">Prowess</span><span class="ml-tag">Landfall</span><span class="ml-tag">Flashback</span></p></div>
<div><h3>Best decks</h3><p>White was clearly best: the six highest-win-rate commons were all white, and mono-white with a splash topped 17lands (MTGRocks). Dimir was the strongest non-white option, and MTG Arena Zone&#39;s tier list puts Dimir and Azorius on top. Green was worst (Draftsim).</p></div>
<div><h3>Reception</h3><p>Well liked as a simple, classic format (Draftsim calls it the best set to draft for beginners), with the caveat that it was &#39;surprisingly unbalanced&#39; (MTGRocks).</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgrocks.com/mtg-foundations-draft-is-wildly-unbalanced" rel="noopener">MTGRocks: Foundations unbalanced</a> · <a href="https://mtgazone.com/fdn-draft-guide/" rel="noopener">MTG Arena Zone: FDN draft guide</a> · <a href="https://draftsim.com/mtg-fdn-draft-guide/" rel="noopener">Draftsim: FDN draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-dsk" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Duskmourn: House of Horror</div><div class="ml-date">DSK · Sep 2024</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>Mono-white + splash 66.7% (top players)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius tempo</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros aggro</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Eerie</span><span class="ml-tag">Survival</span><span class="ml-tag">Impending</span><span class="ml-tag">Manifest dread</span><span class="ml-tag">Rooms</span><span class="ml-tag">Delirium</span></p></div>
<div><h3>Best decks</h3><p>White&#39;s uncommons dominated (five of the top twelve cards by win rate were white uncommons). Black was weakest: its best common ranked 46th of all commons.</p></div>
<div><h3>Reception</h3><p>Draftsim: fun, with decent balance and every colour pair at least somewhat viable.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgrocks.com/elite-uncommons-let-you-dominate-duskmourn-draft-with-no-bombs/" rel="noopener">MTGRocks: elite uncommons</a> · <a href="https://mtgrocks.com/duskmourn-data-reveals-incredibly-underpowered-limited-color/" rel="noopener">MTGRocks: weak black</a> · <a href="https://draftsim.com/mtg-dsk-draft-guide/" rel="noopener">Draftsim: DSK draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-blb" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Bloomburrow</div><div class="ml-date">BLB · Aug 2024</div></div>
<div class="ml-size">Full<small>10 animal-typal archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari squirrels (early leader)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Simic frogs</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Selesnya rabbits</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Offspring</span><span class="ml-tag">Forage</span><span class="ml-tag">Gift</span><span class="ml-tag">Valiant</span><span class="ml-tag">Expend</span><span class="ml-tag">Typal pairs (birds, rats, lizards, otters...)</span></p></div>
<div><h3>Best decks</h3><p>Golgari squirrels led early 17lands data; the best uncommon was its signpost, Vinereap Mentor. MTG Arena Zone puts Simic in its top tier. White rabbit commons were good in every deck.</p></div>
<div><h3>Reception</h3><p>Loved for flavour; experienced drafters found it low-consistency with a high on-the-play advantage. A CoolStuffInc writer: &#39;not my favorite draft format&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgrocks.com/bloomburrow-limited-overrun-by-squirrels-leaving-otters-in-the-dust/" rel="noopener">MTGRocks: squirrels lead</a> · <a href="https://mtgazone.com/bloomburrow-blb-draft-guide/" rel="noopener">MTG Arena Zone: BLB draft guide</a> · <a href="https://draftsim.com/mtg-blb-draft-guide/" rel="noopener">Draftsim: BLB draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-mh3" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Modern Horizons 3</div><div class="ml-date">MH3 · Jun 2024</div></div>
<div class="ml-size">Full<small>Supplemental; premium price</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Gruul Eldrazi</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros energy</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-ex">Excellent</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Energy</span><span class="ml-tag">Eldrazi spawn / devoid</span><span class="ml-tag">Affinity</span><span class="ml-tag">Modal double-faced cards</span><span class="ml-tag">70+ keywords in total</span></p></div>
<div><h3>Best decks</h3><p>Draftsim puts Gruul Eldrazi and Boros aggro in the top tier and Rakdos artifacts at the bottom. After the first week, Card Kingdom described the format as Eldrazi against energy, with mono-red and Red-White the strongest energy builds and Writhing Chrysalis an exceptionally strong common.</p></div>
<div><h3>Reception</h3><p>Reviews were glowing: Draftsim &#39;Limited players get a win&#39;; GamingTrend 90/100, &#39;one of the best draft formats I&#39;ve seen in a long time&#39;. The main criticism is balance, with TheGamer calling the format warped by Basking Broodscale.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-mh3-draft-guide/" rel="noopener">Draftsim: MH3 draft guide</a> · <a href="https://gamingtrend.com/reviews/magic-the-gathering-modern-horizons-3-review--e2-8f-a4-everything-old-is-new-again" rel="noopener">GamingTrend: MH3 review</a> · <a href="https://blog.cardkingdom.com/modern-horizons-3-draft-guide/" rel="noopener">Card Kingdom: MH3 draft guide</a> · <a href="https://www.thegamer.com/magic-the-gathering-mtg-2024-sets-ranked/" rel="noopener">TheGamer: 2024 sets ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-otj" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Outlaws of Thunder Junction</div><div class="ml-date">OTJ · Apr 2024</div></div>
<div class="ml-size">Full<small>10 archetypes + Breaking News sheet</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span>Green-based decks</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos (most played)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Gruul (most played)</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Plot</span><span class="ml-tag">Crimes</span><span class="ml-tag">Saddle</span><span class="ml-tag">Spree</span><span class="ml-tag">Outlaws</span></p></div>
<div><h3>Best decks</h3><p>Green had the best colour win rate on early 17lands data (56.6% against a 55% average) and blue the worst, at about 52%. Rakdos and Gruul were among the popular pairs.</p></div>
<div><h3>Reception</h3><p>TheGamer: &#39;the limited environment was a blast with its huge amount of interaction and varied deck archetypes.&#39; MTG Arena Zone&#39;s early data showed clearly uneven colour balance.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgazone.com/outlaws-of-thunder-junction-otj-draft-guide-best-cards-and-meta-report/" rel="noopener">MTG Arena Zone: OTJ meta report</a> · <a href="https://www.thegamer.com/magic-the-gathering-mtg-2024-sets-ranked/" rel="noopener">TheGamer: 2024 sets ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-mkm" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Murders at Karlov Manor</div><div class="ml-date">MKM · Feb 2024</div></div>
<div class="ml-size">Full<small>First set with Play Boosters</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Selesnya aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>Any white aggro</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Disguise / cloak</span><span class="ml-tag">Collect evidence</span><span class="ml-tag">Suspect</span><span class="ml-tag">Investigate / Clues</span></p></div>
<div><h3>Best decks</h3><p>White was widely acknowledged as best, so the white aggro decks were the best archetypes. Black was the weakest colour.</p></div>
<div><h3>Reception</h3><p>Divisive: &#39;some people loving it and some despising it&#39; (MTG Arena Zone). Draftsim found it fun but swingy.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgazone.com/murders-at-karlov-manor-mkm-draft-guide/" rel="noopener">MTG Arena Zone: MKM draft guide</a> · <a href="https://draftsim.com/the-ultimate-guide-to-murders-at-karlov-manor-draft/" rel="noopener">Draftsim: MKM draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-rvr" data-year="2024" data-size="Full">
<summary>
<div><div class="ml-name">Ravnica Remastered</div><div class="ml-date">RVR · Jan 2024</div></div>
<div class="ml-size">Full<small>Remaster, 10 guilds</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Selesnya synergy</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Guild archetypes; most guild keywords present, cipher absent</span></p></div>
<div><h3>Best decks</h3><p>Draftsim&#39;s guide rates Boros as the strongest pick, praises Selesnya as one of the more synergistic gameplans and sees Golgari as weaker for lack of graveyard payoffs. Greedy five-colour piles are not rewarded.</p></div>
<div><h3>Reception</h3><p>Fine but unremarkable. TheGamer: &#39;It wasn&#39;t necessarily bad to draft, but lots of the cards weren&#39;t anything to write home about.&#39; Draftsim also found the power level low.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-rvr-draft-guide/" rel="noopener">Draftsim: RVR draft guide</a> · <a href="https://www.thegamer.com/magic-the-gathering-mtg-2024-sets-ranked/" rel="noopener">TheGamer: 2024 sets ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-lci" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">The Lost Caverns of Ixalan</div><div class="ml-date">LCI · Nov 2023</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius fliers / artifacts (top pair)</span></span><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span>White-based tempo</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Craft</span><span class="ml-tag">Discover</span><span class="ml-tag">Descend</span><span class="ml-tag">Explore</span><span class="ml-tag">Map tokens</span><span class="ml-tag">Caves</span></p></div>
<div><h3>Best decks</h3><p>Azorius was the top pair on early 17lands; white best colour, blue second; Simic weak. A tempo format where falling behind is punished.</p></div>
<div><h3>Reception</h3><p>Not an all-time great, but plenty of fun (CoolStuffInc). Opinions on colour balance differ: Face to Face Games calls the two-colour pairs &#39;pretty evenly balanced&#39;, while Draftsim says the balance &#39;hasn&#39;t been especially impressive&#39;, which the 17lands colour ranking supports.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-lci-draft-guide/" rel="noopener">Draftsim: LCI draft guide</a> · <a href="https://mtgazone.com/best-commons-and-uncommons-hidden-gems-and-trap-cards-for-the-lost-caverns-of-ixalan-lci-limited/" rel="noopener">MTG Arena Zone: LCI data</a> · <a href="https://coolstuffinc.com/a/jimdavis-12012023-going-from-bronze-to-mythic-in-the-lost-caverns-of-ixalan-draft" rel="noopener">CoolStuffInc: Bronze to Mythic</a></p></div>
</div>
</details>
<details class="ml-set" id="set-woe" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">Wilds of Eldraine</div><div class="ml-date">WOE · Sep 2023</div></div>
<div class="ml-size">Full<small>10 archetypes + Enchanting Tales</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros celebration 60.7%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Golgari food 58.8%</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos rats 58.5%</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Bargain</span><span class="ml-tag">Celebration</span><span class="ml-tag">Roles</span><span class="ml-tag">Adventures</span><span class="ml-tag">Food</span></p></div>
<div><h3>Best decks</h3><p>Quick Draft 17lands numbers (MTG Arena Zone). Red best colour, blue worst; UW was the weakest pair. Draftsim picked Golgari Food as the best archetype.</p></div>
<div><h3>Reception</h3><p>Fast but balanced, several viable playstyles (Draftsim); Card Kingdom: &#39;not too fast, and not too slow&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgazone.com/wild-of-eldraine-woe-quick-draft-guide/" rel="noopener">MTG Arena Zone: WOE Quick Draft data</a> · <a href="https://draftsim.com/mtg-woe-draft-guide/" rel="noopener">Draftsim: WOE draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-cmm" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">Commander Masters</div><div class="ml-date">CMM · Aug 2023</div></div>
<div class="ml-size">Full<small>Commander Draft, 20-card packs, pick two</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-G" title="G"></span><span>Green ramp</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Commander Draft rules</span><span class="ml-tag">Any two mono-coloured legends can partner</span><span class="ml-tag">Pick two cards at a time</span></p></div>
<div><h3>Best decks</h3><p>Draftsim considers green the best colour in Commander Draft sets generally. There is no win-rate data, as the set was not on Arena.</p></div>
<div><h3>Reception</h3><p>Designed with a strong emphasis on drafting well, but the high pack price meant drafts were few and far between. Wargamer calls it &#39;a mixed bag&#39; and ranks it 8th of 9 sets from 2023.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-cmm-draft-guide/" rel="noopener">Draftsim: CMM draft guide</a> · <a href="https://magic.gg/news/commander-masters-draft-primer" rel="noopener">magic.gg: CMM draft primer</a> · <a href="https://www.wargamer.com/magic-the-gathering/2023-mtg-sets-ranked" rel="noopener">Wargamer: 2023 sets ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-ltr" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">The Lord of the Rings</div><div class="ml-date">LTR · Jun 2023</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-B" title="B"></span><span>Orzhov</span></span><span class="ml-deck"><span class="ml-pip ml-pip-B" title="B"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Rakdos</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">The Ring tempts you</span><span class="ml-tag">Amass Orcs</span><span class="ml-tag">Food</span><span class="ml-tag">Scry</span><span class="ml-tag">Legendary matters</span></p></div>
<div><h3>Best decks</h3><p>The three Mardu pairs had the highest early 17lands win rates (MTGRocks). Pro player Martin Juza favoured black for its good common removal.</p></div>
<div><h3>Reception</h3><p>A lower-powered format that rewards cohesive drafting and solid play. Juza found that &#39;almost nothing feels unbeatable&#39; and that &#39;every color combination felt fine&#39;.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://mtgrocks.com/mardu-colors-are-dominating-early-lord-of-the-rings-limited/" rel="noopener">MTGRocks: Mardu dominating LTR</a> · <a href="https://ultimateguard.com/en/blog/guide-mtg-lord-of-the-rings-tales-of-middle-earth-limited-draft-sealed-martin-juza" rel="noopener">Ultimate Guard: Martin Juza&#39;s LTR guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-mom" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">March of the Machine</div><div class="ml-date">MOM · Apr 2023</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius (best pair)</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-ex">Excellent</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Battles (siege)</span><span class="ml-tag">Incubate</span><span class="ml-tag">Backup</span><span class="ml-tag">Transforming cards</span></p></div>
<div><h3>Best decks</h3><p>Azorius was comfortably the best pair, and almost every three-colour combination won less than 50% of games (CoolStuffInc).</p></div>
<div><h3>Reception</h3><p>Draftsim ranks it among the best draft formats ever: &#39;pure fun to play&#39;, fairly well balanced, with good removal and battles that played well. A TheGamer writer says it is a format they often find themselves returning to.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://www.coolstuffinc.com/a/michaellongsmith-seo-07012025-the-best-sets-to-draft-azorius" rel="noopener">CoolStuffInc: best sets for Azorius</a> · <a href="https://draftsim.com/mtg-best-draft-set/" rel="noopener">Draftsim: best draft formats</a> · <a href="https://www.thegamer.com/magic-the-gatherings-2023-sets-ranked/" rel="noopener">TheGamer: 2023 sets ranked</a></p></div>
</div>
</details>
<details class="ml-set" id="set-one" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">Phyrexia: All Will Be One</div><div class="ml-date">ONE · Feb 2023</div></div>
<div class="ml-size">Full<small>10 archetypes</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-G" title="G"></span><span>Gruul oil aggro</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros equipment aggro</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-poor">Poor</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Toxic / poison</span><span class="ml-tag">Corrupted</span><span class="ml-tag">Oil counters</span><span class="ml-tag">For Mirrodin!</span><span class="ml-tag">Proliferate</span></p></div>
<div><h3>Best decks</h3><p>Gruul and Boros aggro dominated the early meta, making it the fastest Arena set up to that point (StarCityGames). Gruul won the most on Arena, but MTG Arena Zone&#39;s data writer rates white &#39;objectively&#39; the best colour once you account for how overdrafted it was.</p></div>
<div><h3>Reception</h3><p>&#39;One of the most controversial sets in recent memory&#39; for Limited (MTGDecks); StarCityGames: controversial, depending on whom you ask.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://articles.starcitygames.com/magic-the-gathering/ickys-phyrexia-all-will-be-one-draft-guide/" rel="noopener">StarCityGames: Icky&#39;s ONE guide</a> · <a href="https://mtgdecks.net/limited/phyrexia-limited-draft-guide-119" rel="noopener">MTGDecks: ONE guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-dmr" data-year="2023" data-size="Full">
<summary>
<div><div class="ml-name">Dominaria Remastered</div><div class="ml-date">DMR · Jan 2023</div></div>
<div class="ml-size">Full<small>Remaster from 27–28 sets</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span>Blue-based decks</span></span><span class="ml-deck"><span class="ml-pip ml-pip-U" title="U"></span><span class="ml-pip ml-pip-R" title="R"></span><span>Izzet storm</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-mix">Mixed</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Storm (UR)</span><span class="ml-tag">Threshold (GW)</span><span class="ml-tag">Kicker</span><span class="ml-tag">Cycling lands</span><span class="ml-tag">Blink (WU)</span></p></div>
<div><h3>Best decks</h3><p>Blue looked overpowered (Draftsim). Very little mana fixing pushes &#39;one-and-a-half colour&#39; decks (Card Kingdom).</p></div>
<div><h3>Reception</h3><p>Mixed. The set is nostalgic, but fixing is scarce and the colours are imbalanced. Draftsim calls it &#39;awkwardly balanced&#39;, with many weak rares.</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://draftsim.com/mtg-dmr-draft-guide/" rel="noopener">Draftsim: DMR draft guide</a> · <a href="https://blog.cardkingdom.com/dominaria-remastered-draft-guide/" rel="noopener">Card Kingdom: DMR draft guide</a></p></div>
</div>
</details>
<details class="ml-set" id="set-bro" data-year="2022" data-size="Full">
<summary>
<div><div class="ml-name">The Brothers&#39; War</div><div class="ml-date">BRO · Nov 2022</div></div>
<div class="ml-size">Full<small>10 archetypes + retro artifacts</small></div>
<div class="ml-best"><span class="ml-deck"><span class="ml-pip ml-pip-W" title="W"></span><span class="ml-pip ml-pip-U" title="U"></span><span>Azorius soldiers</span></span><span class="ml-deck"><span class="ml-pip ml-pip-R" title="R"></span><span class="ml-pip ml-pip-W" title="W"></span><span>Boros unearth aggro</span></span></div>
<div class="ml-vcell"><span class="ml-verdict ml-v-good">Good</span></div>
</summary>
<div class="ml-body">
<div><h3>Mechanics</h3><p><span class="ml-tag">Prototype</span><span class="ml-tag">Unearth</span><span class="ml-tag">Powerstones</span><span class="ml-tag">Meld</span></p></div>
<div><h3>Best decks</h3><p>Reasonably balanced with a high format speed; Azorius and Boros front-runners, Simic the weak pair (StarCityGames).</p></div>
<div><h3>Reception</h3><p>&#39;A fun, diverse format, with tons of fun interactions&#39; (StarCityGames).</p></div>
<div class="ml-full ml-src"><h3>Sources</h3><p><a href="https://articles.starcitygames.com/magic-the-gathering/your-insider-drafting-guide-to-the-brothers-war/" rel="noopener">StarCityGames: BRO insider guide</a> · <a href="https://draftsim.com/mtg-bro-draft-guide/" rel="noopener">Draftsim: BRO draft guide</a></p></div>
</div>
</details>
</section>
</div>
<script>
(function () {
  var root = document.querySelector(".mtg-ledger");
  if (!root) return;
  var controls = root.querySelector(".ml-controls");
  var sets = Array.prototype.slice.call(root.querySelectorAll(".ml-set"));
  var toggle = root.querySelector(".ml-toggle");
  var filters = { year: "all", size: "all" };
  controls.hidden = false;
  function apply() {
    sets.forEach(function (el) {
      var okYear = filters.year === "all" || el.dataset.year === filters.year;
      var okSize = filters.size === "all" || el.dataset.size === filters.size;
      el.hidden = !(okYear && okSize);
    });
    sync();
  }
  function visible() { return sets.filter(function (el) { return !el.hidden; }); }
  function sync() {
    var v = visible();
    var allOpen = v.length > 0 && v.every(function (el) { return el.open; });
    toggle.textContent = allOpen ? "Collapse all" : "Expand all";
    toggle.setAttribute("aria-pressed", allOpen ? "true" : "false");
  }
  root.querySelectorAll(".ml-chips").forEach(function (group) {
    group.addEventListener("click", function (e) {
      var b = e.target.closest("button");
      if (!b) return;
      filters[group.dataset.filter] = b.dataset.v;
      group.querySelectorAll("button").forEach(function (x) { x.setAttribute("aria-pressed", x === b ? "true" : "false"); });
      apply();
    });
  });
  toggle.addEventListener("click", function () {
    var v = visible();
    var open = !v.every(function (el) { return el.open; });
    v.forEach(function (el) { el.open = open; });
    sync();
  });
  sets.forEach(function (el) { el.addEventListener("toggle", sync); });
  if (location.hash) {
    var target = document.getElementById(location.hash.slice(1));
    if (target && target.classList.contains("ml-set")) target.open = true;
  }
  sync();
})();
</script>
</div>
