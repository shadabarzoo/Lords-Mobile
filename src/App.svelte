
<script lang="ts">
  import { onMount } from 'svelte';

  type Entry = {
    id: number;
    date: string;
    before: number;
    after: number;
    attacker: number;
    estimate: number;
    reinforcements: number;
  };

  // Cartograph-style estimate: attacking troops / reinforcement-attributed kills * known reinforcement troops.
  const HISTORY_KEY = 'march-intel-history-v3';

  let killsBefore = $state('1000000');
  let killsAfter = $state('1009956');
  let attackingArmy = $state('10K');
  let reinforcementCount = $state('');

  let history = $state<Entry[]>([]);
  let error = $state('');
  let copied = $state(false);
  let calculated = $state(false);

  const number = (value: string | number | undefined | null): number => {
    if (value === undefined || value === null || value === '') return NaN;
    if (typeof value === 'number') return Number.isFinite(value) ? value : NaN;
    const cleaned = value.trim().replace(/,/g, '').toUpperCase();
    const match = cleaned.match(/^(\d+(?:\.\d*)?|\.\d+)\s*([KMB])?$/);
    if (!match) return NaN;
    const amount = Number(match[1]);
    const suffix = match[2];
    const multiplier =
      suffix === 'B' ? 1_000_000_000 :
      suffix === 'M' ? 1_000_000 :
      suffix === 'K' ? 1_000 : 1;
    return amount * multiplier;
  };

  const fmt = (value: number): string =>
    Number.isFinite(value) ? Math.round(value).toLocaleString('en-US') : '—';

  const fmtShort = (value: number): string => {
    if (!Number.isFinite(value)) return '—';
    if (value >= 1_000_000_000) return `${(value / 1_000_000_000).toFixed(2)}B`;
    if (value >= 1_000_000) return `${(value / 1_000_000).toFixed(2)}M`;
    if (value >= 1_000) return `${(value / 1_000).toFixed(1)}K`;
    return Math.round(value).toString();
  };

  const before = $derived(number(killsBefore));
  const after = $derived(number(killsAfter));
  const attack = $derived(number(attackingArmy));
  const delta = $derived(after - before);
  const reinforcements = $derived(number(reinforcementCount));

  const valid = $derived(
    Number.isFinite(before) && before >= 0 &&
    Number.isFinite(after) && after > before &&
    Number.isFinite(attack) && attack > 0 &&
    Number.isFinite(reinforcements) && reinforcements > 0 &&
    Number.isFinite(attack - delta) && (attack - delta) > 0
  );

  // Implements the formula in the friend's workbook exactly.
  const reinforcementKillCredit = $derived(attack - delta);
  const totalEstimate = $derived(valid && reinforcementKillCredit > 0 ? (attack / reinforcementKillCredit) * reinforcements : 0);

  // Rough range: the leftover gap (attack - kills) is tiny when the army is wiped out, so allow about +/-30% on it.
  const lowEstimate = $derived(valid ? (attack / (reinforcementKillCredit * 1.3)) * reinforcements : 0);
  const highEstimate = $derived(valid ? (attack / (reinforcementKillCredit * 0.7)) * reinforcements : 0);

  function calculate() {
    error = '';
    copied = false;
    calculated = false;

    if (!Number.isFinite(before) || before < 0) {
      error = 'Enter a valid kills-before value.';
      return;
    }
    if (!Number.isFinite(after) || after <= before) {
      error = 'Kills after the attack must be greater than kills before.';
      return;
    }
    if (!Number.isFinite(attack) || attack <= 0) {
      error = 'Enter a valid attacking army size.';
      return;
    }
    if (!Number.isFinite(reinforcements) || reinforcements <= 0) {
      error = 'Enter the known allied reinforcement troop count.';
      return;
    }

    if (attack - delta <= 0) {
      error = 'Kill increase must be lower than your attacking march size for this estimate.';
      return;
    }

    calculated = true;
    const entry: Entry = {
      id: Date.now(),
      date: new Date().toLocaleString(),
      before,
      after,
      attacker: attack,
      estimate: totalEstimate,
      reinforcements
    };
    history = [entry, ...history].slice(0, 30);
    saveHistory();
  }

  function resetArmy() {
    killsBefore = '1000000';
    killsAfter = '1009956';
    attackingArmy = '10K';
    reinforcementCount = '';
    error = '';
    copied = false;
    calculated = false;
  }

  async function copyResult() {
    if (!valid || !calculated) return;
    const summary = [
      'MARCH INTEL - BY WRTYFIGHTER',
      `Kills before: ${fmt(before)}`,
      `Kills after: ${fmt(after)}`,
      `Kill difference: ${fmt(delta)}`,
      `Attacking army: ${fmt(attack)}`,
      `Known allied reinforcements: ${fmt(reinforcements)}`,
      `Kills attributed to reinforcements (estimated): ${fmt(reinforcementKillCredit)}`,
      `Estimated enemy army: ${fmt(totalEstimate)}`,
      'Formula: (attacking troops ÷ (attacking troops − target kill increase)) × known allied reinforcements.'
    ].join('\n');

    try {
      await navigator.clipboard.writeText(summary);
      copied = true;
    } catch {
      error = 'Unable to copy. Please copy the result manually.';
    }
  }

  function saveHistory() {
    try {
      localStorage.setItem(HISTORY_KEY, JSON.stringify(history));
    } catch {
      error = 'Unable to save history in this browser.';
    }
  }

  function clearHistory() {
    history = [];
    saveHistory();
  }

  function loadHistory() {
    try {
      const saved = localStorage.getItem(HISTORY_KEY);
      if (!saved) return;
      const parsed = JSON.parse(saved);
      if (Array.isArray(parsed)) {
        history = parsed
          .filter((item) =>
            Number.isFinite(Number(item.before)) &&
            Number.isFinite(Number(item.after)) &&
            Number.isFinite(Number(item.attacker)) &&
            Number.isFinite(Number(item.estimate))
          )
          .map((item) => ({
            id: Number(item.id) || Date.now(),
            date: String(item.date ?? ''),
            before: Number(item.before),
            after: Number(item.after),
            attacker: Number(item.attacker),
            estimate: Number(item.estimate),
            reinforcements: Number(item.reinforcements) || 0
          }));
      }
    } catch {
      history = [];
    }
  }

  onMount(loadHistory);
</script>

<svelte:head>
  <title>March Intel by WrtyFighter | Lords Mobile</title>
  <meta
    name="description"
    content="March Intel by WrtyFighter - Lords Mobile army size estimation tool."
  />
</svelte:head>

<div class="app">
  <header class="topbar">
    <div class="brand">
      <div class="brand-mark">WF</div>
      <div>
        <div class="brand-name">MARCH INTEL</div>
        <div class="brand-author">BY WRTYFIGHTER</div>
      </div>
    </div>

    <div class="ad-rate">
      <span class="ad-dot"></span>
      GUILD ADS · $1/MONTH
    </div>
  </header>


<!-- TOP GUILD ADVERTISEMENT -->
<section class="top-guild-ad">
  <div class="ad-top-label">
    <span>GUILD SPOTLIGHT</span>
    <span class="sponsored-tag">SPONSORED</span>
  </div>

  <div class="ad-content">
    <div class="ad-emblem">⚔</div>

    <div class="ad-info">
      <h2>[LdS] Titties Are The Best</h2>
      <p>
        We provide RSS for healing and guide players if they have any confusion
      </p>
      <div class="ad-details">
        <span>Guild Tag: Respect * Teamwork * Loyalty</span>
        <span>Recruitment: Open</span>
      </div>
    </div>
  </div>

  <div class="ad-footer">
    <span>Want your guild featured here?</span>
    <strong>Advertise for $1 / month</strong>
    <small>Contact WrtyFighter to book your advertisement.</small>
  </div>
</section>


  <main>
    <!--<section class="hero">
      <div class="eyebrow">LORDS MOBILE / BATTLE INTELLIGENCE</div>
      <h1>Know the numbers.<br /><span>Plan your march.</span></h1>
      <p>
        Estimate hidden army size using the same calculation as your friend's Excel sheet. A known reinforcement troop count is required.
      </p>
    </section>-->

    <section class="calculator card">
      <div class="section-heading">
        <div>
          <div class="section-label">ARMY ESTIMATOR</div>
          <h2>Battle information</h2>
        </div>
        <span class="step-tag">01 / INPUT</span>
      </div>

      <div class="fields">
        <label>
          <span>Kills before attack</span>
          <input bind:value={killsBefore} placeholder="Example: 1M" />
        </label>

        <label>
          <span>Kills after attack</span>
          <input bind:value={killsAfter} placeholder="Example: 1.01M" />
        </label>

        <label>
          <span>Your attacking army</span>
          <input bind:value={attackingArmy} placeholder="Example: 10K" />
        </label>
      </div>

      <div class="reinforcement-panel">
        <div class="reinforcement-header">
          <div>
            <div class="section-label">REQUIRED REFERENCE</div>
            <h3>Known reinforcement troops</h3>
            <p>Enter the known number of allied troops reinforcing the target.</p>
          </div>
        </div>

        <div class="reinforcement-input">
          <label>
            <span>Known reinforcement count</span>
            <input bind:value={reinforcementCount} placeholder="Example: 200K" />
          </label>
        </div>

        <div class="info-message">
          Formula: (attacking troops ÷ estimated reinforcement kill credit) × known allied reinforcements. Reinforcement kill credit = attacking troops − target kill increase.
        </div>
      </div>

      {#if error}
        <div class="error-message">{error}</div>
      {/if}

      <div class="actions">
        <button class="primary-button" onclick={calculate}>
          CALCULATE ARMY SIZE
        </button>
        <button class="reset-button" onclick={resetArmy}>
          RESET
        </button>
      </div>
    </section>

    <section class="result-card card">
      <div class="section-heading">
        <div>
          <div class="section-label">ESTIMATION RESULT</div>
          <h2>Estimated enemy army</h2>
        </div>
        <span class="result-indicator">LIVE</span>
      </div>

      {#if valid && calculated}
        <div class="estimate-number">{fmtShort(totalEstimate)}</div>
        <div class="estimate-exact">{fmt(totalEstimate)} total defending troops</div>
        <div class="range">
          <div><span>LOW</span><strong>{fmtShort(lowEstimate)}</strong></div>
          <div class="range-divider"></div>
          <div><span>BEST ESTIMATE</span><strong>{fmtShort(totalEstimate)}</strong></div>
          <div class="range-divider"></div>
          <div><span>HIGH</span><strong>{fmtShort(highEstimate)}</strong></div>
        </div>
        <div class="method-note">
          <strong>Known reinforcement reference:</strong> {fmt(reinforcements)} troops
        </div>
        <div class="metrics">
          <div><span>KILL INCREASE</span><strong>{fmt(delta)}</strong></div>
          <div><span>REINF. KILL CREDIT</span><strong>{fmt(reinforcementKillCredit)}</strong></div>
          <div><span>YOUR ATTACK</span><strong>{fmt(attack)}</strong></div>
          <div><span>KNOWN REINFORCEMENTS</span><strong>{fmt(reinforcements)}</strong></div>
        </div>
        <button class="copy-button" onclick={copyResult}>
          {copied ? 'COPIED!' : 'COPY RESULT'}
        </button>
      {:else}
        <div class="empty-result">
          <div class="empty-icon">⌁</div>
          <h3>Waiting for battle data</h3>
          <p>Enter the battle values and select Calculate Army Size to see the estimate.</p>
        </div>
      {/if}
      <p class="disclaimer">
        Estimate uses reinforcement-attributed kills = attacking march − target kill increase, then scales the known allied reinforcement count by attacking march ÷ reinforcement-attributed kills. It assumes the kill split is proportional to troop counts; troop tier, composition, and battle modifiers can affect accuracy. The low and high values allow about 30% error on the leftover gap, because small kill changes swing the result a lot.
      </p>
    </section>

    <section class="history-section card">
      <div class="section-heading">
        <div>
          <div class="section-label">PREVIOUS CALCULATIONS</div>
          <h2>Battle history</h2>
        </div>
        {#if history.length > 0}
          <button class="clear-button" onclick={clearHistory}>CLEAR ALL</button>
        {/if}
      </div>

      {#if history.length > 0}
        <div class="history-list">
          {#each history as entry (entry.id)}
            <div class="history-item">
              <div>
                <strong>{fmtShort(entry.estimate)}</strong>
                <span>Estimated enemy army</span>
              </div>
              <div class="history-details">
                <span>Kill increase: {fmt(entry.after - entry.before)}</span>
                <span>Attack: {fmt(entry.attacker)}</span>
                <span>{entry.reinforcements > 0 ? `Reinforcements: ${fmt(entry.reinforcements)}` : 'No reinforcements added'}</span>
                <small>{entry.date}</small>
              </div>
            </div>
          {/each}
        </div>
      {:else}
        <div class="history-empty">Your calculations will appear here.</div>
      {/if}
    </section>
  </main>

  <footer>
    <div class="footer-brand">MARCH INTEL <span>BY WRTYFIGHTER</span></div>
    <p>Fan-made Lords Mobile utility. Not affiliated with IGG.</p>
    <p>Your calculation history stays in your browser.</p>
  </footer>
</div>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(body) {
    margin: 0;
    background: #080d18;
    color: #edf0f7;
    font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  }

  :global(button), :global(input) {
    font: inherit;
  }

  .app {
    min-height: 100vh;
    background:
      radial-gradient(ellipse at 50% -15%, rgba(197, 151, 65, .13), transparent 48%),
      #080d18;
  }

  .topbar {
    max-width: 1050px;
    margin: auto;
    padding: 24px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid #20293a;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .brand-mark {
    width: 43px;
    height: 43px;
    display: grid;
    place-items: center;
    border: 1px solid #c49a4a;
    border-radius: 12px;
    color: #e8c477;
    font-weight: 900;
    letter-spacing: -1px;
  }

  .brand-name {
    font-weight: 900;
    letter-spacing: 2px;
    font-size: 15px;
  }

  .brand-author {
    color: #c49a4a;
    font-size: 9px;
    letter-spacing: 2px;
    margin-top: 4px;
    font-weight: 800;
  }

  main {
    width: min(760px, calc(100% - 32px));
    margin: auto;
    padding: 0 0 70px;
  }

  .hero {
    text-align: center;
    margin-bottom: 38px;
  }

  .eyebrow, .section-label {
    color: #c49a4a;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 2px;
  }

  h1 {
    font-size: clamp(35px, 7vw, 57px);
    line-height: 1.08;
    letter-spacing: -2px;
    margin: 18px 0;
  }

  h1 span {
    color: #d7ae61;
  }

  .hero p {
    color: #9ba7b9;
    line-height: 1.7;
    max-width: 560px;
    margin: auto;
    font-size: 14px;
  }

  .card {
    background: linear-gradient(145deg, #121b2b, #0e1624);
    border: 1px solid #263247;
    border-radius: 17px;
    padding: 25px;
    margin-bottom: 20px;
  }

  .section-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
    margin-bottom: 25px;
  }

  h2 {
    font-size: 20px;
    margin: 7px 0 0;
    letter-spacing: -.4px;
  }

  .step-tag, .result-indicator {
    color: #d6b36c;
    border: 1px solid #594a2e;
    border-radius: 6px;
    padding: 6px 9px;
    font-size: 9px;
    letter-spacing: 1px;
    white-space: nowrap;
  }

  .fields {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 17px;
  }

  .fields label:last-child {
    grid-column: 1 / -1;
  }

  label {
    display: flex;
    flex-direction: column;
    gap: 9px;
  }

  label > span {
    color: #aab5c5;
    font-size: 12px;
    font-weight: 600;
  }

  input:not([type="checkbox"]) {
    width: 100%;
    background: #09111e;
    color: #f4f5f8;
    border: 1px solid #303c50;
    border-radius: 9px;
    padding: 13px 14px;
    outline: none;
    transition: border-color .2s;
  }

  input:focus {
    border-color: #c49a4a;
  }

  input:disabled {
    opacity: .5;
  }

  .reinforcement-panel {
    margin-top: 25px;
    background: #0a1321;
    border: 1px solid #344052;
    border-radius: 12px;
    padding: 18px;
  }

  .reinforcement-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
  }

  h3 {
    margin: 7px 0;
    font-size: 16px;
  }

  .reinforcement-header p {
    color: #8997aa;
    font-size: 12px;
    line-height: 1.6;
    margin: 5px 0 0;
  }

  .reinforcement-input {
    margin-top: 18px;
  }

  .info-message {
    margin-top: 14px;
    padding: 12px;
    border-radius: 8px;
    background: rgba(197, 151, 65, .09);
    border: 1px solid rgba(197, 151, 65, .25);
    color: #c9b990;
    font-size: 11px;
    line-height: 1.6;
  }


  .actions {
    display: flex;
    gap: 10px;
    margin-top: 15px;
  }

  button {
    cursor: pointer;
  }

  .primary-button, .reset-button, .copy-button {
    border-radius: 9px;
    padding: 14px 18px;
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 1px;
  }

  .primary-button {
    flex: 1;
    background: linear-gradient(110deg, #d4b16a, #a87a31);
    border: 0;
    color: #17130c;
  }

  .primary-button:hover {
    filter: brightness(1.1);
  }

  .reset-button {
    background: #182335;
    border: 1px solid #354157;
    color: #c2ccda;
  }

  .error-message {
    background: #3b1c25;
    border: 1px solid #773542;
    color: #ffb4bd;
    padding: 12px;
    border-radius: 8px;
    margin-top: 15px;
    font-size: 12px;
  }

  .result-card {
    border-color: #5a482b;
    background: linear-gradient(145deg, #191f2c, #101725);
  }

  .estimate-number {
    font-size: clamp(48px, 11vw, 75px);
    font-weight: 900;
    letter-spacing: -3px;
    text-align: center;
    color: #e6c477;
    margin-top: 28px;
  }

  .estimate-exact {
    text-align: center;
    color: #aab5c5;
    font-size: 13px;
  }

  .range {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 35px;
    margin: 30px 0;
  }

  .range > div:not(.range-divider) {
    display: flex;
    flex-direction: column;
    gap: 7px;
    text-align: center;
  }

  .range span, .metrics span {
    font-size: 9px;
    color: #8290a3;
    letter-spacing: 1px;
  }

  .range strong {
    font-size: 18px;
  }

  .range-divider {
    width: 1px;
    height: 38px;
    background: #354052;
  }

  .method-note {
    background: #0a1321;
    border: 1px solid #303c50;
    padding: 12px;
    border-radius: 8px;
    color: #aab5c5;
    font-size: 11px;
    text-align: center;
  }

  .method-note strong {
    color: #e6c477;
  }

  .metrics {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin: 25px 0;
  }

  .metrics > div {
    background: #0b1422;
    border: 1px solid #273348;
    padding: 13px 9px;
    border-radius: 9px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    text-align: center;
    min-width: 0;
  }

  .metrics strong {
    font-size: 14px;
    overflow-wrap: anywhere;
  }

  .copy-button {
    width: 100%;
    background: #1c2a3e;
    color: #e4c578;
    border: 1px solid #5c4a2d;
  }

  .disclaimer {
    color: #8793a5;
    font-size: 10px;
    line-height: 1.7;
    text-align: center;
    margin: 20px 0 0;
  }

  .empty-result {
    text-align: center;
    padding: 30px 10px;
  }

  .empty-icon {
    font-size: 35px;
    color: #c49a4a;
  }

  .empty-result p, .history-empty {
    color: #8997aa;
    font-size: 12px;
    line-height: 1.6;
  }

  .history-section {
    margin-top: 20px;
  }

  .clear-button {
    background: transparent;
    color: #d38a8a;
    border: 1px solid #633c43;
    border-radius: 6px;
    padding: 7px 10px;
    font-size: 9px;
    font-weight: 800;
  }

  .history-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .history-item {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    padding: 14px;
    background: #0a1321;
    border: 1px solid #29364a;
    border-radius: 9px;
  }

  .history-item > div:first-child {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .history-item > div:first-child strong {
    color: #e6c477;
    font-size: 20px;
  }

  .history-item > div:first-child span,
  .history-details {
    color: #8795a8;
    font-size: 10px;
  }

  .history-details {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 5px;
    text-align: right;
  }

  .history-details small {
    color: #657286;
    margin-top: 4px;
  }

  footer {
    border-top: 1px solid #20293a;
    padding: 30px 15px;
    text-align: center;
  }

  .footer-brand {
    font-weight: 900;
    letter-spacing: 2px;
    font-size: 12px;
  }

  .footer-brand span {
    color: #c49a4a;
    font-size: 9px;
  }

  footer p {
    color: #69778a;
    font-size: 10px;
    margin: 9px 0 0;
  }


.ad-rate {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #e6c477;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 1px;
  white-space: nowrap;
}

.ad-dot {
  width: 7px;
  height: 7px;
  background: #c49a4a;
  border-radius: 50%;
}

.top-guild-ad {
  width: min(950px, calc(100% - 32px));
  margin: 25px auto 0;
  padding: 20px;
  background: linear-gradient(120deg, #1c2638, #111a29);
  border: 1px solid #8a6935;
  border-radius: 14px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, .2);
}

.ad-top-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #d6b36c;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 2px;
}

.sponsored-tag {
  background: rgba(197, 151, 65, .15);
  border: 1px solid #8a6935;
  padding: 5px 9px;
  border-radius: 5px;
  font-size: 9px;
}

.ad-content {
  display: flex;
  align-items: center;
  gap: 18px;
  margin: 22px 0;
}

.ad-emblem {
  width: 75px;
  height: 75px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  border-radius: 12px;
  background: #26344a;
  border: 1px solid #8a6935;
  color: #e6c477;
  font-size: 35px;
}

.ad-info h2 {
  color: #f0d18b;
  margin: 0 0 8px;
  font-size: 22px;
}

.ad-info p {
  color: #aab5c5;
  font-size: 12px;
  line-height: 1.6;
  margin: 0 0 10px;
}

.ad-details {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.ad-details span {
  color: #c5a968;
  font-size: 10px;
  background: #263247;
  padding: 5px 8px;
  border-radius: 5px;
}

.ad-footer {
  border-top: 1px solid #354157;
  padding-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.ad-footer span {
  color: #aab5c5;
  font-size: 11px;
}

.ad-footer strong {
  color: #e6c477;
  font-size: 14px;
}

.ad-footer small {
  color: #8290a3;
  font-size: 10px;
}

@media (max-width: 550px) {
  .top-guild-ad {
    padding: 15px;
    margin-top: 16px;
  }

  .ad-emblem {
    width: 55px;
    height: 55px;
    font-size: 26px;
  }

  .ad-content {
    gap: 12px;
  }

  .ad-info h2 {
    font-size: 18px;
  }
}
.calculator {
  margin-top: 40px;
}

  @media (max-width: 550px) {
    .topbar {
      padding: 17px;
    }

    main {
      padding-top: 38px;
    }

    .card {
      padding: 18px;
    }

    .fields {
      grid-template-columns: 1fr;
    }

    .fields label:last-child {
      grid-column: auto;
    }

    .range {
      gap: 18px;
    }

    .metrics {
      grid-template-columns: 1fr;
    }

    .actions {
      flex-direction: column;
    }

    .reset-button {
      padding: 13px;
    }

    .history-item {
      flex-direction: column;
    }

    .history-details {
      align-items: flex-start;
      text-align: left;
    }
  }
</style>
