<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>😈</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            margin: 0;
            background: black;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        #startScreen {
            position: fixed;
            inset: 0;
            background: black;
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 26px;
            font-family: Arial, sans-serif;
            z-index: 10;
        }
    </style>
</head>
<body>

    <div id="startScreen">Toque na tela 😈</div>

    <img src="foto.jpg" alt="Imagem">

    <audio id="audio" loop preload="auto">
        <source src="gemidos-con-voz-de-homero-simpson-ia-made-with-Voicemod (1).mp3" type="audio/mpeg">
    </audio>

    <script>
        const audio = document.getElementById("audio");
        const startScreen = document.getElementById("startScreen");

        function startAudio() {
            audio.volume = 1.0;

            const playPromise = audio.play();

            if (playPromise !== undefined) {
                playPromise.then(() => {
                    startScreen.style.display = "none";
                }).catch(() => {
                    // tenta de novo
                    audio.play();
                });
            } else {
                audio.play();
                startScreen.style.display = "none";
            }
        }

        document.addEventListener("click", startAudio);
        document.addEventListener("touchstart", startAudio);
    </script>

</body>
</html>
