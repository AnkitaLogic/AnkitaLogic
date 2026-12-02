
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AnkitaLogic | Developer Portfolio</title>

<style>

* {
    box-sizing: border-box;
}

:root {
    --black: #000000;
    --green: #00ff41;
    --white: #ffffff;
}

body {
    margin: 0;
    padding: 20px;
    background: #000000;
    color: #ffffff;
    font-family: "Courier New", monospace;
}

#profile {
    max-width: 1000px;
    margin: auto;
    background: #000000;
    text-align: center;
    overflow: hidden;
    border-radius: 12px;
}

/* ANIMATIONS */

@keyframes glow {
    0%, 100% {
        text-shadow:
            0 0 8px #00ff41,
            0 0 18px #00ff4155;
    }

    50% {
        text-shadow:
            0 0 20px #00ff41,
            0 0 40px #00ff41aa;
    }
}

@keyframes blink {
    50% {
        opacity: 0;
    }
}

@keyframes flow {
    0% {
        background-position: 0%;
    }

    100% {
        background-position: 200%;
    }
}

@keyframes pulse {
    50% {
        box-shadow: 0 0 13px #00ff4166;
    }
}

/* HERO SECTION */

.hero {
    position: relative;
    padding: 45px 10px;
    background: radial-gradient(
        ellipse at 50% 100%,
        #00551c,
        #000000 75%
    );
}

.system-online {
    font-size: 12px;
    letter-spacing: 4px;
    color: var(--green);
}

.hero h1 {
    font-size: clamp(35px, 8vw, 80px);
    letter-spacing: -2px;
    margin: 30px 0 12px;
    animation: glow 3s infinite;
    color: var(--white);
}

.tagline {
    font-size: 13px;
    letter-spacing: 5px;
}

/* TYPING ANIMATION */

.typing-container {
    min-height: 65px;
    padding: 22px 10px;
    color: var(--green);
    font-size: clamp(12px, 2vw, 19px);
}

.cursor {
    animation: blink 0.7s infinite;
}

#matrix {
    width: 100%;
    height: 150px;
    display: block;
}

/* STATUS BADGES */

.badges {
    margin: 22px 0;
}

.status {
    display: inline-block;
    font-size: 11px;
    border: 1px solid var(--green);
    color: var(--green);
    padding: 10px 14px;
    margin: 5px;
    border-radius: 3px;
    animation: pulse 2s infinite;
}

.white-status {
    color: var(--white);
}

.motto {
    font-size: 12px;
    letter-spacing: 3px;
    margin: 25px 0;
}

/* ANIMATED DIVIDER */

.divider {
    height: 2px;
    margin: 30px 0;
    background: linear-gradient(
        90deg,
        #000000,
        #00ff41,
        #ffffff,
        #00ff41,
        #000000
    );
    background-size: 200%;
    animation: flow 3s linear infinite;
}

/* SECTION HEADING */

.heading {
    text-align: left;
    color: var(--green);
    font-size: 18px;
    font-weight: bold;
    margin: 22px 0;
}

/* ABOUT SECTION */

.code-box {
    text-align: left;
    border: 1px solid #00ff4133;
    background: #080d09;
    padding: 25px;
    border-radius: 8px;
    line-height: 1.9;
    font-size: clamp(11px, 2vw, 16px);
    color: var(--white);
    overflow-x: auto;
}

.keyword,
.string {
    color: var(--green);
}

/* TECH STACK */

.skills {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 10px;
}

.skill {
    display: inline-block;
    border: 1px solid #00ff4144;
    border-radius: 6px;
    padding: 16px 20px;
    color: var(--white);
    background: #07130a;
    font-size: 14px;
    transition: all 0.3s ease;
}

.skill:hover {
    color: var(--green);
    border-color: var(--green);
    box-shadow: 0 0 20px #00ff4166;
    transform: translateY(-5px);
}

/* CONTRIBUTION SNAKE */

#snakecanvas {
    width: 100%;
    display: block;
}

.snake-caption {
    font-size: 12px;
    color: var(--green);
    margin: 20px 0;
}

/* DEVELOPER QUOTE */

.quote {
    font-size: clamp(16px, 3vw, 25px);
    color: var(--white);
    animation: glow 3s infinite;
    line-height: 2;
    margin: 40px 0;
}

/* FOOTER */

.footer {
    margin-top: 30px;
    padding: 40px 10px;
    background: radial-gradient(
        ellipse at bottom,
        #005b18,
        #000000 75%
    );
    font-size: 16px;
    color: var(--green);
}

.copyright {
    color: var(--white);
    font-size: 12px;
    margin-top: 20px;
}

@media (max-width: 600px) {

    body {
        padding: 12px;
    }

    .heading {
        font-size: 15px;
    }

    .skill {
        padding: 12px;
        font-size: 12px;
    }

    .code-box {
        padding: 15px;
    }
}

</style>
</head>

<body>

<div id="profile">

    <!-- HERO SECTION -->

    <div class="hero">

        <div class="system-online">
            ● SYSTEM ONLINE
        </div>

        <h1>AnkitaLogic</h1>

        <div class="tagline">
            THINK • CODE • EVOLVE
        </div>

    </div>

    <!-- ANIMATED TYPING -->

    <div class="typing-container">
        <span id="type"></span>
        <span class="cursor">▌</span>
    </div>

    <!-- MATRIX RAIN -->

    <canvas id="matrix" width="1000" height="150"></canvas>

    <!-- STATUS BADGES -->

    <div class="badges">

        <span class="status">
            ● ONLINE
        </span>

        <span class="status white-status">
            AI & ML
        </span>

        <span class="status">
            DEVELOPER ERA
        </span>

    </div>

    <div class="motto">
        ✦ CURIOSITY, CHAOS & CODE ✦
    </div>

    <div class="divider"></div>

    <!-- ABOUT ME -->

    <div class="heading">
        ⌗ 01 — ABOUT ME.exe
    </div>

    <div class="code-box">

        <span class="keyword">class</span> AnkitaLogic:<br>

        &nbsp;&nbsp;role =
        <span class="string">"Data Science Student"</span><br>

        &nbsp;&nbsp;project =
        <span class="string">"NeuroQuest"</span><br>

        &nbsp;&nbsp;energy =
        <span class="string">"Unlimited"</span><br>

        &nbsp;&nbsp;aesthetic =
        <span class="string">"Black × Neon Green"</span><br>

        &nbsp;&nbsp;status =
        <span class="string">"Building my future..."</span>

    </div>

    <div class="divider"></div>

    <!-- TECH STACK -->

    <div class="heading">
        ⌗ 02 — TECH STACK
    </div>

    <div class="skills">

        <span class="skill">🐍 PYTHON</span>

        <span class="skill">SQL</span>

        <span class="skill">HTML</span>

        <span class="skill">CSS</span>

        <span class="skill">JS</span>

        <span class="skill">AI / ML</span>

        <span class="skill">PANDAS</span>

        <span class="skill">NUMPY</span>

    </div>

    <div class="divider"></div>

    <!-- DIGITAL FOOTPRINT -->

    <div class="heading">
        ⌗ 03 — DIGITAL FOOTPRINT
    </div>

    <canvas id="snakecanvas"
            width="600"
            height="120">
    </canvas>

    <div class="snake-caption">
        Consuming bugs, commits and bad decisions...
    </div>

    <div class="divider"></div>

    <!-- QUOTES -->

    <div class="quote">

        LESS NOISE. MORE LOGIC.<br>

        LESS FEAR. MORE CODE.<br>

        LESS TALK. MORE BUILD.

    </div>

    <!-- FOOTER -->

    <div class="footer">

        THE FUTURE IS LOADING<span class="cursor">...</span>

        <div class="copyright">
            © AnkitaLogic // See you in the next commit.
        </div>

    </div>

</div>

<script>

/* =====================================
   TYPING ANIMATION
===================================== */

const phrases = [

    "Initializing AnkitaLogic...",

    "Welcome to my digital universe",

    "AI & Machine Learning Enthusiast",

    "In My Developer Era",

    "Less noise. More logic."

];

let line = 0;
let pos = 0;
let reverse = false;
let hold = 0;

setInterval(() => {

    let sentence = phrases[line];

    document.getElementById("type").textContent =
        ">_ " + sentence.slice(0, pos);

    if (!reverse) {

        if (pos < sentence.length) {

            pos++;

        } else if (++hold > 17) {

            reverse = true;
            hold = 0;

        }

    } else if (pos > 0) {

        pos--;

    } else {

        reverse = false;
        line = (line + 1) % phrases.length;

    }

}, 65);


/* =====================================
   NEON GREEN MATRIX RAIN
===================================== */

const matrix = document.getElementById("matrix");

const mc = matrix.getContext("2d");

mc.fillStyle = "#000000";

mc.fillRect(
    0,
    0,
    matrix.width,
    matrix.height
);

const fontSize = 13;

const columns = Math.floor(
    matrix.width / fontSize
);

const drops = Array.from(
    { length: columns },
    () => Math.random() * 10
);

const characters =
    "01アイウエカキABCDEFANKITALOGIC";

setInterval(() => {

    mc.fillStyle = "rgba(0, 0, 0, 0.16)";

    mc.fillRect(
        0,
        0,
        matrix.width,
        matrix.height
    );

    mc.font = fontSize + "px monospace";

    drops.forEach((y, i) => {

        mc.fillStyle =
            Math.random() > 0.96
                ? "#ffffff"
                : "#00ff41";

        const character = characters[
            Math.floor(
                Math.random() * characters.length
            )
        ];

        mc.fillText(
            character,
            i * fontSize,
            y * fontSize
        );

        drops[i] =
            y * fontSize > matrix.height
            && Math.random() > 0.96
                ? 0
                : y + 1;

    });

}, 65);


/* =====================================
   CONTRIBUTION SNAKE ANIMATION
===================================== */

const canvas =
    document.getElementById("snakecanvas");

const ctx = canvas.getContext("2d");

let step = 0;

const cells = Array.from(
    { length: 400 },
    (_, i) => Math.abs(
        Math.sin(i * 74.13)
    )
);

setInterval(() => {

    ctx.fillStyle = "#000000";

    ctx.fillRect(
        0,
        0,
        canvas.width,
        canvas.height
    );

    /* Contribution grid */

    cells.forEach((value, i) => {

        ctx.fillStyle =
            value > 0.95 ? "#00ff41" :
            value > 0.8  ? "#008f11" :
            value > 0.5  ? "#003b18" :
                           "#131a15";

        ctx.fillRect(
            i % 50 * 12 + 2,
            Math.floor(i / 50) * 14 + 2,
            9,
            9
        );

    });

    /* Moving glowing snake */

    for (let j = 0; j < 20; j++) {

        let k = (step - j + 400) % 400;

        let y = Math.floor(k / 50);

        let x = y % 2
            ? 49 - k % 50
            : k % 50;

        ctx.fillStyle =
            j === 0
                ? "#ffffff"
                : "#00ff41";

        ctx.shadowColor = "#00ff41";

        ctx.shadowBlur = 8;

        ctx.fillRect(
            x * 12 + 2,
            y * 14 + 2,
            10,
            10
        );

        ctx.shadowBlur = 0;

    }

    step = (step + 1) % 400;

}, 70);

</script>

</body>
</html>
