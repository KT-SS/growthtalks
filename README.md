# growthtalks
Overzicht van Growth Talks planning
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Growth Talks Nabespreking 2026</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Bebas+Neue&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  :root{--lime:#B4FF00;--dark:#111;--mid:#1a1a1a;--card:#222;--muted:#888;--white:#f5f5f0}
  html,body{background:#0d0d0d;font-family:'DM Sans',sans-serif;color:var(--white);min-height:100vh;user-select:none}
  .deck{width:100%;max-width:860px;margin:0 auto;min-height:100vh;position:relative}
  .slide{display:none;min-height:100vh;padding:64px 64px 48px;flex-direction:column;justify-content:flex-start;animation:fadeIn 0.3s ease}
  .slide.active{display:flex}
  @keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}
  .tag{font-family:'DM Mono',monospace;font-size:11px;letter-spacing:0.12em;color:var(--lime);text-transform:uppercase;margin-bottom:24px}
  .big{font-family:'Bebas Neue',sans-serif;font-size:64px;line-height:0.95;color:var(--white);margin-bottom:8px;letter-spacing:0.02em}
  .big span{color:var(--lime)}
  .sub{font-size:15px;color:var(--muted);font-weight:300;line-height:1.6;max-width:520px;margin-bottom:32px}
  .divider{width:40px;height:2px;background:var(--lime);margin-bottom:28px}
  .grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px;margin-top:8px}
  .card{background:var(--card);border-radius:12px;padding:20px 22px}
  .pill{display:inline-block;background:rgba(180,255,0,0.12);color:var(--lime);font-size:11px;font-family:'DM Mono',monospace;padding:3px 10px;border-radius:20px;margin-bottom:10px;letter-spacing:0.08em}
  .speaker-row{display:flex;align-items:flex-start;gap:14px;padding:14px 0;border-bottom:1px solid #2a2a2a}
  .speaker-row:last-child{border-bottom:none}
  .time-badge{font-family:'DM Mono',monospace;font-size:11px;color:var(--lime);min-width:52px;padding-top:2px}
  .speaker-name{font-size:14px;font-weight:500;margin-bottom:3px}
  .speaker-sub{font-size:12px;color:var(--muted)}
  .metric-val{font-family:'Bebas Neue',sans-serif;font-size:36px;color:var(--lime);line-height:1}
  .metric-label{font-size:11px;color:var(--muted);margin-top:4px;font-family:'DM Mono',monospace;letter-spacing:0.08em}
  .metric{background:var(--card);border-radius:10px;padding:16px 18px;text-align:center}
  .highlight-box{background:rgba(180,255,0,0.07);border-left:3px solid var(--lime);border-radius:0 10px 10px 0;padding:14px 18px;margin-top:16px}
  .hl-title{font-size:13px;font-weight:500;margin-bottom:4px}
  .hl-body{font-size:12px;color:var(--muted);line-height:1.6}
  .brainstorm-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:16px}
  .bs-card{background:var(--card);border-radius:12px;padding:18px 20px;cursor:pointer;transition:background 0.15s;border:1.5px solid transparent}
  .bs-card:hover{background:#2a2a2a;border-color:rgba(180,255,0,0.25)}
  .bs-card.selected{border-color:var(--lime);background:#1e2810}
  .bs-title{font-size:14px;font-weight:500;margin-bottom:5px}
  .bs-body{font-size:12px;color:var(--muted);line-height:1.5}
  .nav{display:flex;align-items:center;gap:0;margin-top:auto;padding-top:32px;border-top:1px solid #1e1e1e}
  .nav-dots{display:flex;gap:6px;flex:1;justify-content:center}
  .dot{width:6px;height:6px;border-radius:50%;background:#333;transition:background 0.2s,transform 0.2s;cursor:pointer}
  .dot.active{background:var(--lime);transform:scale(1.3)}
  .btn{background:transparent;border:1.5px solid #333;color:var(--muted);font-family:'DM Mono',monospace;font-size:11px;letter-spacing:0.08em;padding:8px 18px;border-radius:6px;cursor:pointer;transition:all 0.15s}
  .btn:hover:not(:disabled){border-color:var(--lime);color:var(--lime)}
  .btn:disabled{opacity:0.3;cursor:default}
  .btn-primary{background:var(--lime);border-color:var(--lime);color:#000;font-weight:500}
  .btn-primary:hover{background:#c8ff33;border-color:#c8ff33;color:#000}
  .two-col{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-top:16px}
  .section-head{font-family:'DM Mono',monospace;font-size:10px;color:var(--lime);letter-spacing:0.12em;text-transform:uppercase;margin-bottom:12px}
  .outcome-item{display:flex;gap:10px;padding:8px 0;border-bottom:1px solid #1e1e1e;align-items:flex-start}
  .outcome-item:last-child{border-bottom:none}
  .dot-lime{width:6px;height:6px;background:var(--lime);border-radius:50%;margin-top:6px;flex-shrink:0}
  .dot-red{width:6px;height:6px;background:#ff5555;border-radius:50%;margin-top:6px;flex-shrink:0}
  .outcome-text{font-size:13px;color:var(--muted);line-height:1.5}
  .outcome-text strong{color:var(--white);font-weight:500}
  input[type=text]{background:#1a1a1a;border:1.5px solid #2a2a2a;border-radius:8px;color:var(--white);font-family:'DM Sans',sans-serif;font-size:13px;padding:10px 14px;width:100%;outline:none;transition:border 0.15s}
  input[type=text]:focus{border-color:var(--lime)}
  input[type=text]::placeholder{color:#444}
  .ideas-list{display:flex;flex-direction:column;gap:8px;margin-top:12px;max-height:120px;overflow-y:auto}
  .idea-item{display:flex;align-items:center;gap:10px;background:#1a1a1a;border-radius:8px;padding:10px 14px;font-size:13px}
  .idea-remove{background:none;border:none;color:#555;cursor:pointer;font-size:14px;margin-left:auto;padding:0}
  .idea-remove:hover{color:#ff5555}
  .learnings-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:16px}
  .learning-card{background:var(--card);border-radius:12px;padding:18px 20px}
  .learning-num{font-family:'Bebas Neue',sans-serif;font-size:32px;color:var(--lime);line-height:1;margin-bottom:8px}
  .learning-title{font-size:14px;font-weight:500;margin-bottom:6px;line-height:1.3}
  .learning-body{font-size:12px;color:var(--muted);line-height:1.6}
  .flow-steps{display:flex;flex-direction:column;gap:0;margin-top:4px}
  .flow-step{display:flex;gap:14px;align-items:flex-start;position:relative;padding-bottom:16px}
  .flow-step:last-child{padding-bottom:0}
  .flow-line-wrap{display:flex;flex-direction:column;align-items:center;width:24px;flex-shrink:0}
  .flow-dot{width:10px;height:10px;background:var(--lime);border-radius:50%;flex-shrink:0;margin-top:3px}
  .flow-line{width:2px;flex:1;background:#2a2a2a;min-height:20px;margin-top:4px}
  .flow-step:last-child .flow-line{display:none}
  .flow-content{flex:1}
  .flow-title{font-size:13px;font-weight:500;margin-bottom:3px}
  .flow-sub{font-size:12px;color:var(--muted);line-height:1.5}

  .sl-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
  .sl-card{background:#1e1e1e;border-radius:10px;padding:14px 16px;border:1.5px solid transparent;transition:border 0.15s,background 0.15s;cursor:default}
  .sl-card:hover{background:#252525;border-color:rgba(180,255,0,0.2)}
  .sl-card.sl-fav{border-color:var(--lime)}
  .sl-top{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:6px}
  .sl-name{font-size:13px;font-weight:500;line-height:1.2}
  .sl-co{font-size:11px;color:var(--muted);margin-top:2px}
  .sl-star{font-size:13px;opacity:0.25;cursor:pointer;transition:opacity 0.15s;flex-shrink:0}
  .sl-star.on{opacity:1;color:var(--lime)}
  .sl-badge{display:inline-block;font-family:'DM Mono',monospace;font-size:9px;letter-spacing:0.06em;padding:2px 6px;border-radius:8px;margin-right:3px;margin-bottom:3px}
  .b-tech{background:rgba(180,255,0,0.1);color:#B4FF00}
  .b-biz{background:rgba(100,180,255,0.1);color:#64b4ff}
  .b-insp{background:rgba(255,160,60,0.1);color:#ffa03c}
  .b-sales{background:rgba(180,100,255,0.1);color:#b464ff}
  .b-cx{background:rgba(255,100,150,0.1);color:#ff6496}
  .b-growth{background:rgba(60,220,160,0.1);color:#3cdca0}
  .sl-desc{font-size:11px;color:var(--muted);line-height:1.5;margin-top:5px}
  .sl-link{display:inline-block;font-family:'DM Mono',monospace;font-size:9px;color:var(--lime);text-decoration:none;margin-top:7px;opacity:0.6}
  .sl-link:hover{opacity:1}
  .sl-pill{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:0.08em;padding:4px 10px;border-radius:10px;border:1px solid #2a2a2a;color:var(--muted);cursor:pointer;transition:all 0.15s}
  .sl-pill.active{border-color:var(--lime);color:var(--lime);background:rgba(180,255,0,0.07)}

  .checklist-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:4px}
  .check-item{display:flex;gap:12px;align-items:flex-start;background:#1e1e1e;border-radius:10px;padding:14px 16px;cursor:pointer;transition:all 0.2s;border:1.5px solid transparent}
  .check-item:hover{background:#252525}
  .check-item.done{border-color:var(--lime);background:#131f0a}
  .check-item.done .check-title{text-decoration:line-through;color:var(--muted)}
  .check-box{width:22px;height:22px;border-radius:6px;border:1.5px solid #333;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:2px;transition:all 0.2s}
  .check-item.done .check-box{background:var(--lime);border-color:var(--lime)}
  .check-mark{font-size:12px;color:#000;opacity:0;transition:opacity 0.15s;font-weight:700}
  .check-item.done .check-mark{opacity:1}
  .check-num{font-family:'Bebas Neue',sans-serif;font-size:20px;color:var(--lime);line-height:1;margin-bottom:3px}
  .check-item.done .check-num{color:#3a6620}
  .check-title{font-size:13px;font-weight:500;margin-bottom:3px;transition:all 0.2s}
  .check-sub{font-size:11px;color:var(--muted);line-height:1.5}
</style>
</head>
<body>
<div class="deck">

  <!-- SLIDE 0 -->
  <div class="slide active" id="s0">
    <div class="tag">Sprints &amp; Sneakers / Growth Talks Nabespreking</div>
    <div class="big">Events<br><span>Review</span><br>2026</div>
    <div class="divider"></div>
    <div class="sub">B2C + B2B editie: uitkomsten, learnings en brainstorm voor het volgende event. Intern document voor het team.</div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:4px">
      <div class="pill">B2C Editie</div>
      <div class="pill">B2B Editie</div>
      <div class="pill">Learnings</div>
      <div class="pill">Next Event</div>
    </div>
    <div class="nav">
      <button class="btn" disabled id="prev0">Vorige</button>
      <div class="nav-dots" id="dots0"></div>
      <button class="btn btn-primary" id="next0">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 1 -->
  <div class="slide" id="s1">
    <div class="tag">Editie 01 / B2C</div>
    <div class="big">Growth Talks<br><span>B2C</span></div>
    <div class="divider"></div>
    <div class="grid3" style="margin-bottom:20px">
      <div class="metric"><div class="metric-val">3</div><div class="metric-label">Onderwerpen</div></div>
      <div class="metric"><div class="metric-val">1</div><div class="metric-label">Extern spreker</div></div>
      <div class="metric"><div class="metric-val">Mnd</div><div class="metric-label">Recurring event</div></div>
    </div>
    <div class="section-head">Programma en onderwerpen</div>
    <div class="card">
      <div class="speaker-row">
        <div class="time-badge">Talk 01</div>
        <div><div class="speaker-name">AI Native Growth</div><div class="speaker-sub">Hoe AI-first denken je groeistrategie verandert</div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">Talk 02</div>
        <div><div class="speaker-name">GEO / Generative Engine Optimization</div><div class="speaker-sub">Zichtbaar zijn in AI-zoekmachines en LLMs</div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">Talk 03</div>
        <div><div class="speaker-name">Brand Building in 2026</div><div class="speaker-sub">Extern: AI Architect bij OpenAI</div></div>
      </div>
    </div>
    <div class="nav">
      <button class="btn" id="prev1">Vorige</button>
      <div class="nav-dots" id="dots1"></div>
      <button class="btn btn-primary" id="next1">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 2 -->
  <div class="slide" id="s2">
    <div class="tag">Editie 01 / B2C Uitkomsten</div>
    <div class="big">Wat<br><span>Werkte</span></div>
    <div class="divider"></div>
    <div class="two-col">
      <div>
        <div class="section-head">Sterktes</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Externe spreker</strong> zorgde voor geloofwaardigheid en trek</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Thema relevantie</strong> hoog: GEO en AI native growth zitten in de zeitgeist</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>S&amp;S positionering</strong> als thought leader versterkt</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Recurring format</strong> opgebouwd met maandelijks ritme</div></div>
      </div>
      <div>
        <div class="section-head">Verbeterpunten</div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Registratie opschaling nodig voor hogere attendance</div></div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Follow-up naar bezoekers niet gestructureerd</div></div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Content hergebruik op LinkedIn en recap kon beter</div></div>
      </div>
    </div>
    <div class="highlight-box" style="margin-top:20px">
      <div class="hl-title">Key learning B2C</div>
      <div class="hl-body">Externe sprekers met een duidelijk profiel (OpenAI architect) genereren meer buzz en registraties. Thema's moeten scherp en actueel zijn, niet te breed.</div>
    </div>
    <div class="nav">
      <button class="btn" id="prev2">Vorige</button>
      <div class="nav-dots" id="dots2"></div>
      <button class="btn btn-primary" id="next2">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 3 -->
  <div class="slide" id="s3">
    <div class="tag">Editie 02 / B2B</div>
    <div class="big">Growth Talks<br><span>B2B</span></div>
    <div class="divider"></div>
    <div style="margin-bottom:6px"><div class="pill" style="margin-right:6px">23 April 2026</div><div class="pill">Scale or Soul</div></div>
    <div class="card" style="margin-top:14px">
      <div class="speaker-row">
        <div class="time-badge">17:45</div>
        <div><div class="speaker-name">Gijs / Keynote</div><div class="speaker-sub">B2B in het AI-tijdperk: changes in 2026</div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">18:00</div>
        <div><div class="speaker-name">Roi &amp; Walter / Duo talk</div><div class="speaker-sub">Praktische personalisatie en landscapveranderingen</div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">18:20</div>
        <div><div class="speaker-name">Sharif / AI Automations</div><div class="speaker-sub">Dashboarding, AI workflows en meer</div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">18:50</div>
        <div><div class="speaker-name">Maurits van Schooneveld / CM.com</div><div class="speaker-sub">Agentic AI, personalisatie op schaal en CM.com visie <span style="color:var(--lime);font-size:11px">extern</span></div></div>
      </div>
      <div class="speaker-row">
        <div class="time-badge">19:15</div>
        <div><div class="speaker-name">Borrel en netwerken</div><div class="speaker-sub">Vrij netwerken tot 21:00</div></div>
      </div>
    </div>
    <div class="nav">
      <button class="btn" id="prev3">Vorige</button>
      <div class="nav-dots" id="dots3"></div>
      <button class="btn btn-primary" id="next3">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 4 -->
  <div class="slide" id="s4">
    <div class="tag">Editie 02 / B2B Uitkomsten</div>
    <div class="big">Wat<br><span>Leerden</span><br>We</div>
    <div class="divider"></div>
    <div class="two-col">
      <div>
        <div class="section-head">Sterktes</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Sterk thema</strong>: "Scale or Soul" prikkelend en onderscheidend</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Externe spreker Maurits</strong> (CM.com) gaf extra geloofwaardigheid</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Intern talent</strong> zichtbaar gemaakt: Roi, Walter, Sharif</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>B2B doelgroep</strong> goed bereikt via LinkedIn outreach</div></div>
      </div>
      <div>
        <div class="section-head">Te verbeteren</div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">4 sprekers op een avond is veel: tempo aanpassen</div></div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Interactief moment was gewenst maar niet volledig ingevuld</div></div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Leads vastleggen na afloop: geen structuur</div></div>
        <div class="outcome-item"><div class="dot-red"></div><div class="outcome-text">Event recap en content hergebruik beter inrichten</div></div>
      </div>
    </div>
    <div class="highlight-box" style="margin-top:16px">
      <div class="hl-title">Key learning B2B</div>
      <div class="hl-body">Het duo-format (Roi &amp; Walter) werkte goed: variatie in format houdt de avond levendig. Thema-formulering met een spanningsveld trekt meer interesse dan een beschrijvend thema.</div>
    </div>
    <div class="nav">
      <button class="btn" id="prev4">Vorige</button>
      <div class="nav-dots" id="dots4"></div>
      <button class="btn btn-primary" id="next4">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 5 -->
  <div class="slide" id="s5">
    <div class="tag">Mee te nemen / Volgende editie</div>
    <div class="big">Key<br><span>Learnings</span></div>
    <div class="divider"></div>
    <div class="two-col" style="margin-top:4px">
      <div>
        <div class="learning-card" style="margin-bottom:14px">
          <div class="learning-num">01</div>
          <div class="learning-title">Betere registratie flow</div>
          <div class="flow-steps" style="margin-top:10px">
            <div class="flow-step">
              <div class="flow-line-wrap"><div class="flow-dot"></div><div class="flow-line"></div></div>
              <div class="flow-content"><div class="flow-title">Aanmelding</div><div class="flow-sub">Gelijk een automatische bevestigingsmail</div></div>
            </div>
            <div class="flow-step">
              <div class="flow-line-wrap"><div class="flow-dot"></div><div class="flow-line"></div></div>
              <div class="flow-content"><div class="flow-title">Na 1 week</div><div class="flow-sub">S&amp;S reminder mail via HubSpot</div></div>
            </div>
            <div class="flow-step">
              <div class="flow-line-wrap"><div class="flow-dot"></div></div>
              <div class="flow-content"><div class="flow-title">Na het event</div><div class="flow-sub">Iedereen een belletje of mailtje als follow-up</div></div>
            </div>
          </div>
        </div>
        <div class="learning-card">
          <div class="learning-num">02</div>
          <div class="learning-title">Eerder plannen</div>
          <div class="learning-body" style="margin-top:6px">Event staat nu pas na het vorige event vast, waardoor de uitnodiging pas 3 tot 4 weken van tevoren verstuurd kan worden. Doel: minimaal 8 weken vooruit plannen zodat de flow eerder kan starten.</div>
        </div>
      </div>
      <div>
        <div class="learning-card" style="margin-bottom:14px">
          <div class="learning-num">03</div>
          <div class="learning-title">Echt interactief maken</div>
          <div class="learning-body" style="margin-top:6px">Mensen iets van waarde meegeven, niet alleen informatie. Denk aan een hands-on sessie: een agent bouwen, skills opzetten, een Claude tour, of een live demo gecombineerd met een inhoudelijk thema. Een echte experience trekt meer mensen en zorgt voor betere mond-tot-mondreclame.</div>
        </div>
        <div class="learning-card">
          <div class="learning-num">04</div>
          <div class="learning-title">Format variatie</div>
          <div class="learning-body" style="margin-top:6px">Duo-talks en interactieve sessies werken beter dan losse informatieve sprekers achter elkaar. Meer afwisseling in format per editie inbouwen.</div>
        </div>
      </div>
    </div>
    <div class="nav">
      <button class="btn" id="prev5">Vorige</button>
      <div class="nav-dots" id="dots5"></div>
      <button class="btn btn-primary" id="next5">Volgende</button>
    </div>
  </div>


  <!-- SLIDE 6 -->
  <div class="slide" id="s6">
    <div class="tag">Meeting Aantekeningen / Volgende editie</div>
    <div class="big">Uit de<br><span>Meeting</span></div>
    <div class="divider"></div>
    <div class="two-col" style="margin-top:4px">
      <div>
        <div class="section-head">Format en programmering</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Spreker als promotie:</strong> wie er spreekt direct inzetten als marketinghaak voor registraties</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Industriegenoten:</strong> publiek wil van peers horen, niet van S&amp;S zelf</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Interactieve sessie:</strong> agent bouwen, Claude skill opzetten, live demo. Echt iets van waarde meegeven</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Ritme:</strong> 1x per 8 weken mogelijk beter dan maandelijks</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Datum volgende editie:</strong> Donderdag 28 mei 2026</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Toekomst:</strong> buiten, B Amsterdam of op een boot</div></div>
      </div>
      <div>
        <div class="section-head">Partners en sfeer</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Concurrenten en collega's:</strong> ook potentiele partners. Bewust uitnodigen</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Goed eten en drinken:</strong> restaurant als partner betrekken dat wil promoten</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>DJ na afloop:</strong> sfeer en doorloop na programma verlengen</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Spreker zoeken:</strong> iemand die echt voorloopt op Claude en AI agents, een echte autoriteit</div></div>
        <div class="section-head" style="margin-top:16px">Infrastructuur</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Mailing flow bouwen via HubSpot.</strong> Prio 1 naast spreker.</div></div>
      </div>
    </div>
    <div class="nav">
      <button class="btn" id="prev6">Vorige</button>
      <div class="nav-dots" id="dots6"></div>
      <button class="btn btn-primary" id="next6">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 7 -->
  <div class="slide" id="s7">
    <div class="tag">Actieplan / To-do lijst</div>
    <div class="big">To-Do<br><span>28 Mei</span></div>
    <div class="divider"></div>
    <div class="two-col" style="margin-top:4px">
      <div>
        <div class="section-head">Prio 1: Nu regelen</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Spreker bevestigen</strong> en direct inzetten als promotie</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Onderwerp vastprikken:</strong> Claude skills, AI agents, copilot of infra</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>HubSpot mailing flow</strong> bouwen: aanmelding, reminder na 1 week, follow-up na event</div></div>
        <div class="section-head" style="margin-top:14px">Prio 2: Voor 15 mei</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text">Locatie vastleggen + restaurant partner benaderen</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text">Registratiepagina live + outreach starten</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text">DJ of afterparty invullen</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text">Interactieve sessie uitwerken: format en benodigdheden</div></div>
      </div>
      <div>
        <div class="section-head">Shortlist sprekers (11)</div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Stephanie Visser / Microsoft</strong> Copilot lead, AI agents en MCP. World Summit AI Amsterdam. <a href="https://www.linkedin.com/in/stephanievisser/" target="_blank" style="color:var(--lime);font-size:11px">LinkedIn</a></div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Victor Knaap / Monks</strong> CEO EMEA, AI marketing pionier, TuesdAI host Amsterdam. <a href="https://www.linkedin.com/in/victorknaap/" target="_blank" style="color:var(--lime);font-size:11px">LinkedIn</a></div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Funs Jacobs / Band of Insiders</strong> Founder na Monks. Applied AI, culture &amp; tech, jury One Show 2026. <a href="https://www.linkedin.com/in/funsj/" target="_blank" style="color:var(--lime);font-size:11px">LinkedIn</a></div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Jesse van Doren</strong> Applied AI, business use cases en strategie. Veel keynote ervaring.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Maarten Sukel</strong> Auteur "De AI-revolutie". Toegankelijk, brede doelgroep, concrete voorbeelden.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Rik Vera</strong> NL/BE. Future of tech + business, inspirerend profiel. Goed als opener of afsluiter.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Jim Stolze</strong> OG NL AI scene. Combineert beleid, business en praktijk. Hoge credibiliteit.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Laurens Vreekamp</strong> Startup/operator kant van AI. Hands-on, minder theorie, direct toepasbaar.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Bas Godska</strong> Specialist AI in sales en outbound. Relevant voor S&amp;S doelgroep, concrete playbooks.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Ton Wesseling</strong> Growth en experimentation. Brug tussen AI en meetbare groei voor B2B publiek.</div></div>
        <div class="outcome-item"><div class="dot-lime"></div><div class="outcome-text"><strong>Steven van Belleghem</strong> NL/BE. AI + CX, internationaal thought leader, goed voor gemengd publiek.</div></div>
      </div>
    </div>
    <div class="nav">
      <button class="btn" id="prev7">Vorige</button>
      <div class="nav-dots" id="dots7"></div>
      <button class="btn btn-primary" id="next7">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 8 -->
  <div class="slide" id="s8" style="padding:40px 48px;overflow-y:auto">
    <div class="tag">Sprekers / Shortlist 28 Mei</div>
    <div class="big">Sprekers<br><span>Shortlist</span></div>
    <div class="divider"></div>

    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px;align-items:center">
      <div class="sl-pill active" onclick="slFilter('all',this)">Alle</div>
      <div class="sl-pill" onclick="slFilter('tech',this)">Applied AI</div>
      <div class="sl-pill" onclick="slFilter('biz',this)">Strategie</div>
      <div class="sl-pill" onclick="slFilter('insp',this)">Inspirerend</div>
      <div class="sl-pill" onclick="slFilter('sales',this)">Sales / Outbound</div>
      <div class="sl-pill" onclick="slFilter('growth',this)">Growth</div>
      <div class="sl-pill" onclick="slFilter('cx',this)">CX</div>
      <span id="sl-fav-count" style="font-family:'DM Mono',monospace;font-size:10px;color:#666;margin-left:auto"></span>
    </div>

    <div class="section-head" style="margin-bottom:8px">Bevestigd in shortlist</div>
    <div class="sl-grid" id="sl-confirmed">
      <div class="sl-card" data-cats="tech biz">
        <div class="sl-top"><div><div class="sl-name">Stephanie Visser</div><div class="sl-co">Microsoft / Copilot Lead</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-tech">Applied AI</span><span class="sl-badge b-biz">MCP / Agents</span></div>
        <div class="sl-desc">AI agents en Model Context Protocol. Keynote World Summit AI Amsterdam. Technisch sterk en toegankelijk.</div>
        <a href="https://www.linkedin.com/in/stephanievisser/" target="_blank" class="sl-link">LinkedIn</a>
      </div>
      <div class="sl-card" data-cats="biz insp">
        <div class="sl-top"><div><div class="sl-name">Victor Knaap</div><div class="sl-co">Monks / CEO EMEA</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-biz">AI Marketing</span><span class="sl-badge b-insp">Thought Leader</span></div>
        <div class="sl-desc">CEO EMEA Monks. Host TuesdAI Amsterdam. Sterk verhaal over AI-transformatie voor bureau en klant.</div>
        <a href="https://www.linkedin.com/in/victorknaap/" target="_blank" class="sl-link">LinkedIn</a>
      </div>
      <div class="sl-card" data-cats="tech biz insp">
        <div class="sl-top"><div><div class="sl-name">Funs Jacobs</div><div class="sl-co">Band of Insiders / Founder</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-tech">Applied AI</span><span class="sl-badge b-insp">Culture + Tech</span></div>
        <div class="sl-desc">Founder na Monks. Schrijft over AI, gaming en human behavior. Jury Creative Use of AI, One Show 2026.</div>
        <a href="https://www.linkedin.com/in/funsj/" target="_blank" class="sl-link">LinkedIn</a>
      </div>
    </div>

    <div class="section-head" style="margin-top:16px;margin-bottom:8px">Aanbevolen toevoegingen</div>
    <div class="sl-grid" id="sl-suggested">
      <div class="sl-card" data-cats="biz tech">
        <div class="sl-top"><div><div class="sl-name">Jesse van Doren</div><div class="sl-co">Applied AI / Strategie</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-biz">Business Cases</span><span class="sl-badge b-tech">Applied AI</span></div>
        <div class="sl-desc">Sterk op applied AI, business use cases en strategie. Veel keynote ervaring. Goed voor bedrijven die AI willen implementeren.</div>
      </div>
      <div class="sl-card" data-cats="biz insp">
        <div class="sl-top"><div><div class="sl-name">Maarten Sukel</div><div class="sl-co">Auteur / AI Spreker</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-insp">Brede doelgroep</span><span class="sl-badge b-biz">Toegankelijk</span></div>
        <div class="sl-desc">Auteur "De AI-revolutie". Concrete voorbeelden, toegankelijk voor gemengd publiek.</div>
      </div>
      <div class="sl-card" data-cats="insp biz">
        <div class="sl-top"><div><div class="sl-name">Rik Vera</div><div class="sl-co">Nexxworks / NL-BE</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-insp">Future of Tech</span><span class="sl-badge b-biz">Business</span></div>
        <div class="sl-desc">Future of tech + business. NL/BE. Inspirerend profiel, sterk als opener of afsluiter.</div>
      </div>
      <div class="sl-card" data-cats="biz tech insp">
        <div class="sl-top"><div><div class="sl-name">Jim Stolze</div><div class="sl-co">AI Spreker / OG NL</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-biz">Beleid</span><span class="sl-badge b-tech">Praktijk</span></div>
        <div class="sl-desc">OG in de NL AI scene. Combineert beleid, business en praktijk. Hoge credibiliteit bij zakelijke doelgroep.</div>
      </div>
      <div class="sl-card" data-cats="tech biz">
        <div class="sl-top"><div><div class="sl-name">Laurens Vreekamp</div><div class="sl-co">Startup / Operator</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-tech">Hands-on</span><span class="sl-badge b-biz">Operator</span></div>
        <div class="sl-desc">Startup/operator kant van AI. Hands-on, minder theorie. Directe tegenhanger voor inspirerende keynotes.</div>
      </div>
      <div class="sl-card" data-cats="sales biz">
        <div class="sl-top"><div><div class="sl-name">Bas Godska</div><div class="sl-co">AI in Sales / Outbound</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-sales">Sales AI</span><span class="sl-badge b-biz">Outbound</span></div>
        <div class="sl-desc">Specialist AI in sales en outbound. Relevant voor S&amp;S doelgroep. Concrete playbooks, weinig theorie.</div>
      </div>
      <div class="sl-card" data-cats="growth biz">
        <div class="sl-top"><div><div class="sl-name">Ton Wesseling</div><div class="sl-co">Online Dialogue / CRO</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-growth">Growth</span><span class="sl-badge b-biz">Experimentation</span></div>
        <div class="sl-desc">Growth en experimentation. Brug tussen AI en meetbare groei. Sterk voor B2B publiek.</div>
      </div>
      <div class="sl-card" data-cats="cx insp biz">
        <div class="sl-top"><div><div class="sl-name">Steven van Belleghem</div><div class="sl-co">Auteur / NL-BE</div></div><span class="sl-star" onclick="slStar(this)">★</span></div>
        <div><span class="sl-badge b-cx">AI + CX</span><span class="sl-badge b-insp">Thought Leader</span></div>
        <div class="sl-desc">AI en customer experience. NL/BE. Meerdere boeken, internationaal bekend. Goed voor gemengd marketeers/business publiek.</div>
      </div>
    </div>

    <div class="nav" style="margin-top:20px">
      <button class="btn" id="prev8">Vorige</button>
      <div class="nav-dots" id="dots8"></div>
      <button class="btn btn-primary" id="next8">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 9 -->
  <div class="slide" id="s9">
    <div class="tag">Editie 03 / Brainstorm</div>
    <div class="big">Volgend<br><span>Event</span></div>
    <div class="divider"></div>
    <div class="sub" style="margin-bottom:16px">Scherpe thema's voor 28 mei. Selecteer een richting of voeg eigen idee toe.</div>
    <div class="brainstorm-grid">
      <div class="bs-card" data-topic="Bouw je eigen AI agent" onclick="toggleTopic(this)">
        <div class="bs-title">Bouw je eigen AI agent</div>
        <div class="bs-body">Hands-on avond: iedereen bouwt live een werkende agent. Claude, tools, MCP. Meenemen wat je die avond maakt.</div>
      </div>
      <div class="bs-card" data-topic="AI Outbound: van lijst naar deal" onclick="toggleTopic(this)">
        <div class="bs-title">AI Outbound: van lijst naar deal</div>
        <div class="bs-body">Hoe de beste B2B teams nu prospecteren, personaliseren en converteren met AI. Concrete playbooks, geen theorie.</div>
      </div>
      <div class="bs-card" data-topic="De AI-stack van morgen" onclick="toggleTopic(this)">
        <div class="bs-title">De AI-stack van morgen</div>
        <div class="bs-body">Welke tools overleven, welke verdwijnen? Hoe bouw je infrastructuur die niet over 6 maanden verouderd is?</div>
      </div>
      <div class="bs-card" data-topic="Wie neemt de beslissing: jij of het model?" onclick="toggleTopic(this)">
        <div class="bs-title">Wie neemt de beslissing?</div>
        <div class="bs-body">AI in je sales-, marketing- en ops-proces. Waar laat je het model beslissen, en waar niet? Cases van echte bedrijven.</div>
      </div>
    </div>
    <div style="margin-top:16px">
      <div class="section-head">Eigen idee toevoegen</div>
      <div style="display:flex;gap:10px">
        <input type="text" id="idea-input" placeholder="Jouw thema-idee..." onkeydown="if(event.key==='Enter')addIdea()">
        <button class="btn btn-primary" onclick="addIdea()" style="white-space:nowrap;padding:0 18px">Voeg toe</button>
      </div>
      <div class="ideas-list" id="ideas-list"></div>
    </div>
    <div class="nav">
      <button class="btn" id="prev9">Vorige</button>
      <div class="nav-dots" id="dots9"></div>
      <button class="btn btn-primary" id="next9">Volgende</button>
    </div>
  </div>

  <!-- SLIDE 10: CHECKLIST -->
  <div class="slide" id="s10">
    <div class="tag">28 Mei 2026 / Checklist</div>
    <div class="big">Prio<br><span>Checklist</span></div>
    <div class="divider"></div>
    <div class="sub" style="margin-bottom:20px">Vink af wat gedaan is. Volgorde is prioriteit.</div>
    <div class="checklist-grid">

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">01</div>
          <div class="check-title">Spreker rondkrijgen</div>
          <div class="check-sub">Wie spreekt bepaalt het verhaal en de promotie. Dit is prio 1.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">02</div>
          <div class="check-title">Onderwerp vaststellen</div>
          <div class="check-sub">Scherp thema kiezen op basis van spreker en doelgroep.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">03</div>
          <div class="check-title">LinkedIn event opzetten</div>
          <div class="check-sub">Event aanmaken, spreker en S&amp;S als host, registratielink klaarzetten.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">04</div>
          <div class="check-title">Infrastructuur opzetten</div>
          <div class="check-sub">LI + Email + HubSpot flow: bevestiging bij aanmelding, week van tevoren, dag van tevoren.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">05</div>
          <div class="check-title">DJ regelen</div>
          <div class="check-sub">Afterparty sfeer. DJ boeken die past bij het publiek en de avond.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">06</div>
          <div class="check-title">Catering regelen</div>
          <div class="check-sub">Gezond en hip eten, champagne en drankjes. Restaurant betrekken dat wil promoten.</div>
        </div>
      </div>

      <div class="check-item" onclick="toggleCheck(this)" style="grid-column:1/-1">
        <div class="check-box"><span class="check-mark">✓</span></div>
        <div class="check-content">
          <div class="check-num">07</div>
          <div class="check-title">Continu flow updaten</div>
          <div class="check-sub">Outreach en messaging aanpassen op basis van welke bedrijven zich aangemeld hebben. Personaliseren per segment.</div>
        </div>
      </div>

    </div>
    <div class="nav">
      <button class="btn" id="prev10">Vorige</button>
      <div class="nav-dots" id="dots10"></div>
      <span style="font-size:10px;font-family:'DM Mono',monospace;color:#333">Einde presentatie</span>
    </div>
  </div>


</div>

<script>
const TOTAL=11; // slides s0..s10
let cur=0;
const slides=Array.from(document.querySelectorAll('.slide'));

function render(){
  slides.forEach((s,i)=>s.classList.toggle('active',i===cur));
  for(let i=0;i<TOTAL;i++){
    const d=document.getElementById('dots'+i);
    if(d)d.innerHTML=Array.from({length:TOTAL},(_,j)=>`<div class="dot${j===cur?' active':''}" style="cursor:pointer" onclick="goto(${j})"></div>`).join('');
    const p=document.getElementById('prev'+i);
    if(p)p.disabled=cur===0;
  }
}

function go(d){cur=Math.max(0,Math.min(TOTAL-1,cur+d));
function slStar(el){
  el.classList.toggle('on');
  el.closest('.sl-card').classList.toggle('sl-fav');
  const n=document.querySelectorAll('.sl-star.on').length;
  document.getElementById('sl-fav-count').textContent=n?n+' geselecteerd':'';
}
function slFilter(cat,pill){
  document.querySelectorAll('.sl-pill').forEach(p=>p.classList.remove('active'));
  pill.classList.add('active');
  document.querySelectorAll('.sl-card').forEach(c=>{
    c.style.display=(cat==='all'||c.dataset.cats.includes(cat))?'':'none';
  });
}


function toggleCheck(el){el.classList.toggle('done');}

render();}
function goto(n){cur=n;
function slStar(el){
  el.classList.toggle('on');
  el.closest('.sl-card').classList.toggle('sl-fav');
  const n=document.querySelectorAll('.sl-star.on').length;
  document.getElementById('sl-fav-count').textContent=n?n+' geselecteerd':'';
}
function slFilter(cat,pill){
  document.querySelectorAll('.sl-pill').forEach(p=>p.classList.remove('active'));
  pill.classList.add('active');
  document.querySelectorAll('.sl-card').forEach(c=>{
    c.style.display=(cat==='all'||c.dataset.cats.includes(cat))?'':'none';
  });
}


function toggleCheck(el){el.classList.toggle('done');}

render();}
function toggleTopic(el){el.classList.toggle('selected');}

function addIdea(){
  const inp=document.getElementById('idea-input');
  const val=inp.value.trim();
  if(!val)return;
  const list=document.getElementById('ideas-list');
  const item=document.createElement('div');
  item.className='idea-item';
  item.innerHTML=`<div class="dot-lime" style="width:6px;height:6px;background:var(--lime);border-radius:50%;flex-shrink:0"></div><span>${val}</span><button class="idea-remove" onclick="this.parentElement.remove()">x</button>`;
  list.appendChild(item);
  inp.value='';
}

for(let i=0;i<TOTAL;i++){
  const p=document.getElementById('prev'+i);
  const n=document.getElementById('next'+i);
  if(p)p.onclick=()=>go(-1);
  if(n)n.onclick=()=>go(1);
}


function slStar(el){
  el.classList.toggle('on');
  el.closest('.sl-card').classList.toggle('sl-fav');
  const n=document.querySelectorAll('.sl-star.on').length;
  document.getElementById('sl-fav-count').textContent=n?n+' geselecteerd':'';
}
function slFilter(cat,pill){
  document.querySelectorAll('.sl-pill').forEach(p=>p.classList.remove('active'));
  pill.classList.add('active');
  document.querySelectorAll('.sl-card').forEach(c=>{
    c.style.display=(cat==='all'||c.dataset.cats.includes(cat))?'':'none';
  });
}


function toggleCheck(el){el.classList.toggle('done');}

render();
</script>
</body>
</html>
