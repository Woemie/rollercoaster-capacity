<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#087f6b">
<title>Rollercoaster Capacity Tracker 3.3</title>

<style>
:root {
  font-family: system-ui, sans-serif;
  color: #172334;
  background: #ffffff;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 15px;
}

#rc33 {
  max-width: 640px;
  margin: auto;
}

.card {
  background: #edf2f7;
  border-radius: 14px;
  padding: 14px;
  margin: 10px 0;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

label {
  display: block;
  font-weight: 650;
  margin: 8px 0 5px;
}

input {
  width: 100%;
  padding: 11px;
  border: 1px solid #94a3b8;
  border-radius: 8px;
  background: white;
  color: inherit;
}

button {
  width: 100%;
  border: 0;
  border-radius: 12px;
  padding: 15px;
  color: white;
  font-weight: 750;
  cursor: pointer;
  margin: 5px 0;
}

button:disabled {
  opacity: .4;
  cursor: not-allowed;
}

button:focus-visible,
input:focus-visible {
  outline: 3px solid #eab308;
  outline-offset: 2px;
}

.metric {
  text-align: center;
}

.value {
  font-size: clamp(25px, 6vw, 40px);
  font-weight: 800;
}

.muted {
  font-size: 12px;
  opacity: .8;
}

svg {
  display: block;
  width: 100%;
  height: auto;
}

.hidden {
  display: none !important;
}

.status {
  min-height: 20px;
  font-size: 13px;
}

h2 {
  font-size: 21px;
  font-weight: 800;
}

@media (prefers-color-scheme: dark) {
  :root {
    color: #e8eef7;
    background: #142033;
  }

  .card {
    background: #243247;
  }

  input {
    background: #142033;
  }
}
</style>
</head>

<body>

<div id="rc33">

<h2>🎢 Capaciteitsmeter 3.3</h2>

<!-- INSTELLINGEN VOOR DE METING -->

<section id="r33setup">

  <div class="card">

    <label for="r33name">Naam achtbaan</label>
    <input id="r33name" value="Kondaa">

    <div class="grid">

      <div>
        <label for="r33seats">
          Zitplaatsen per trein
        </label>

        <input
          id="r33seats"
          type="number"
          min="1"
          max="500"
          value="24">
      </div>

      <div>
        <label for="r33load">
          Bezetting (%)
        </label>

        <input
          id="r33load"
          type="number"
          min="0"
          max="100"
          value="100">
      </div>

    </div>

  </div>

  <button
    type="button"
    id="r33first"
    style="background:#087f6b;min-height:85px;font-size:20px">

    🟢 EERSTE VERTREK
    <br>
    <small>Start meting</small>

  </button>

</section>


<!-- SCHERM TIJDENS DE METING -->

<section id="r33running" class="hidden">

  <div
    class="card"
    style="display:flex;justify-content:space-between;align-items:center;gap:10px">

    <strong id="r33title"></strong>

    <span id="r33clock">00:00</span>

  </div>


  <!-- CAPACITEITSCIJFERS -->

  <div class="grid">

    <div class="card metric">

      <div class="muted">
        🟢 Gemeten capaciteit
      </div>

      <div
        id="r33measured"
        class="value"
        style="color:#0c9778">
        –
      </div>

      <div class="muted">
        personen/uur
      </div>

    </div>

    <div class="card metric">

      <div class="muted">
        🔵 Live capaciteit
      </div>

      <div
        id="r33live"
        class="value"
        style="color:#3488ed">
        –
      </div>

      <div class="muted">
        personen/uur
      </div>

    </div>

  </div>


  <!-- LIVE GRAFIEK -->

  <div class="card">

    <strong>
      📈 Capaciteit doorheen de tijd
    </strong>

    <p class="muted">
      🟢 Gemeten · 🔵 Live · 🟠 Laatste 10 minuten
    </p>

    <svg
      viewBox="0 0 340 205"
      role="img"
      aria-label="Capaciteitsgrafiek met drie lijnen">

      <g id="r33grid"></g>

      <path
        id="r33green"
        stroke="#0c9778"
        stroke-width="2.5"
        fill="none"/>

      <path
        id="r33blue"
        stroke="#3488ed"
        stroke-width="2.5"
        fill="none"/>

      <path
        id="r33orange"
        stroke="#d97706"
        stroke-width="2.5"
        fill="none"/>

    </svg>

    <div id="r33graphnote" class="muted">
      De grafiek wordt iedere seconde bijgewerkt.
    </div>

  </div>


  <!-- DISPATCHKNOPPEN -->

  <button
    type="button"
    id="r33dispatch"
    style="background:#1559b6;min-height:105px;font-size:24px">

    🚂 DISPATCH
    <br>
    <small style="font-size:12px">
      Volgend vertrek
    </small>

  </button>

  <button
    type="button"
    id="r33last"
    style="background:#b65a0a;min-height:70px">

    🏁 LAATSTE VERTREK
    <br>
    <small>
      Registreer en beëindig
    </small>

  </button>


  <!-- STATISTIEKEN -->

  <div class="grid">

    <div class="card metric">

      <div class="muted">
        Vertrekken
      </div>

      <strong
        id="r33count"
        style="font-size:25px">
        0
      </strong>

    </div>

    <div class="card metric">

      <div class="muted">
        Gemiddelde dispatchtijd
      </div>

      <strong
        id="r33avg"
        style="font-size:25px">
        –
      </strong>

      <div class="muted">
        seconden
      </div>

    </div>

    <div class="card metric">

      <div class="muted">
        👥 Getelde passagiers*
      </div>

      <strong
        id="r33pax"
        style="font-size:25px">
        0
      </strong>

    </div>

  </div>


  <!-- EXTRA KNOPPEN -->

  <div class="grid">

    <button
      type="button"
      id="r33undo"
      style="background:#64748b">

      ↶ Dispatch wissen

    </button>

    <button
      type="button"
      id="r33reset"
      style="background:#475569">

      ↻ Nieuwe meting

    </button>

  </div>

  <p class="muted">
    * Geschat op basis van zitplaatsen en bezetting,
    exclusief het eerste vertrek.
  </p>

</section>

<p
  id="r33status"
  class="status"
  aria-live="polite">

  Klaar voor het eerste vertrek.

</p>

</div>


<!-- JAVASCRIPT -->

<script>
(() => {

  const root = document.getElementById('rc33');

  const e = id =>
    root.querySelector('#r33' + id);

  let times = [];
  let finished = false;
  let samples = [];
  let lastSample = -1;
  let settings = null;

  const fmt = n =>
    Math.round(n).toLocaleString('nl-BE');


  // INSTELLINGEN

  function getSettings() {

    const s = Number(e('seats').value);
    const l = Number(e('load').value);

    if (
      !e('seats').value.trim() ||
      !e('load').value.trim() ||
      !Number.isInteger(s) ||
      s < 1 ||
      s > 500 ||
      !Number.isFinite(l) ||
      l < 0 ||
      l > 100
    ) {
      return null;
    }

    return {
      name: e('name').value.trim() || 'Achtbaan',
      p: s * l / 100
    };

  }


  // CAPACITEIT BEREKENEN

  function state(now, departures = times) {

    const n = departures.length;
    const p = settings.p;

    const span = n > 1
      ? (departures[n - 1] - departures[0]) / 1000
      : 0;

    const elapsed = n
      ? (now - departures[0]) / 1000
      : 0;

    const measured = span > 0
      ? (n - 1) * p * 3600 / span
      : null;

    const live = elapsed > 0
      ? (n - 1) * p * 3600 / elapsed
      : null;


    // CAPACITEIT LAATSTE 10 MINUTEN

    let rolling = null;

    if (n && elapsed > 0) {

      const start = Math.max(
        departures[0],
        now - 600000
      );

      const duration = (now - start) / 1000;

      if (duration > 0) {

        const count = departures
          .slice(1)
          .filter(t => t > start && t <= now)
          .length;

        rolling = count * p * 3600 / duration;

      }

    }

    return {
      n,
      span,
      elapsed,
      measured,
      live,
      rolling
    };

  }


  // GRAFIEKPUNT OPSLAAN

  function record(now) {

    if (!times.length) return;

    const s = state(now);
    const t = s.elapsed;

    if (
      samples.length &&
      Math.abs(
        samples[samples.length - 1].t - t
      ) < 0.0001
    ) {
      samples.pop();
    }

    samples.push({
      t,
      m: s.measured,
      l: s.live,
      r: s.rolling
    });

    if (samples.length > 3000) {

      samples = samples.filter(
        (_, i) =>
          i % 2 === 0 ||
          i === samples.length - 1
      );

    }

  }


  // GRAFIEK HERBEREKENEN NA DISPATCH WISSEN

  function rebuild() {

    const first = times[0];
    const end = Date.now();

    const points = [
      ...new Set([
        ...samples.map(s => first + s.t * 1000),
        ...times,
        end
      ])
    ]
      .filter(t => t >= first && t <= end)
      .sort((a, b) => a - b);

    samples = [];

    for (const t of points) {

      const known = times.filter(x => x <= t);
      const s = state(t, known);

      samples.push({
        t: s.elapsed,
        m: s.measured,
        l: s.live,
        r: s.rolling
      });

    }

    if (samples.length > 3000) {

      samples = samples.filter(
        (_, i) =>
          i % 2 === 0 ||
          i === samples.length - 1
      );

    }

  }


  // GRAFIEK TEKENEN

  function draw() {

    const grid = e('grid');

    grid.replaceChildren();

    ['green', 'blue', 'orange'].forEach(k => {
      e(k).setAttribute('d', '');
    });

    if (!samples.length) return;

    const maxT = Math.max(
      60,
      samples[samples.length - 1].t
    );

    const maxY = Math.max(
      100,
      ...samples.flatMap(s => [
        s.m || 0,
        s.l || 0,
        s.r || 0
      ])
    ) * 1.15;

    const ns = 'http://www.w3.org/2000/svg';


    // HORIZONTALE LIJNEN

    for (let i = 0; i <= 4; i++) {

      const y = 12 + i * 39;

      const line = document.createElementNS(
        ns,
        'line'
      );

      const lineAttributes = {
        x1: 44,
        x2: 332,
        y1: y,
        y2: y,
        stroke: 'currentColor',
        opacity: .15
      };

      for (const [k, v] of Object.entries(lineAttributes)) {
        line.setAttribute(k, v);
      }

      grid.appendChild(line);


      // CAPACITEITSWAARDEN

      const txt = document.createElementNS(
        ns,
        'text'
      );

      const textAttributes = {
        x: 39,
        y: y + 4,
        'text-anchor': 'end',
        fill: 'currentColor',
        'font-size': 10
      };

      for (const [k, v] of Object.entries(textAttributes)) {
        txt.setAttribute(k, v);
      }

      txt.textContent = fmt(
        maxY * (1 - i / 4)
      );

      grid.appendChild(txt);

    }


    // TIJD OP HORIZONTALE AS

    const tx = document.createElementNS(
      ns,
      'text'
    );

    const timeAttributes = {
      x: 332,
      y: 195,
      'text-anchor': 'end',
      fill: 'currentColor',
      'font-size': 10
    };

    for (const [k, v] of Object.entries(timeAttributes)) {
      tx.setAttribute(k, v);
    }

    tx.textContent =
      (maxT / 60)
        .toFixed(1)
        .replace('.', ',') + ' min';

    grid.appendChild(tx);


    // DRIE GRAFIEKLIJNEN

    for (const [id, key] of [
      ['green', 'm'],
      ['blue', 'l'],
      ['orange', 'r']
    ]) {

      let d = '';
      let active = false;

      for (const s of samples) {

        if (s[key] === null) {
          active = false;
          continue;
        }

        const x = 44 + 288 * s.t / maxT;

        const y =
          168 - 156 * s[key] / maxY;

        d += (
          active ? ' L' : ' M'
        ) +
          x.toFixed(2) +
          ' ' +
          y.toFixed(2);

        active = true;

      }

      e(id).setAttribute('d', d);

    }

  }


  // SCHERM BIJWERKEN

  function render(now = Date.now()) {

    const n = times.length;

    e('setup').classList.toggle(
      'hidden',
      n > 0
    );

    e('running').classList.toggle(
      'hidden',
      n === 0
    );

    if (!n) {

      e('status').textContent =
        'Klaar voor het eerste vertrek.';

      return;

    }

    const s = state(
      finished ? times[n - 1] : now
    );

    const sec = Math.max(
      0,
      Math.floor(s.elapsed)
    );

    e('title').textContent =
      '🎢 ' + settings.name;

    e('measured').textContent =
      s.measured === null
        ? '–'
        : fmt(s.measured);

    e('live').textContent =
      s.live === null
        ? '–'
        : fmt(s.live);


    // VERSTREKEN TIJD

    e('clock').textContent =
      String(
        Math.floor(sec / 60)
      ).padStart(2, '0') +
      ':' +
      String(
        sec % 60
      ).padStart(2, '0');


    // STATISTIEKEN

    e('count').textContent = n;

    e('pax').textContent = fmt(
      Math.max(0, n - 1) * settings.p
    );

    e('avg').textContent =
      s.span > 0
        ? (
            s.span / (n - 1)
          )
            .toFixed(1)
            .replace('.', ',')
        : '–';


    // KNOPPEN

    e('dispatch').disabled = finished;
    e('last').disabled = finished;

    e('undo').disabled =
      finished || n < 2;


    // STATUS

    e('status').textContent = finished
      ? 'Meting afgerond. Druk op Nieuwe meting om opnieuw te beginnen.'
      : 'Meting loopt. Druk bij elk vertrek op Dispatch.';

    e('graphnote').textContent = finished
      ? 'Definitieve grafiek van deze meting.'
      : 'De grafiek wordt iedere seconde bijgewerkt.';

    draw();

  }


  // VERTREK TOEVOEGEN

  function add(last) {

    const now = Date.now();

    if (
      times.length &&
      now <= times[times.length - 1]
    ) {
      return;
    }

    times.push(now);

    if (last) {
      finished = true;
    }

    record(now);
    render(now);

  }


  // EERSTE VERTREK

  e('first').addEventListener('click', () => {

    const s = getSettings();

    if (!s) {

      e('status').textContent =
        'Controleer zitplaatsen (1–500) en bezetting (0–100%).';

      return;

    }

    settings = s;
    add(false);

  });


  // DISPATCH

  e('dispatch').addEventListener('click', () => {

    if (times.length && !finished) {
      add(false);
    }

  });


  // LAATSTE VERTREK

  e('last').addEventListener('click', () => {

    if (times.length && !finished) {
      add(true);
    }

  });


  // DISPATCH WISSEN

  e('undo').addEventListener('click', () => {

    if (
      times.length > 1 &&
      !finished
    ) {

      times.pop();

      rebuild();

      lastSample = Math.floor(
        (Date.now() - times[0]) / 1000
      );

      render();

    }

  });


  // NIEUWE METING

  e('reset').addEventListener('click', () => {

    times = [];
    finished = false;
    samples = [];
    lastSample = -1;
    settings = null;

    render();

  });


  // LIVE UPDATE IEDERE SECONDE

  setInterval(() => {

    if (
      times.length &&
      !finished
    ) {

      const now = Date.now();

      const sec = Math.floor(
        (now - times[0]) / 1000
      );

      if (sec !== lastSample) {

        lastSample = sec;
        record(now);

      }

      render(now);

    }

  }, 1000);


  // INITIALISEREN

  render();

})();
</script>

</body>
</html>
