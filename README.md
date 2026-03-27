<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Illuminati System</title>

<style>
body {
    margin: 0;
    background: black;
    color: #00ff9d;
    font-family: monospace;
}

/* LANDING */
#landing {
    text-align: center;
    margin-top: 120px;
}

#landing h1 {
    font-size: 3em;
    animation: flicker 2s infinite;
}

@keyframes flicker {
    0%,100% {opacity:1;}
    50% {opacity:0.3;}
}

button {
    padding: 10px 20px;
    border: 1px solid #00ff9d;
    background: transparent;
    color: #00ff9d;
    cursor: pointer;
}

/* APP */
#app {
    display: none;
}

/* SIDEBAR */
.sidebar {
    width: 200px;
    height: 100vh;
    position: fixed;
    border-right: 1px solid #00ff9d;
}

.sidebar div {
    padding: 15px;
    cursor: pointer;
}

.sidebar div:hover {
    background: #00ff9d;
    color: black;
}

/* CONTENT */
.content {
    margin-left: 200px;
    padding: 20px;
}

/* SECTIONS */
.section {
    display: none;
}

.active {
    display: block;
}

/* CARDS */
.card {
    border: 1px solid #00ff9d;
    padding: 20px;
    margin: 10px 0;
    cursor: pointer;
    transition: 0.3s;
}

.card:hover {
    background: #00ff9d;
    color: black;
}

/* TERMINAL */
#terminal {
    border: 1px solid #00ff9d;
    height: 200px;
    overflow-y: auto;
    padding: 10px;
}

input {
    width: 100%;
    background: black;
    border: none;
    color: #00ff9d;
    outline: none;
}

/* GLITCH */
h2 {
    animation: glitch 1s infinite;
}

@keyframes glitch {
    0% {text-shadow: 2px 2px red;}
    50% {text-shadow: -2px -2px blue;}
    100% {text-shadow: 2px 2px red;}
}
</style>
</head>

<body>

<!-- LANDING -->
<div id="landing">
    <h1>THE ILLUMINATI</h1>
    <p>We see everything.</p>
    <button onclick="enter()">Enter</button>
</div>

<!-- APP -->
<div id="app">

    <div class="sidebar">
        <div onclick="show('dashboard')">Dashboard</div>
        <div onclick="show('surveillance')">Surveillance</div>
        <div onclick="show('archives')">Archives</div>
        <div onclick="show('members')">Members</div>
        <div onclick="show('control')" id="controlBtn" style="display:none;">Control Room</div>
    </div>

    <div class="content">

        <!-- DASHBOARD -->
        <div id="dashboard" class="section active">
            <h2>🔺 Dashboard</h2>

            <div class="card" onclick="show('surveillance')">
                Surveillance System
            </div>

            <div class="card" onclick="show('archives')">
                Access Archives
            </div>

            <div class="card" onclick="unlockControl()">
                ⚠️ Restricted Control Panel
            </div>
        </div>

        <!-- SURVEILLANCE -->
        <div id="surveillance" class="section">
            <h2>👁️ Surveillance</h2>

            <div class="card" onclick="alert('Tracking Activated...')">
                Track Target
            </div>

            <div class="card" onclick="alert('Camera Access Failed')">
                Access Cameras
            </div>

            <div class="card" onclick="show('dashboard')">
                Return to Dashboard
            </div>
        </div>

        <!-- ARCHIVES -->
        <div id="archives" class="section">
            <h2>📂 Archives</h2>

            <div id="terminal"></div>
            <input type="text" id="command" placeholder="type command..." onkeydown="run(event)">
        </div>

        <!-- MEMBERS -->
        <div id="members" class="section">
            <h2>🔐 Members</h2>

            <div class="card">Member #001: UNKNOWN</div>
            <div class="card">Member #002: UNKNOWN</div>

            <div class="card" onclick="alert('Identity Confirmed')">
                Member #003: YOU
            </div>
        </div>

        <!-- CONTROL ROOM (LOCKED INITIALLY) -->
        <div id="control" class="section">
            <h2>⚠️ CONTROL ROOM</h2>

            <div class="card" onclick="alert('Global systems manipulated')">
                Influence Media
            </div>

            <div class="card" onclick="alert('Economy adjusted')">
                Control Economy
            </div>

            <div class="card" onclick="show('dashboard')">
                Return
            </div>
        </div>

    </div>

</div>

<script>
function enter() {
    document.getElementById("landing").style.display = "none";
    document.getElementById("app").style.display = "block";

    setInterval(() => {
        document.title = Math.random().toString(36).substring(2,8);
    }, 500);
}

/* NAVIGATION */
function show(section) {
    document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
    document.getElementById(section).classList.add("active");
}

/* UNLOCK CONTROL */
function unlockControl() {
    alert("ACCESS DENIED... Attempting Override...");
    setTimeout(() => {
        document.getElementById("controlBtn").style.display = "block";
        alert("ACCESS GRANTED 🔓 Control Room Unlocked");
    }, 1500);
}

/* TERMINAL */
function run(e) {
    if (e.key === "Enter") {
        let input = document.getElementById("command");
        let terminal = document.getElementById("terminal");

        let cmd = input.value.toLowerCase();

        terminal.innerHTML += "<div>> " + cmd + "</div>";

        if (cmd === "reveal") {
            terminal.innerHTML += "<div>ACCESS GRANTED 🔓</div>";
        } else if (cmd === "help") {
            terminal.innerHTML += "<div>Commands: help, reveal, clear</div>";
        } else if (cmd === "clear") {
            terminal.innerHTML = "";
        } else {
            terminal.innerHTML += "<div>UNKNOWN COMMAND</div>";
        }

        input.value = "";
        terminal.scrollTop = terminal.scrollHeight;
    }
}
</script>

</body>
</html>
