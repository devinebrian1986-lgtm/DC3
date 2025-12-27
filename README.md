<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>NOAA Dive Calculator</title>
  <style>
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif; max-width: 860px; margin: 24px auto; padding: 0 16px; }
    .card { border: 1px solid #ddd; border-radius: 12px; padding: 16px; margin: 12px 0; }
    label { display:block; margin: 10px 0 6px; font-weight: 600; }
    input, select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 10px; font-size: 16px; }
    button { padding: 10px 14px; border: 0; border-radius: 10px; font-size: 16px; cursor: pointer; background:#111; color:#fff; }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .out { font-size: 18px; line-height: 1.5; }
    .muted { color: #555; font-size: 13px; line-height: 1.4; }
    code { background: #f6f6f6; padding: 2px 6px; border-radius: 6px; }
  </style>
</head>
<body>

<h1>NOAA Dive Calculator</h1>
<p class="muted">
  Enter your clock times for <b>Left Surface</b> and <b>Left Bottom</b>.
  The calculator will compute <b>Total Time of Dive</b> (minutes) and the NOAA end-of-dive <b>Repetitive Group Letter</b> using Chart 1.
</p>

<div class="card">
  <div class="row">
    <div>
      <label for="leftSurface">Left Surface (HH:MM)</label>
      <input id="leftSurface" type="time" value="09:00" />
    </div>
    <div>
      <label for="leftBottom">Left Bottom (HH:MM)</label>
      <input id="leftBottom" type="time" value="09:05" />
    </div>
  </div>

  <div class="row">
    <div>
      <label for="depth">Max depth (fsw)</label>
      <input id="depth" type="number" min="1" step="1" value="60" />
    </div>
    <div>
      <label for="rounding">Rounding</label>
      <select id="rounding">
        <option value="ceil" selected>Round UP (conservative)</option>
        <option value="none">No rounding</option>
      </select>
    </div>
  </div>

  <label for="totalTime">Total Time of Dive (min)</label>
  <input id="totalTime" type="text" readonly value="—" />

  <div style="margin-top:12px;">
    <button id="calcBtn">Calculate</button>
  </div>

  <p class="muted" style="margin-top:10px;">
    NOAA Chart 1 depth rows supported here: <code>40, 45, 50, 55, 60, 70, 80, 90, 100, 110, 120, 130</code>.
    Depths between rows are rounded up to the next deeper row.
  </p>
</div>

<div class="card">
  <div class="out" id="output">Enter values and click Calculate.</div>
</div>

<script>
/**
 * NOAA Chart 1 (subset) — Max dive times (minutes) for group letters A..(last available) at each depth row.
 * NOTE: This is intended for demonstration/learning and assumes standard NOAA table usage.
 */
const NOAA_CHART1 = {
  40:  [12,20,27,36,44,53,63,73,84,95,108,121,135,151,163], // A..O
  45:  [11,17,24,31,39,46,55,63,72,82,92,102,114,125],     // A..N
  50:  [9,15,21,28,34,41,48,56,63,71,80,89,92],            // A..M
  55:  [8,14,19,25,31,37,43,50,56,63,71,74],               // A..L
  60:  [7,12,17,22,28,33,39,45,51,57,60],                  // A..K
  70:  [6,10,14,19,23,28,32,37,42,47,48],                  // A..K
  80:  [5,9,12,16,20,24,28,32,36,39],                      // A..J
  90:  [4,7,11,14,17,21,24,28,30],                         // A..I
  100: [4,6,9,12,15,18,21,25],                             // A..H
  110: [3,6,8,11,14,16,19,20],                             // A..H
  120: [3,5,7,10,12,15],                                   // A..F
  130: [2,4,6,9,10]                                        // A..E
};

const GROUPS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("");

function minutesBetweenTimesHHMM(startHHMM, endHHMM) {
  // Returns positive minutes. If end < start, assumes end is next day.
  const [sh, sm] = startHHMM.split(":").map(Number);
  const [eh, em] = endHHMM.split(":").map(Number);

  const start = sh * 60 + sm;
  let end = eh * 60 + em;

  if (end < start) end += 24 * 60; // crossed midnight
  return end - start;
}

function nextDeeperSupportedDepth(depthFsw) {
  const depths = Object.keys(NOAA_CHART1).map(Number).sort((a,b)=>a-b);
  for (const d of depths) if (depthFsw <= d) return d;
  return null;
}

function findGroupLetter(depthRow, diveMinutes) {
  const limits = NOAA_CHART1[depthRow];
  for (let i = 0; i < limits.length; i++) {
    if (diveMinutes <= limits[i]) return GROUPS[i];
  }
  return null; // beyond no-stop for this depth row
}

document.getElementById("calcBtn").addEventListener("click", () => {
  const leftSurface = document.getElementById("leftSurface").value;
  const leftBottom  = document.getElementById("leftBottom").value;
  const depth = Number(document.getElementById("depth").value);
  const rounding = document.getElementById("rounding").value;

  if (!leftSurface || !leftBottom) {
    document.getElementById("output").innerText = "Please enter both Left Surface and Left Bottom times.";
    return;
  }
  if (!(depth > 0)) {
    document.getElementById("output").innerText = "Please enter a valid depth.";
    return;
  }

  const totalMinutesRaw = minutesBetweenTimesHHMM(leftSurface, leftBottom);
  const totalMinutes = (rounding === "ceil") ? Math.ceil(totalMinutesRaw) : totalMinutesRaw;

  document.getElementById("totalTime").value = `${totalMinutes} min`;

  const depthRow = nextDeeperSupportedDepth(depth);
  if (depthRow === null) {
    document.getElementById("output").innerHTML =
      `Depth ${depth} fsw is deeper than this calculator’s supported NOAA Chart 1 range (max 130 fsw).`;
    return;
  }

  const group = findGroupLetter(depthRow, totalMinutes);

  let html = "";
  html += `<b>Results</b><br/>`;
  html += `Left Surface: <b>${leftSurface}</b><br/>`;
  html += `Left Bottom: <b>${leftBottom}</b><br/>`;
  html += `Total Time of Dive: <b>${totalMinutes} min</b> (${rounding === "ceil" ? "rounded up" : "not rounded"})<br/>`;
  html += `Depth row used (conservative): <b>${depthRow} fsw</b><br/>`;

  if (group) {
    html += `End-of-dive Repetitive Group (NOAA): <b>${group}</b><br/>`;
  } else {
    html += `<b>Beyond no-stop limit</b> for ${depthRow} fsw at ${totalMinutes} minutes (would require decompression planning).<br/>`;
  }

  document.getElementById("output").innerHTML = html;
});
</script>

</body>
</html>
