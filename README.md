# LK7-SCRIPTS




<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LK7 Scripts</title>
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    body {
        height: 100vh;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        font-family: Arial, sans-serif;
        color: white;
        text-align: center;
        animation: rgbBackground 8s infinite alternate;
    }
    @keyframes rgbBackground {
        0% { background-color: rgb(255,0,0); }
        25% { background-color: rgb(0,255,0); }
        50% { background-color: rgb(0,0,255); }
        75% { background-color: rgb(255,255,0); }
        100% { background-color: rgb(255,0,255); }
    }
    h1 {
        margin-bottom: 20px;
    }
    button {
        background: white;
        color: black;
        border: none;
        padding: 12px 25px;
        font-size: 18px;
        border-radius: 25px;
        cursor: pointer;
        transition: 0.3s;
    }
    button:hover {
        background: black;
        color: white;
    }
    textarea {
        width: 90%;
        height: 100px;
        margin-top: 20px;
        font-size: 14px;
        padding: 10px;
        border-radius: 10px;
        border: none;
        resize: none;
    }
    .hidden {
        display: none;
    }
</style>
</head>
<body>

<!-- Página inicial -->
<div id="home">
    <h1>🌈 LK7 Scripts</h1>
    <button onclick="goToAccess()">LK7 SCRIPTS</button>
</div>

<!-- Página Get Access -->
<div id="accessPage" class="hidden">
    <h1>🔑 Obter Acesso</h1>
    <button id="accessBtn" disabled>Get Access 00:10</button>
    <div id="scriptBox" class="hidden">
        <textarea id="scriptCode" readonly>loadstring(game:HttpGet("https://pastebin.com/raw/rf4N6ZLn"))()</textarea>
        <button onclick="copyCode()">📋 Copiar Código</button>
    </div>
</div>

<script>
function goToAccess() {
    document.getElementById("home").classList.add("hidden");
    document.getElementById("accessPage").classList.remove("hidden");

    let timeLeft = 10;
    let btn = document.getElementById("accessBtn");
    let scriptBox = document.getElementById("scriptBox");

    btn.textContent = `Get Access 00:${timeLeft < 10 ? "0"+timeLeft : timeLeft}`;
    btn.disabled = true;

    let countdown = setInterval(() => {
        timeLeft--;
        btn.textContent = `Get Access 00:${timeLeft < 10 ? "0"+timeLeft : timeLeft}`;
        if (timeLeft <= 0) {
            clearInterval(countdown);
            btn.disabled = false;
            btn.textContent = "Get Access";
            btn.onclick = () => {
                scriptBox.classList.remove("hidden");
            };
        }
    }, 1000);
}

function copyCode() {
    let code = document.getElementById("scriptCode");
    code.select();
    document.execCommand("copy");
    alert("Código copiado!");
}
</script>

</body>
</html>
