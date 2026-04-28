<!DOCTYPE html>  
<html lang="lt">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Šaltasis karas – Kartojimas</title>  
    <style>  
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:ital,wght@0,300;0,400;1,300&display=swap');  
  
        :root {  
            --red: #c0392b;  
            --dark-red: #922b21;  
            --cream: #f5f0e8;  
            --ink: #1a1a1a;  
            --muted: #6b6560;  
            --card-bg: #ffffff;  
            --border: #d4cec6;  
            --blue: #1a3a5c;  
            --gold: #b8860b;  
        }  
  
        * { box-sizing: border-box; margin: 0; padding: 0; }  
  
        body {  
            background: var(--cream);  
            color: var(--ink);  
            font-family: 'Source Serif 4', Georgia, serif;  
            min-height: 100vh;  
        }  
  
        header {  
            background: var(--ink);  
            color: var(--cream);  
            padding: 28px 20px 20px;  
            text-align: center;  
            border-bottom: 4px solid var(--red);  
        }  
  
        header h1 {  
            font-family: 'Playfair Display', serif;  
            font-size: 2.2rem;  
            letter-spacing: 1px;  
        }  
  
        header p {  
            font-size: 0.85rem;  
            color: #aaa;  
            margin-top: 6px;  
            font-style: italic;  
        }  
  
        .tabs {  
            display: flex;  
            overflow-x: auto;  
            background: #111;  
            border-bottom: 2px solid var(--red);  
        }  
  
        .tab {  
            flex: 1;  
            min-width: 100px;  
            padding: 12px 8px;  
            text-align: center;  
            font-size: 0.78rem;  
            color: #888;  
            cursor: pointer;  
            border: none;  
            background: none;  
            border-bottom: 3px solid transparent;  
            transition: all 0.2s;  
            white-space: nowrap;  
        }  
  
        .tab.active {  
            color: var(--cream);  
            border-bottom-color: var(--red);  
        }  
  
        .tab:hover { color: #ddd; }  
  
        .section { display: none; padding: 20px 16px 40px; }  
        .section.active { display: block; }  
  
        h2 {  
            font-family: 'Playfair Display', serif;  
            font-size: 1.35rem;  
            color: var(--red);  
            margin-bottom: 16px;  
            padding-bottom: 8px;  
            border-bottom: 1px solid var(--border);  
        }  
  
        /* FLASHCARDS */  
        .flashcard-wrap {  
            perspective: 1000px;  
            height: 220px;  
            margin-bottom: 16px;  
            cursor: pointer;  
        }  
  
        .flashcard {  
            position: relative;  
            width: 100%;  
            height: 100%;  
            transform-style: preserve-3d;  
            transition: transform 0.5s;  
        }  
  
        .flashcard.flipped { transform: rotateY(180deg); }  
  
        .card-front, .card-back {  
            position: absolute;  
            inset: 0;  
            backface-visibility: hidden;  
            border-radius: 8px;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            justify-content: center;  
            padding: 20px;  
            text-align: center;  
            box-shadow: 0 2px 12px rgba(0,0,0,0.12);  
        }  
  
        .card-front {  
            background: var(--ink);  
            color: var(--cream);  
            border-left: 5px solid var(--red);  
        }  
  
        .card-front .label {  
            font-size: 0.7rem;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            color: var(--red);  
            margin-bottom: 10px;  
        }  
  
        .card-front .question {  
            font-family: 'Playfair Display', serif;  
            font-size: 1.2rem;  
            line-height: 1.4;  
        }  
  
        .card-back {  
            background: var(--card-bg);  
            border: 2px solid var(--border);  
            border-left: 5px solid var(--gold);  
            transform: rotateY(180deg);  
            color: var(--ink);  
        }  
  
        .card-back .answer {  
            font-size: 0.95rem;  
            line-height: 1.6;  
        }  
  
        .card-back .answer strong {  
            color: var(--dark-red);  
        }  
  
        .card-hint {  
            font-size: 0.72rem;  
            color: var(--muted);  
            margin-top: 8px;  
            font-style: italic;  
        }  
  
        .card-nav {  
            display: flex;  
            gap: 12px;  
        }  
  
        .card-nav button {  
            flex: 1;  
            padding: 10px;  
            background: var(--ink);  
            color: var(--cream);  
            border: none;  
            border-radius: 6px;  
            font-size: 0.9rem;  
            cursor: pointer;  
            transition: background 0.2s;  
        }  
  
        .card-nav button:hover { background: var(--dark-red); }  
  
        .card-counter {  
            font-size: 0.8rem;  
            color: var(--muted);  
            text-align: center;  
            margin-bottom: 8px;  
        }  
  
        /* ASMENYBĖS */  
        .person-grid {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 12px;  
        }  
  
        .person-card {  
            background: var(--card-bg);  
            border-radius: 8px;  
            padding: 14px 12px;  
            border-left: 4px solid var(--red);  
            box-shadow: 0 1px 6px rgba(0,0,0,0.08);  
            cursor: pointer;  
            transition: all 0.15s;  
        }  
  
        .person-card:hover {  
            transform: translateY(-2px);  
            box-shadow: 0 4px 14px rgba(0,0,0,0.12);  
        }  
  
        .person-card.blue-side { border-left-color: var(--blue); }  
  
        .person-name {  
            font-family: 'Playfair Display', serif;  
            font-size: 0.95rem;  
            font-weight: 700;  
            margin-bottom: 4px;  
        }  
  
        .person-role {  
            font-size: 0.7rem;  
            color: var(--muted);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            margin-bottom: 8px;  
        }  
  
        .person-desc {  
            font-size: 0.8rem;  
            line-height: 1.5;  
            color: #333;  
            display: none;  
            border-top: 1px solid var(--border);  
            padding-top: 8px;  
            margin-top: 4px;  
        }  
  
        .person-card.open .person-desc { display: block; }  
  
        .side-label {  
            font-size: 0.65rem;  
            font-weight: 700;  
            text-transform: uppercase;  
            letter-spacing: 1.5px;  
            padding: 2px 7px;  
            border-radius: 3px;  
            display: inline-block;  
            margin-bottom: 6px;  
        }  
  
        .red-label { background: #fdecea; color: var(--dark-red); }  
        .blue-label { background: #e8f0f8; color: var(--blue); }  
  
        /* SĄVOKOS */  
        .savoka-list { display: flex; flex-direction: column; gap: 10px; }  
        .savoka-item {  
            background: var(--card-bg);  
            border-radius: 8px;  
            overflow: hidden;  
            box-shadow: 0 1px 5px rgba(0,0,0,0.07);  
        }  
  
        .savoka-header {  
            display: flex;  
            align-items: center;  
            justify-content: space-between;  
            padding: 13px 14px;  
            cursor: pointer;  
            background: var(--ink);  
            color: var(--cream);  
        }  
  
        .savoka-header:hover { background: #2a2a2a; }  
  
        .savoka-term {  
            font-family: 'Playfair Display', serif;  
            font-size: 1rem;  
        }  
  
        .savoka-arrow {  
            font-size: 0.8rem;  
            transition: transform 0.2s;  
            color: var(--red);  
        }  
  
        .savoka-item.open .savoka-arrow { transform: rotate(90deg); }  
  
        .savoka-body {  
            display: none;  
            padding: 12px 14px;  
            font-size: 0.87rem;  
            line-height: 1.65;  
            border-left: 3px solid var(--gold);  
            color: #2a2a2a;  
        }  
  
        .savoka-item.open .savoka-body { display: block; }  
  
        /* ĮVYKIAI */  
        .timeline { position: relative; padding-left: 22px; }  
        .timeline::before {  
            content: '';  
            position: absolute;  
            left: 7px;  
            top: 0; bottom: 0;  
            width: 2px;  
            background: var(--border);  
        }  
  
        .t-item { position: relative; margin-bottom: 18px; }  
        .t-item::before {  
            content: '';  
            position: absolute;  
            left: -17px;  
            top: 5px;  
            width: 10px; height: 10px;  
            border-radius: 50%;  
            background: var(--red);  
            border: 2px solid var(--cream);  
        }  
  
        .t-date {  
            font-size: 0.7rem;  
            font-weight: 700;  
            color: var(--red);  
            text-transform: uppercase;  
        }  
  
        .t-event {  
            font-family: 'Playfair Display', serif;  
            font-size: 0.95rem;  
            margin: 2px 0;  
        }  
  
        .t-desc {  
            font-size: 0.8rem;  
            color: var(--muted);  
        }  
  
        /* QUIZ */  
        .progress-bar {  
            height: 4px;  
            background: #ddd;  
            border-radius: 2px;  
            margin-bottom: 14px;  
            overflow: hidden;  
        }  
  
        .progress-fill {  
            height: 100%;  
            background: var(--red);  
            border-radius: 2px;  
            transition: width 0.3s;  
        }  
  
        .quiz-q {  
            background: var(--ink);  
            color: var(--cream);  
            border-radius: 8px;  
            padding: 18px;  
            font-family: 'Playfair Display', serif;  
            font-size: 1.05rem;  
            margin-bottom: 14px;  
            border-left: 5px solid var(--red);  
        }  
  
        .quiz-options { display: flex; flex-direction: column; gap: 8px; margin-bottom: 14px; }  
  
        .quiz-opt {  
            background: var(--card-bg);  
            border: 1.5px solid var(--border);  
            border-radius: 7px;  
            padding: 11px 14px;  
            font-size: 0.88rem;  
            cursor: pointer;  
            text-align: left;  
            transition: all 0.15s;  
        }  
  
        .quiz-opt:hover:not(:disabled) { border-color: var(--red); background: #fef5f4; }  
  
        .quiz-opt.correct { background: #e8f8ee; border-color: #27ae60; color: #1a6e3a; }  
        .quiz-opt.wrong { background: #fdecea; border-color: var(--red); color: var(--dark-red); }  
  
        .quiz-feedback {  
            font-size: 0.85rem;  
            padding: 10px 14px;  
            border-radius: 7px;  
            margin-bottom: 12px;  
            display: none;  
        }  
  
        .quiz-feedback.show { display: block; }  
        .quiz-feedback.ok { background: #e8f8ee; color: #1a6e3a; border: 1px solid #27ae60; }  
        .quiz-feedback.bad { background: #fdecea; color: var(--dark-red); border: 1px solid var(--red); }  
  
        .quiz-next {  
            width: 100%;  
            padding: 12px;  
            background: var(--red);  
            color: white;  
            border: none;  
            border-radius: 7px;  
            font-family: 'Playfair Display', serif;  
            font-size: 1rem;  
            cursor: pointer;  
            display: none;  
        }  
  
        .quiz-next.show { display: block; }  
  
        .quiz-score {  
            text-align: center;  
            padding: 30px 20px;  
            background: var(--ink);  
            border-radius: 10px;  
            color: var(--cream);  
            display: none;  
        }  
  
        .quiz-score.show { display: block; }  
        .quiz-score .big { font-size: 2.5rem; color: var(--gold); font-family: 'Playfair Display', serif; }  
    </style>  
</head>  
<body>  
  
<header>  
    <h1>Šaltasis karas</h1>  
    <p>Kontrolinio kartojimas • svarbiausia pažymėta raudonai</p>  
</header>  
  
<div class="tabs">  
    <button class="tab active" onclick="showTab('flashcards')">Kortelės</button>  
    <button class="tab" onclick="showTab('asmenybės')">Asmenybės</button>  
    <button class="tab" onclick="showTab('savokos')">Sąvokos</button>  
    <button class="tab" onclick="showTab('ivykiai')">Įvykiai</button>  
    <button class="tab" onclick="showTab('quiz')">Testas</button>  
</div>  
  
<!-- FLASHCARDS -->  
<div id="flashcards" class="section active">  
    <h2>Kartojimo kortelės</h2>  
    <div class="card-counter" id="fc-counter">1 / 20</div>  
    <div class="flashcard-wrap" onclick="flipCard()">  
        <div class="flashcard" id="fc">  
            <div class="card-front">  
                <div class="label">Klausimas</div>  
                <div class="question" id="fc-q"></div>  
                <div class="card-hint">Paspausk norėdamas pamatyti atsakymą</div>  
            </div>  
            <div class="card-back">  
                <div class="answer" id="fc-a"></div>  
            </div>  
        </div>  
    </div>  
    <div class="card-nav">  
        <button onclick="prevCard()">← Atgal</button>  
        <button onclick="nextCard()">Toliau →</button>  
    </div>  
</div>  
  
<!-- ASMENYBĖS -->  
<div id="asmenybės" class="section">  
    <h2>Svarbiausios asmenybės</h2>  
    <div class="person-grid" id="person-grid"></div>  
</div>  
  
<!-- SĄVOKOS -->  
<div id="savokos" class="section">  
    <h2>Pagrindinės sąvokos</h2>  
    <div class="savoka-list" id="savoka-list"></div>  
</div>  
  
<!-- ĮVYKIAI -->  
<div id="ivykiai" class="section">  
    <h2>Chronologija</h2>  
    <div class="timeline" id="timeline"></div>  
</div>  
  
<!-- QUIZ -->  
<div id="quiz" class="section">  
    <h2>Žinių patikrinimas</h2>  
    <div class="progress-bar"><div class="progress-fill" id="quiz-prog"></div></div>  
    <div id="quiz-main">  
        <div class="quiz-q" id="quiz-q"></div>  
        <div class="quiz-options" id="quiz-opts"></div>  
        <div class="quiz-feedback" id="quiz-fb"></div>  
        <button class="quiz-next" id="quiz-next" onclick="nextQuiz()">Kitas klausimas →</button>  
    </div>  
    <div class="quiz-score" id="quiz-score">  
        <h3>Rezultatas</h3>  
        <div class="big" id="quiz-big"></div>  
        <p id="quiz-msg"></p>  
        <button class="quiz-restart" onclick="restartQuiz()">Kartoti iš naujo</button>  
    </div>  
</div>  
  
<script>  
// === DUOMENYS (visi palikti originalūs) ===  
const flashcards = [  
  { q: "Kas yra Šaltasis karas?", a: "Ideologinė, politinė ir ekonominė konkurencija tarp JAV (kapitalizmas) ir SSRS (komunizmas) po II PK. Tiesioginių karinių susirėmimų tarp šalių nebuvo." },  
  { q: "Kas buvo J. Stalinas?", a: "<strong>SSRS CK pirmasis sekretorius</strong>. Valdė 1924–1953 m. Represijos, GULAG'ai, kolektyvizacija, asmens kultas. Mirė 1953 m. – tada baigėsi I Šaltojo karo etapas." },  
  { q: "Kas buvo N. Chruščiovas?", a: "<strong>SSRS vadovas po Stalino</strong>. Destalinizacija, GULAG'ų panaikinimas, santykių su JAV atkūrimas ir sugriovimas (Kubos krizė). Mėgo kukurūzus." },  
  { q: "Kas buvo L. Brežnevas?", a: "<strong>SSRS vadovas 1964–1982</strong>. \"Sąstingis\" – reformų sustabdymas, ekonominė krizė, Prahos pavasario malšinimas, karas Afganistane, politbiuro senėjimas." },  
  { q: "Kas buvo M. Gorbačiovas?", a: "<strong>Paskutinis SSRS vadovas</strong> (nuo 1985 m.). Perestroika (pertvarka) ir glasnost (atvirumo politika). Šaltojo karo pabaiga. 1990 m. Nobelio taikos premija. SSRS žlugimas 1991 m." },  
  { q: "Kas buvo H. Trumenas?", a: "<strong>JAV prezidentas</strong>, priėmė Maršalo planą – 13 mlrd. dolerių ekonominė pagalba Europai po II PK. Trumeno doktrina – JAV užsienio politikos kursas." },  
  { q: "Kas buvo D. Kenedis (JFK)?", a: "<strong>JAV prezidentas 1961–1963</strong>. Kova prieš komunizmą, kosmoso lenktynės, Kubos krizė. Nužudytas 1963 m." },  
  { q: "Kas buvo R. Niksonas?", a: "<strong>JAV prezidentas 1969–1974</strong>. Gerinami santykiai su SSRS ir Kinija, pasitraukimas iš Vietnamo. Atsistatydino dėl Vatergeito skandalo 1974 m." },  
  { q: "Kas yra Trumeno doktrina?", a: "JAV užsienio politikos principas: <strong>remti laisvas tautas, kurioms gresia komunistinė ekspansija</strong>. Pagrindas Maršalo planui ir NATO." },  
  { q: "Kas yra Maršalo planas?", a: "1947 m. <strong>13 mlrd. dolerių JAV ekonominė pagalba</strong> Vakarų Europai atstatyti po II PK. SSRS uždraudė Rytų Europai šią pagalbą priimti." },  
  { q: "Kas yra geležinė uždanga?", a: "W. Čerčelio 1946 m. vartota metafora: <strong>simbolinė riba, skyrusi komunistinę Rytų Europą nuo demokratinių Vakarų</strong>." },  
  { q: "Kas yra NATO?", a: "<strong>Šiaurės Atlanto gynybinis aljansas</strong>, įkurtas 1949 m. JAV, D. Britanija, Prancūzija ir kt. Vakarų blokas. Atsvara – Varšuvos paktas (1955 m.)." },  
  { q: "Kas yra Varšuvos paktas?", a: "<strong>SSRS vadovaujamas karinis aljansas</strong>, įkurtas 1955 m. kaip atsvara NATO. Vienijo socialistines valstybes." },  
  { q: "Kas yra Perestroika?", a: "M. Gorbačiovo 1985–1991 m. <strong>ekonominių, socialinių ir politinių reformų programa</strong> SSRS. Faktiškai paspartino jos žlugimą." },  
  { q: "Kubos krizė – kada ir kas?", a: "<strong>1962 m.</strong> SSRS norėjo Kuboje dislokuoti atomines raketas. JAV (Kenedis) reikalavo jas pašalinti. Pasaulis arčiausiai III PK." },  
  { q: "Berlyno siena – kada pastatyta ir kada griuvo?", a: "Pastatyta <strong>1961 m.</strong> – skyrė Rytų ir Vakarų Berlyną. Nugriuvo <strong>1989 m. lapkritį</strong>." },  
  { q: "Kada ir kas paskelbė Lietuvos nepriklausomybę?", a: "<strong>1990 m. kovo 11 d.</strong> – Lietuva pirmoji iš sovietinių respublikų paskelbė atsiskyrimą nuo SSRS." },  
  { q: "Kas yra Homo sovieticus?", a: "Komunistinės santvarkos išugdyto žmogaus tipas: <strong>visiškas paklusnumas valdžiai, asmeninio mąstymo atsisakymas, kolektyvizmas</strong>." },  
  { q: "Kosmoso lenktynės – pagrindiniai pasiekimai?", a: "SSRS: Sputnik 1957 m., Gagarin 1961 m. JAV: Armstrongas Mėnulyje <strong>1969 m. liepos 20 d.</strong> – JAV pergalė." },  
  { q: "Kada oficialiai žlugo SSRS?", a: "<strong>1991 m. gruodžio 26 d.</strong> Gorbačiovas atsistatydino gruodžio 25 d." }  
];  
  
const persons = [  
  { name: "J. Stalinas", role: "SSRS vadovas 1924–1953", side: "red", desc: "GULAG'ai, represijos, kolektyvizacija, asmens kultas. Mirė 1953 m." },  
  { name: "N. Chruščiovas", role: "SSRS vadovas 1953–1964", side: "red", desc: "Destalinizacija, kukurūzai, Budapešto revoliucijos malšinimas, Kubos krizė." },  
  { name: "L. Brežnevas", role: "SSRS vadovas 1964–1982", side: "red", desc: "\"Sąstingis\", Prahos pavasario malšinimas, karas Afganistane." },  
  { name: "M. Gorbačiovas", role: "SSRS vadovas 1985–1991", side: "red", desc: "Perestroika, glasnost, Šaltojo karo pabaiga, SSRS žlugimas 1991 m." },  
  { name: "H. Trumenas", role: "JAV prezidentas 1945–1953", side: "blue", desc: "Trumeno doktrina, Maršalo planas (13 mlrd. $)." },  
  { name: "D. Kenedis (JFK)", role: "JAV prezidentas 1961–1963", side: "blue", desc: "Kubos krizė, kosmoso lenktynės. Nužudytas 1963 m." },  
  { name: "R. Niksonas", role: "JAV prezidentas 1969–1974", side: "blue", desc: "Santykių su SSRS ir Kinija gerinimas, pasitraukimas iš Vietnamo." },  
  { name: "L. Valensa", role: "Lenkija – \"Solidarumas\"", side: "blue", desc: "Gdansko uosto darbininkų lyderis, įkūrė pirmą nepriklausomą profsąjungą Rytų bloke." },  
  { name: "V. Landsbergis", role: "Lietuva – Sąjūdžio lyderis", side: "blue", desc: "Sąjūdžio lyderis. 1990 m. kovo 11 d. pasirašė Nepriklausomybės atkūrimo aktą." },  
  { name: "J. Paulius II", role: "Popiežius 1978–2005", side: "blue", desc: "Pirmasis lenkų kilmės popiežius. Morali parama kovai prieš komunizmą." }  
];  
  
const savokas = [  
  { term: "Šaltasis karas", def: "Ideologinė, politinė ir ekonominė konfrontacija tarp JAV ir SSRS po II PK (1946–1991). Tiesioginio karo nebuvo." },  
  { term: "Geležinė uždanga", def: "W. Čerčelio 1946 m. metafora – simbolinė siena tarp demokratinių Vakarų ir komunistinės Rytų Europos." },  
  { term: "Trumeno doktrina", def: "JAV politika remti laisvas tautas, kurioms gresia komunistinė ekspansija." },  
  { term: "Maršalo planas", def: "1947 m. JAV ekonominė pagalba (13 mlrd. $) Vakarų Europai. SSRS uždraudė Rytų Europai ją priimti." },  
  { term: "NATO", def: "Šiaurės Atlanto gynybinis aljansas, įkurtas 1949 m. Vakarų demokratijų karinis blokas." },  
  { term: "Varšuvos paktas", def: "1955 m. SSRS vadovaujamas karinis aljansas – atsvara NATO." },  
  { term: "Karibų (Kubos) krizė", def: "1962 m. – pavojingiausias Šaltojo karo momentas. SSRS norėjo dislokuoti raketas Kuboje." },  
  { term: "Perestroika / Pertvarka", def: "Gorbačiovo 1985–1991 m. reformų programa, kuri galiausiai paspartino SSRS žlugimą." },  
  { term: "Homo sovieticus", def: "Komunistinės santvarkos išugdyto žmogaus tipas: paklusnumas, kolektyvizmas, asmeninio mąstymo atsisakymas." },  
  { term: "\"Solidarumas\"", def: "1980 m. Lenkijoje įkurta pirmoji nepriklausoma profsąjunga Rytų bloke." },  
  { term: "Sąjūdis", def: "1988 m. Lietuvoje susikūręs judėjimas už nepriklausomybę. Vadovas – V. Landsbergis." }  
];  
  
const events = [  
  { date: "1945", event: "Jaltos konferencija", desc: "Rytų Europa atiduota SSRS įtakai." },  
  { date: "1946", event: "Čerčelio \"geležinės uždangos\" kalba", desc: "Oficiali Šaltojo karo pradžia." },  
  { date: "1947", event: "Maršalo planas ir Trumeno doktrina", desc: "JAV ekonominė pagalba Vakarų Europai." },  
  { date: "1948–49", event: "Berlyno blokada", desc: "SSRS blokuoja Vakarų Berlyną." },  
  { date: "1949", event: "NATO įkurtas", desc: "Vakarų karinis blokas." },  
  { date: "1955", event: "Varšuvos paktas", desc: "Rytų bloko karinis aljansas." },  
  { date: "1961", event: "Berlyno siena", desc: "Pastatyta 1961 m., nugriuvo 1989 m." },  
  { date: "1962", event: "Kubos krizė", desc: "Pasaulis arčiausiai branduolinio karo." },  
  { date: "1985", event: "Gorbačiovas – SSRS vadovas", desc: "Pradeda Perestroiką ir glasnost." },  
  { date: "1989 11", event: "Berlyno sienos griūtis", desc: "Rytų bloko žlugimo simbolis." },  
  { date: "1990 03 11", event: "Lietuvos nepriklausomybė", desc: "Pirmoji SSRS respublika, paskelbusi atsiskyrimą." },  
  { date: "1991 12 26", event: "SSRS oficialiai panaikinta", desc: "Šaltojo karo pabaiga." }  
];  
  
const quizData = [  
  { q: "Kuris SSRS vadovas pradėjo destalinizacijos politiką?", opts: ["J. Stalinas", "N. Chruščiovas", "L. Brežnevas", "M. Gorbačiovas"], ans: 1 },  
  { q: "Ką reiškia Trumeno doktrina?", opts: ["Pagalba SSRS atkurti", "JAV politika sulaikyti komunizmą", "Atominių ginklų programa", "Vokietijos padalijimas"], ans: 1 },  
  { q: "Kiek dolerių sudarė Maršalo planas?", opts: ["3 mlrd.", "13 mlrd.", "130 mlrd.", "1,3 mlrd."], ans: 1 },  
  { q: "Kada nugriuvo Berlyno siena?", opts: ["1985 m.", "1987 m.", "1989 m.", "1991 m."], ans: 2 },  
  { q: "Kas buvo pirmoji SSRS respublika, paskelbusi nepriklausomybę?", opts: ["Estija", "Latvija", "Ukraina", "Lietuva"], ans: 3 },  
  { q: "Kas yra perestroika?", opts: ["SSRS valdymo reforma 1985–1991 m.", "Stalino represijų sistema", "Karinis aljansas", "Partijos kongresas"], ans: 0 },  
  { q: "Kubos krizė įvyko:", opts: ["1956 m.", "1960 m.", "1962 m.", "1965 m."], ans: 2 },  
  { q: "Kas vadovavo Sąjūdžiui Lietuvoje?", opts: ["A. Brazauskas", "V. Landsbergis", "L. Valensa", "B. Jelcinas"], ans: 1 },  
  { q: "Kada oficialiai panaikinta SSRS?", opts: ["1989 12 26", "1990 03 11", "1991 08 19", "1991 12 26"], ans: 3 }  
];  
  
// STATE  
let fcIdx = 0;  
let quizIdx = 0;  
let quizScore = 0;  
let quizAnswered = false;  
  
function showTab(id) {  
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));  
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));  
      
    document.getElementById(id).classList.add('active');  
      
    const tabs = document.querySelectorAll('.tab');  
    tabs.forEach(tab => {  
        if (tab.getAttribute('onclick').includes(id)) {  
            tab.classList.add('active');  
        }  
    });  
}  
  
// FLASHCARDS  
function renderCard() {  
    const c = flashcards[fcIdx];  
    document.getElementById('fc-q').innerHTML = c.q;  
    document.getElementById('fc-a').innerHTML = c.a;  
    document.getElementById('fc-counter').textContent = `${fcIdx + 1} / ${flashcards.length}`;  
    document.getElementById('fc').classList.remove('flipped');  
}  
  
function flipCard() {  
    document.getElementById('fc').classList.toggle('flipped');  
}  
  
function nextCard() {  
    fcIdx = (fcIdx + 1) % flashcards.length;  
    renderCard();  
}  
  
function prevCard() {  
    fcIdx = (fcIdx - 1 + flashcards.length) % flashcards.length;  
    renderCard();  
}  
  
// ASMENYBĖS  
function renderPersons() {  
    const container = document.getElementById('person-grid');  
    container.innerHTML = '';  
    persons.forEach(p => {  
        const div = document.createElement('div');  
        div.className = `person-card ${p.side === 'blue' ? 'blue-side' : ''}`;  
        div.innerHTML = `  
            <div class="side-label ${p.side === 'red' ? 'red-label' : 'blue-label'}">${p.side === 'red' ? 'SSRS' : 'Vakarai / LT'}</div>  
            <div class="person-name">${p.name}</div>  
            <div class="person-role">${p.role}</div>  
            <div class="person-desc">${p.desc}</div>  
            <div class="person-toggle" style="font-size:0.75rem; color:var(--red); margin-top:6px;">▼ plačiau</div>  
        `;  
        div.onclick = () => {  
            div.classList.toggle('open');  
            const toggle = div.querySelector('.person-toggle');  
            toggle.textContent = div.classList.contains('open') ? '▲ uždaryti' : '▼ plačiau';  
        };  
        container.appendChild(div);  
    });  
}  
  
// SĄVOKOS  
function renderSavokas() {  
    const container = document.getElementById('savoka-list');  
    container.innerHTML = '';  
    savokas.forEach((s, i) => {  
        const div = document.createElement('div');  
        div.className = 'savoka-item';  
        div.innerHTML = `  
            <div class="savoka-header" onclick="this.parentElement.classList.toggle('open')">  
                <span class="savoka-term">${s.term}</span>  
                <span class="savoka-arrow">▶</span>  
            </div>  
            <div class="savoka-body">${s.def}</div>  
        `;  
        container.appendChild(div);  
    });  
}  
  
// ĮVYKIAI  
function renderEvents() {  
    const container = document.getElementById('timeline');  
    container.innerHTML = '';  
    events.forEach(e => {  
        const div = document.createElement('div');  
        div.className = 't-item';  
        div.innerHTML = `  
            <div class="t-date">${e.date}</div>  
            <div class="t-event">${e.event}</div>  
            <div class="t-desc">${e.desc}</div>  
        `;  
        container.appendChild(div);  
    });  
}  
  
// QUIZ  
function renderQuiz() {  
    if (quizIdx >= quizData.length) {  
        document.getElementById('quiz-main').style.display = 'none';  
        const scoreEl = document.getElementById('quiz-score');  
        scoreEl.classList.add('show');  
        document.getElementById('quiz-big').textContent = `${quizScore} / ${quizData.length}`;  
        const pct = Math.round((quizScore / quizData.length) * 100);  
        document.getElementById('quiz-msg').textContent = pct >= 80 ? '🎉 Puikiai! Kontrolinis bus sėkmingas.' :   
                                                         pct >= 60 ? '😊 Neblogai, dar pasikartok!' :   
                                                         '📚 Reikia daugiau kartoti!';  
        return;  
    }  
  
    const q = quizData[quizIdx];  
    document.getElementById('quiz-prog').style.width = `${(quizIdx / quizData.length) * 100}%`;  
    document.getElementById('quiz-q').textContent = q.q;  
  
    const optsContainer = document.getElementById('quiz-opts');  
    optsContainer.innerHTML = '';  
  
    q.opts.forEach((opt, i) => {  
        const btn = document.createElement('button');  
        btn.className = 'quiz-opt';  
        btn.textContent = opt;  
        btn.onclick = () => selectAnswer(i);  
        optsContainer.appendChild(btn);  
    });  
  
    document.getElementById('quiz-fb').classList.remove('show');  
    document.getElementById('quiz-next').classList.remove('show');  
    quizAnswered = false;  
}  
  
function selectAnswer(selected) {  
    if (quizAnswered) return;  
    quizAnswered = true;  
  
    const q = quizData[quizIdx];  
    const buttons = document.querySelectorAll('.quiz-opt');  
  
    buttons.forEach((btn, i) => {  
        btn.disabled = true;  
        if (i === q.ans) btn.classList.add('correct');  
        else if (i === selected) btn.classList.add('wrong');  
    });  
  
    const fb = document.getElementById('quiz-fb');  
    if (selected === q.ans) {  
        quizScore++;  
        fb.textContent = '✓ Teisingai!';  
        fb.className = 'quiz-feedback show ok';  
    } else {  
        fb.textContent = `✗ Neteisingai. Teisingas atsakymas: ${q.opts[q.ans]}`;  
        fb.className = 'quiz-feedback show bad';  
    }  
  
    document.getElementById('quiz-next').classList.add('show');  
}  
  
function nextQuiz() {  
    quizIdx++;  
    renderQuiz();  
}  
  
function restartQuiz() {  
    quizIdx = 0;  
    quizScore = 0;  
    quizAnswered = false;  
    document.getElementById('quiz-main').style.display = 'block';  
    document.getElementById('quiz-score').classList.remove('show');  
    renderQuiz();  
}  
  
// Inicializavimas  
renderCard();  
renderPersons();  
renderSavokas();  
renderEvents();  
renderQuiz();  
  
</script>  
</body>  
</html>  
