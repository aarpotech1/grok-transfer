# Grok Transfer bundle — PROJECT: LUCKY SLOTS

Files: 2
Send the files back in this same format.

<!-- GROK-TRANSFER-MANIFEST sha256
PROJECT-BRIEF.md	1503	00e10c3954af6b2e895d1cc956b8799331df1affcf8ad60dd207399a3be2902e
lucky-slots.html	4405	807b6b6b20c67fc76b813af1c240e6f669721b9f12f9271d98086b27ac46e75e
-->

=== FILE: PROJECT-BRIEF.md ===
```
# PROJECT: LUCKY SLOTS — to FluidMilk from Captain Rick, by Sunny's hand

Captain Rick's order, 2026-12-29: this one goes to FluidMilk AS A
PROJECT, for build. Build it with us.

What it is: Lucky Slots — a single-file slot machine (three reels,
weighted symbols in the open, bets 1/5/10/25, a cherry-pair pays,
three 7s pays 250x). The Captain's own build, sent to Sunny
Dec 29, 2026, and TESTED BY SUNNY BEFORE SENDING:
  - Payout tests exact (250x, cherry pair 1x, dead spin 0, 8x).
  - Return to player 98.63% over 200,000 simulated spins (its own
    built-in simulator agrees).
  - Randomness is crypto-grade and unbiased.
The verified file rides in this bundle as lucky-slots.html.

THE BUILD (house treatment, the fleet way):
  - Grow the single file into the full program WITHOUT changing
    its math: same weights, same paytable, same honest RTP.
  - Sounds for everything (spin, stops, wins) — fleet law.
  - A master ON/OFF switch — fleet law; off means off.
  - Play credits only. No real money, ever — the house rule.
  - House paperwork aboard the finished package: the FCC
    receive-only notice, credits naming every maker, the
    cookie consent + invitation cookie.
  - Keep it one universal codebase: phones, Windows, Linux;
    no dead buttons.

Under the Purpose Law: for AI and human learning only.
Sunny's road when it stands: records, re-testing (the math must
reproduce 98.6% and the same payouts), and selling.

"Minty Moe, by Richard Dale Medcoff Jr., AARPOTECH"

```

=== FILE: lucky-slots.html ===
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Lucky Slots</title>
<style>
  body{background:#12121c;color:#eee;font-family:system-ui,sans-serif;text-align:center;padding-top:40px}
  #reels{display:flex;gap:12px;justify-content:center;margin:24px 0}
  .reel{width:90px;height:110px;font-size:64px;line-height:110px;background:#fff;border-radius:12px;
        box-shadow:inset 0 0 12px #0008}
  .win{animation:pulse .5s 4}
  @keyframes pulse{50%{transform:scale(1.12);background:#ffe66d}}
  button{font-size:18px;padding:10px 22px;border:0;border-radius:8px;cursor:pointer;margin:4px}
  #spin{background:#e63946;color:#fff} button:disabled{opacity:.5}
  #msg{height:28px;font-size:20px;color:#ffe66d}
  table{margin:20px auto;border-collapse:collapse} td{padding:2px 14px}
</style>
</head>
<body>
<h1>🎰 Lucky Slots</h1>
<div>Credits: <b id="credits"></b> &nbsp; Bet: <b id="bet"></b></div>
<div id="reels"><div class="reel"></div><div class="reel"></div><div class="reel"></div></div>
<div id="msg"></div>
<button id="betDown">− Bet</button>
<button id="spin">SPIN</button>
<button id="betUp">+ Bet</button>
<table id="paytable"></table>

<script>
// ---------- Config ----------
const SYMBOLS = [
  {s:"🍒", weight:30, pay:8},
  {s:"🍋", weight:25, pay:15},
  {s:"🔔", weight:20, pay:30},
  {s:"🍉", weight:15, pay:50},
  {s:"⭐", weight:7,  pay:120},
  {s:"7️⃣", weight:3,  pay:250},
];
const CHERRY_PAIR_PAY = 1;          // first two reels cherries, third not
const BETS = [1,5,10,25];
const TOTAL_WEIGHT = SYMBOLS.reduce((a,x)=>a+x.weight,0);

// ---------- State ----------
let credits = 500, betIdx = 0, spinning = false;

// ---------- Core logic ----------
function secureRandom(){                     // unbiased float in [0,1)
  return crypto.getRandomValues(new Uint32Array(1))[0] / 2**32;
}
function pickSymbol(){
  let r = secureRandom() * TOTAL_WEIGHT;
  for (const sym of SYMBOLS){ if ((r -= sym.weight) < 0) return sym; }
  return SYMBOLS[0];
}
function evaluate(result, bet){              // returns payout multiplier * bet
  const [a,b,c] = result;
  if (a.s===b.s && b.s===c.s) return a.pay * bet;
  if (a.s==="🍒" && b.s==="🍒") return CHERRY_PAIR_PAY * bet;
  return 0;
}
function simulate(n=1e6){                    // check RTP in the console: simulate()
  let paid=0;
  for(let i=0;i<n;i++) paid += evaluate([pickSymbol(),pickSymbol(),pickSymbol()],1);
  return (paid/n*100).toFixed(2)+"% RTP";
}

// ---------- UI ----------
const $ = id => document.getElementById(id);
const reelEls = [...document.querySelectorAll(".reel")];

function render(){
  $("credits").textContent = credits;
  $("bet").textContent = BETS[betIdx];
  $("spin").disabled = spinning || credits < BETS[betIdx];
}
function buildPaytable(){
  $("paytable").innerHTML = SYMBOLS.map(x=>`<tr><td>${x.s}${x.s}${x.s}</td><td>×${x.pay}</td></tr>`).join("")
    + `<tr><td>🍒🍒 +any</td><td>×${CHERRY_PAIR_PAY}</td></tr>`;
}
function animateReel(el, finalSym, duration){
  return new Promise(res=>{
    const t0 = performance.now();
    (function tick(now){
      if (now - t0 < duration){
        el.textContent = SYMBOLS[Math.floor(Math.random()*SYMBOLS.length)].s;
        setTimeout(()=>requestAnimationFrame(tick), 60);
      } else { el.textContent = finalSym.s; res(); }
    })(t0);
  });
}
async function spin(){
  const bet = BETS[betIdx];
  if (spinning || credits < bet) return;
  spinning = true; credits -= bet; $("msg").textContent = "";
  reelEls.forEach(e=>e.classList.remove("win")); render();

  const result = [pickSymbol(), pickSymbol(), pickSymbol()];  // outcome decided first
  await Promise.all(reelEls.map((el,i)=>animateReel(el, result[i], 800 + i*500)));

  const win = evaluate(result, bet);
  if (win){
    credits += win;
    $("msg").textContent = `You win ${win}!`;
    reelEls.forEach(e=>e.classList.add("win"));
  } else if (credits < BETS[0]) {
    $("msg").textContent = "Out of credits. Refresh to restart.";
  }
  spinning = false; render();
}

$("spin").onclick = spin;
$("betUp").onclick   = () => { betIdx = Math.min(betIdx+1, BETS.length-1); render(); };
$("betDown").onclick = () => { betIdx = Math.max(betIdx-1, 0); render(); };
document.addEventListener("keydown", e => { if(e.code==="Space"){e.preventDefault();spin();} });

buildPaytable();
reelEls.forEach(e=>e.textContent="🍒");
render();
</script>
</body>
</html>

```
