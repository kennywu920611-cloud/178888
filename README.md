import base64

with open("/home/ubuntu/racing_bingo/logo_transparent.png", "rb") as f:
    logo_b64 = base64.b64encode(f.read()).decode()

logo_data_uri = f"data:image/png;base64,{logo_b64}"

html = f"""<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>賽車賓果分析系統 - 進階版</title>
<style>
* {{ box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }}

body {{
  font-family: "PingFang TC", "Heiti TC", "Microsoft JhengHei", sans-serif;
  background: radial-gradient(circle at top, #1a2a6c, #b21f1f, #fdbb2d); /* 更豐富的背景色 */
  background: radial-gradient(circle at top, #0f2027, #000);
  color: #0ff;
  text-align: center;
  min-height: 100vh;
  padding: 10px;
  overflow-x: hidden;
}}

/* ===== 浮動 Logo 動畫 ===== */
@keyframes float {{
  0% {{ transform: translateY(0px); }}
  50% {{ transform: translateY(-15px); }}
  100% {{ transform: translateY(0px); }}
}}

#logo-container {{
  width: 100%;
  display: flex;
  justify-content: center;
  margin-bottom: 10px;
  padding-top: 10px;
}}

#logo-corner {{
  width: 200px;
  max-width: 60%;
  filter: drop-shadow(0 0 15px rgba(255,215,0,0.4));
  animation: float 3s ease-in-out infinite; /* 浮動動畫 */
}}

h1 {{
  font-size: 1.5rem;
  text-shadow: 0 0 10px #0ff, 0 0 20px #0ff;
  margin-bottom: 20px;
  letter-spacing: 2px;
}}

/* ===== 球號區 ===== */
#balls-section {{ margin: 10px auto; width: 100%; }}
#balls-container {{
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10px;
  padding: 0 10px;
}}

.ball {{
  width: 100%;
  aspect-ratio: 1 / 1;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 1px 3px rgba(0,0,0,0.8);
  opacity: 0;
  transform: scale(0) translateY(-30px);
  transition: opacity 0.3s, transform 0.4s cubic-bezier(0.34,1.56,0.64,1);
  box-shadow: 0 4px 10px rgba(0,0,0,0.5), inset 0 -3px 6px rgba(0,0,0,0.3), inset 0 3px 6px rgba(255,255,255,0.4);
}}

.ball-1  {{ background: radial-gradient(circle at 30% 30%, #ff6b6b, #c0392b); }}
.ball-2  {{ background: radial-gradient(circle at 30% 30%, #ffa94d, #e67e22); }}
.ball-3  {{ background: radial-gradient(circle at 30% 30%, #ffe066, #f39c12); }}
.ball-4  {{ background: radial-gradient(circle at 30% 30%, #69db7c, #27ae60); }}
.ball-5  {{ background: radial-gradient(circle at 30% 30%, #4fc3f7, #0288d1); }}
.ball-6  {{ background: radial-gradient(circle at 30% 30%, #9775fa, #7b2ff7); }}
.ball-7  {{ background: radial-gradient(circle at 30% 30%, #f783ac, #c2185b); }}
.ball-8  {{ background: radial-gradient(circle at 30% 30%, #63e6be, #00897b); }}
.ball-9  {{ background: radial-gradient(circle at 30% 30%, #74c0fc, #1565c0); }}
.ball-10 {{ background: radial-gradient(circle at 30% 30%, #ffd6a5, #e65100); }}

.ball.active {{ opacity: 1; transform: scale(1) translateY(0); }}

@keyframes pulse-glow {{
  0%   {{ box-shadow: 0 0 10px rgba(255,255,255,0.3); transform: scale(1); }}
  50%  {{ box-shadow: 0 0 25px rgba(255,200,0,1); transform: scale(1.1); }}
  100% {{ box-shadow: 0 0 10px rgba(255,255,255,0.3); transform: scale(1); }}
}}
.ball.winner {{ animation: pulse-glow 0.8s ease-in-out infinite; z-index: 10; }}

.ball-label {{ font-size: 0.7rem; color: #aef; margin-top: 4px; font-weight: bold; }}
.ball-wrap {{ display: flex; flex-direction: column; align-items: center; }}

/* ===== 賽道區 ===== */
.track {{ width: 100%; margin: 20px 0; padding: 0 10px; }}
.row {{ display: flex; align-items: center; margin: 8px 0; gap: 8px; }}
.row-label {{ width: 35px; text-align: right; font-size: 0.85rem; color: #aef; flex-shrink: 0; font-weight: bold; }}
.car-track {{
  flex: 1;
  height: 20px;
  background: rgba(0,255,255,0.1);
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid rgba(0,255,255,0.3);
  box-shadow: inset 0 0 5px rgba(0,0,0,0.5);
}}
.car {{
  height: 100%;
  background: linear-gradient(90deg, #0ff, #0072ff);
  width: 0%;
  transition: width 1.5s ease-out;
  border-radius: 10px;
  position: relative;
}}
.car::after {{
  content: "🏎️";
  position: absolute;
  right: -2px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 14px;
}}
.car.winner-bar {{
  background: linear-gradient(90deg, #ffd700, #ff8c00);
  box-shadow: 0 0 15px #ffd700;
}}
.percent-label {{ width: 50px; text-align: left; font-size: 0.8rem; color: #0ff; flex-shrink: 0; }}

/* ===== 結果與按鈕 ===== */
#result {{
  margin-top: 20px;
  padding: 15px;
  background: rgba(0,255,255,0.05);
  border-radius: 15px;
  border: 1px solid rgba(0,255,255,0.1);
}}
.prob-list {{ display: grid; grid-template-columns: 1fr 1fr; gap: 5px 15px; text-align: left; padding: 0 15px; font-size: 0.9rem; }}
.highlight {{ color: #ff0; font-weight: bold; font-size: 1.2rem; display: block; margin-top: 15px; text-shadow: 0 0 10px rgba(255,255,0,0.5); }}

button {{
  width: 85%;
  max-width: 300px;
  padding: 16px;
  background: linear-gradient(135deg, #00f2fe, #4facfe);
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-size: 1.2rem;
  font-weight: bold;
  color: #000;
  margin: 20px 0;
  box-shadow: 0 6px 20px rgba(0,255,255,0.4);
  transition: transform 0.1s;
}}
button:active {{ transform: scale(0.95); }}
</style>
</head>

<body>

<div id="logo-container">
  <img id="logo-corner" src="{logo_data_uri}" alt="胡天下 Online">
</div>

<h1>🏎️ 賽車賓果分析系統</h1>

<div id="balls-section">
  <div id="balls-container"></div>
</div>

<button onclick="run()">開始模擬分析</button>

<div class="track" id="track"></div>
<div id="result"></div>

<script>
(function buildBalls() {{
  const container = document.getElementById("balls-container");
  for (let i = 1; i <= 10; i++) {{
    const wrap = document.createElement("div");
    wrap.className = "ball-wrap";
    const ball = document.createElement("div");
    ball.className = `ball ball-${{i}}`;
    ball.id = `ball${{i}}`;
    ball.textContent = i;
    const lbl = document.createElement("div");
    lbl.className = "ball-label";
    lbl.textContent = `${{i}}號`;
    wrap.appendChild(ball);
    wrap.appendChild(lbl);
    container.appendChild(wrap);
  }}
}})();

function run() {{
  for (let i = 1; i <= 10; i++) {{
    const b = document.getElementById("ball" + i);
    b.classList.remove("active", "winner");
    b.style.transform = "scale(0) translateY(-30px)";
    b.style.opacity = "0";
  }}

  let probs = [];
  let total = 0;
  for (let i = 0; i < 10; i++) {{
    let r = Math.random();
    probs.push(r);
    total += r;
  }}
  probs = probs.map(p => p / total);

  let best = 0;
  let bestVal = 0;
  for (let i = 0; i < 10; i++) {{
    if (probs[i] > bestVal) {{ bestVal = probs[i]; best = i + 1; }}
  }}

  for (let i = 1; i <= 10; i++) {{
    (function(idx) {{
      setTimeout(() => {{
        const b = document.getElementById("ball" + idx);
        b.classList.add("active");
        b.style.transform = "";
        b.style.opacity = "";
        if (idx === best) {{
          setTimeout(() => b.classList.add("winner"), 500);
        }}
      }}, idx * 70);
    }})(i);
  }}

  let trackHTML = "";
  for (let i = 0; i < 10; i++) {{
    trackHTML += `
      <div class="row">
        <div class="row-label">${{i+1}}號</div>
        <div class="car-track">
          <div class="car ${{i+1 === best ? 'winner-bar' : ''}}" id="car${{i}}"></div>
        </div>
        <div class="percent-label" id="pct${{i}}">0%</div>
      </div>
    `;
  }}
  document.getElementById("track").innerHTML = trackHTML;

  setTimeout(() => {{
    for (let i = 0; i < 10; i++) {{
      document.getElementById("car" + i).style.width = (probs[i] * 100) + "%";
      document.getElementById("pct" + i).textContent = (probs[i] * 100).toFixed(1) + "%";
    }}
  }}, 200);

  let resultHTML = "<div class='prob-list'>";
  for (let i = 0; i < 10; i++) {{
    resultHTML += `<div>${{i+1}}號：${{(probs[i] * 100).toFixed(2)}}%</div>`;
  }}
  resultHTML += "</div>";
  resultHTML += `<span class="highlight">👉 ${{best}}號目前最高（${{(bestVal*100).toFixed(2)}}%）</span>`;
  document.getElementById("result").innerHTML = resultHTML;
}}

run();
</script>

</body>
</html>"""

with open("/home/ubuntu/racing_bingo/index_pro.html", "w", encoding="utf-8") as f:
    f.write(html)
