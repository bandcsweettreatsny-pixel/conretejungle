<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>NY Sports Daily — News & Live Scores</title>
    <style>
        :root{--bg:#0f1724;--card:#0b1220;--accent:#f97316;--muted:#94a3b8;--glass:rgba(255,255,255,0.03)}
        *{box-sizing:border-box} body{margin:0;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;background:linear-gradient(180deg,#061021 0%, #071430 60%);color:#e6eef8;min-height:100vh}
        header{display:flex;align-items:center;justify-content:space-between;padding:18px 24px;border-bottom:1px solid rgba(255,255,255,0.04);backdrop-filter:blur(6px)}
        .brand{display:flex;gap:12px;align-items:center}
        .logo{width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#ef4444);display:flex;align-items:center;justify-content:center;font-weight:700}
        nav a{color:var(--muted);text-decoration:none;margin-left:14px;font-weight:600}
        .container{display:grid;grid-template-columns:1fr 360px;gap:20px;padding:20px;max-width:1200px;margin:18px auto}
        main{min-height:60vh}
        .section{background:linear-gradient(180deg,var(--card),rgba(11,18,32,0.7));padding:14px;border-radius:10px;border:1px solid rgba(255,255,255,0.03);margin-bottom:18px}
        .section h2{margin:0 0 10px 0;font-size:18px;display:flex;justify-content:space-between;align-items:center}
        .article{display:flex;gap:12px;padding:10px;border-radius:8px;background:var(--glass);margin-bottom:10px}
        .thumb{width:84px;height:60px;background:#091223;border-radius:6px;flex-shrink:0;display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:12px}
        .meta{font-size:13px;color:var(--muted)}
        .lead{font-weight:600}
        aside{position:relative}
        .card{background:linear-gradient(180deg,#071427,#04101b);padding:14px;border-radius:10px;border:1px solid rgba(255,255,255,0.03)}
        .scores-list{display:flex;flex-direction:column;gap:8px;margin-top:12px}
        .score{display:flex;justify-content:space-between;align-items:center;padding:10px;border-radius:8px;background:linear-gradient(90deg,rgba(255,255,255,0.02),transparent)}
        .score .teams{display:flex;gap:8px;flex-direction:column}
        .btn{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);padding:8px 10px;border-radius:8px;cursor:pointer}
        footer{padding:18px;text-align:center;color:var(--muted);font-size:13px}
        @media(max-width:880px){.container{grid-template-columns:1fr;padding:12px}aside{order:2}}
    </style>
</head>
<body>
    <header>
        <div class="brand">
            <div class="logo">NY</div>
            <div>
                <div style="font-weight:800">NY Sports Daily</div>
                <div style="font-size:12px;color:var(--muted)">Local coverage: MLB • NBA • College • NHL • NFL</div>
            </div>
        </div>
        <nav aria-label="Main navigation">
            <a href="#mlb">MLB</a>
            <a href="#nba">NBA</a>
            <a href="#college">College</a>
            <a href="#nhl">NHL</a>
            <a href="#nfl">NFL</a>
            <a href="#live">Live Scores</a>
        </nav>
    </header>

    <div class="container">
        <main>
            <section id="mlb" class="section" data-sport="mlb">
                <h2>MLB — Yankees & Mets <span style="font-size:12px;color:var(--muted)">Latest</span></h2>
                <article class="article">
                    <div class="thumb">Yankees</div>
                    <div>
                        <div class="lead">Yankees rally in 9th for dramatic win</div>
                        <div class="meta">By Staff • 2h ago — Walk-off single seals comeback</div>
                    </div>
                </article>
                <article class="article">
                    <div class="thumb">Mets</div>
                    <div>
                        <div class="lead">Mets rotate: bullpen depth tested in series</div>
                        <div class="meta">By Staff • 5h ago — Manager discusses lineup changes</div>
                    </div>
                </article>
            </section>

            <section id="nba" class="section" data-sport="nba">
                <h2>NBA — Knicks & Nets <span style="font-size:12px;color:var(--muted)">Latest</span></h2>
                <article class="article">
                    <div class="thumb">Knicks</div>
                    <div>
                        <div class="lead">Knicks defense keys tight road victory</div>
                        <div class="meta">By Staff • 3h ago — Defensive adjustments pay off</div>
                    </div>
                </article>
                <article class="article">
                    <div class="thumb">Nets</div>
                    <div>
                        <div class="lead">Nets struggle to close out late-game lead</div>
                        <div class="meta">By Staff • 8h ago — turnovers costly in 4th quarter</div>
                    </div>
                </article>
            </section>

            <section id="college" class="section" data-sport="college">
                <h2>College Basketball — Local Programs</h2>
                <article class="article">
                    <div class="thumb">St. John's</div>
                    <div>
                        <div class="lead">St. John's gets statement non-conference win</div>
                        <div class="meta">By Staff • 1d ago — Young roster shows poise</div>
                    </div>
                </article>
                <article class="article">
                    <div class="thumb">Local Recap</div>
                    <div>
                        <div class="lead">Weekly roundup: recruits, rankings, and injuries</div>
                        <div class="meta">By Staff • 2d ago</div>
                    </div>
                </article>
            </section>

            <section id="nhl" class="section" data-sport="nhl">
                <h2>NHL — Rangers, Islanders, Devils</h2>
                <article class="article">
                    <div class="thumb">Rangers</div>
                    <div>
                        <div class="lead">Rangers' power play wakes up in decisive win</div>
                        <div class="meta">By Staff • 4h ago</div>
                    </div>
                </article>
                <article class="article">
                    <div class="thumb">Islanders</div>
                    <div>
                        <div class="lead">Islanders bounce back after skid</div>
                        <div class="meta">By Staff • 1d ago</div>
                    </div>
                </article>
            </section>

            <section id="nfl" class="section" data-sport="nfl">
                <h2>NFL — Giants, Jets, Bills</h2>
                <article class="article">
                    <div class="thumb">Giants</div>
                    <div>
                        <div class="lead">Giants' offense finds rhythm in preseason tune-up</div>
                        <div class="meta">By Staff • 6h ago</div>
                    </div>
                </article>
                <article class="article">
                    <div class="thumb">Jets</div>
                    <div>
                        <div class="lead">Jets coach outlines plans for revamped secondary</div>
                        <div class="meta">By Staff • 12h ago</div>
                    </div>
                </article>
            </section>
        </main>

        <aside>
            <div class="card section" id="live">
                <h2>Live Scores <span style="font-size:12px;color:var(--muted)">Updated automatically</span></h2>
                <div style="display:flex;gap:8px;margin-top:8px">
                    <button id="refresh" class="btn">Refresh</button>
                    <button id="pause" class="btn">Pause</button>
                </div>

                <div class="scores-list" id="scores">
                    <!-- scores populated by JS -->
                </div>

                <div style="margin-top:12px;color:var(--muted);font-size:13px">
                    Last updated: <span id="updated">--:--</span>
                </div>
            </div>

            <div class="card section" style="margin-top:14px">
                <h3 style="margin:0 0 8px 0">Trending</h3>
                <ul style="padding-left:18px;margin:0;color:var(--muted)">
                    <li>Trade rumors roundup</li>
                    <li>Injury reports</li>
                    <li>Ticket and arena updates</li>
                </ul>
            </div>
        </aside>
    </div>

    <footer>© NY Sports Daily — Local coverage of New York teams</footer>

    <script>
        // Simple live scores demo; replace with real API calls as needed.
        const fixtures = [
            {id:1, league:'MLB', home:'Yankees', away:'Red Sox', h:5, a:3, status:'7th'},
            {id:2, league:'NBA', home:'Knicks', away:'Celtics', h:86, a:88, status:'3Q'},
            {id:3, league:'NHL', home:'Rangers', away:'Islanders', h:2, a:1, status:'2nd'},
            {id:4, league:'NFL', home:'Giants', away:'Eagles', h:14, a:10, status:'Halftime'},
            {id:5, league:'College', home:"St. John's", away:'UConn', h:58, a:60, status:'Final'}
        ];

        const scoresEl = document.getElementById('scores');
        const updatedEl = document.getElementById('updated');
        let interval = null, paused = false;

        function render(){
            scoresEl.innerHTML = '';
            fixtures.forEach(f=>{
                const el = document.createElement('div');
                el.className='score';
                el.innerHTML = `<div class="teams"><div style="font-weight:700">${f.home} vs ${f.away}</div><div style="color:var(--muted);font-size:13px">${f.league} • ${f.status}</div></div><div style="text-align:right"><div style="font-weight:800">${f.h} - ${f.a}</div></div>`;
                scoresEl.appendChild(el);
            });
            updatedEl.textContent = new Date().toLocaleTimeString();
        }

        function randomUpdate(){
            // mutate some scores to simulate live updates
            fixtures.forEach(f=>{
                if(Math.random()<0.35 && f.status!=='Final'){
                    const side = Math.random()<0.5 ? 'h':'a';
                    if(side==='h') f.h += Math.random()<0.7?1:2;
                    else f.a += Math.random()<0.7?1:2;
                    f.status = f.status==='Final' ? f.status : f.status; // keep status simple
                }
                // randomly finish some games
                if(Math.random()<0.07) f.status='Final';
            });
            render();
        }

        document.getElementById('refresh').addEventListener('click',()=>randomUpdate());
        document.getElementById('pause').addEventListener('click',(e)=>{
            paused = !paused;
            e.target.textContent = paused ? 'Resume' : 'Pause';
            if(paused){ clearInterval(interval); interval=null } else { interval = setInterval(randomUpdate,10000) }
        });

        // initial
        render();
        interval = setInterval(randomUpdate,10000);
    </script>
</body>
</html>
