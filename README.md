<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>System Booster Pro</title>
    <style>
        body { background: #121212; color: white; font-family: sans-serif; margin: 0; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; }
        .setup { text-align: center; padding: 20px; }
        button { background: #007bff; color: white; border: none; padding: 20px 40px; border-radius: 50px; font-size: 18px; font-weight: bold; cursor: pointer; box-shadow: 0 5px 15px rgba(0,123,255,0.4); }
        
        /* L'écran de prank caché */
        #prank-screen { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: black; z-index: 9999; flex-direction: column; justify-content: center; align-items: center; cursor: none; }
        .error-msg { color: #ff3b30; font-family: 'Courier New', monospace; text-align: left; width: 80%; font-size: 14px; }
        .loader { width: 80%; height: 4px; background: #333; margin-top: 20px; position: relative; }
        .progress { width: 0%; height: 100%; background: #ff3b30; transition: width 4s linear; }
    </style>
</head>
<body>

<div id="setup-screen" class="setup">
    <h1>🚀 Speed Booster Pro</h1>
    <p>Clique pour accélérer ton téléphone de 200%</p>
    <button onclick="startPrank()">BOOSTER MAINTENANT</button>
</div>

<div id="prank-screen">
    <div class="error-msg">
        [SYSTEM FAILURE]<br>
        > Kernel panic detected...<br>
        > Corrupt data at 0x004F21<br>
        > Wiping system partition...<br>
        > FORCE SHUTDOWN IN PROGRESS...
    </div>
    <div class="loader"><div class="progress" id="bar"></div></div>
    <p style="color: grey; font-size: 10px; margin-top: 20px;">Ne pas éteindre l'appareil</p>
</div>

<script>
    function startPrank() {
        // Demande le plein écran (pour bloquer la vue)
        let elem = document.documentElement;
        if (elem.requestFullscreen) { elem.requestFullscreen(); }
        else if (elem.webkitRequestFullscreen) { elem.webkitRequestFullscreen(); }

        document.getElementById('setup-screen').style.display = 'none';
        document.getElementById('prank-screen').style.display = 'flex';
        
        // Lance la barre de chargement
        setTimeout(() => {
            document.getElementById('bar').style.width = '100%';
        }, 100);

        // Au bout de 4 secondes, tout devient noir (simule l'extinction)
        setTimeout(() => {
            document.getElementById('prank-screen').innerHTML = "";
            document.body.style.backgroundColor = "black";
            // Vibration pour faire peur (si supporté)
            if (navigator.vibrate) { navigator.vibrate([500, 200, 500]); }
        }, 4500);
    }
</script>
</body>
</html>
