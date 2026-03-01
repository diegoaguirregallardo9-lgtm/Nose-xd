<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Playtime Co. - Ingreso</title>
    <style>
        body {
            background-color: #050505;
            color: #ff0000;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        h1 { font-size: 2rem; text-shadow: 2px 2px #550000; }
        .warning { color: yellow; font-weight: bold; margin-bottom: 20px; }
        
        #btn-entrar {
            background-color: #0044ff;
            color: white;
            padding: 20px 40px;
            font-size: 24px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            box-shadow: 0 5px #002288;
            transition: 0.2s;
        }

        #btn-entrar:active {
            transform: translateY(4px);
            box-shadow: 0 2px #001144;
        }

        #scare {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: black;
            z-index: 100;
            text-align: center;
        }
        img { width: 100%; height: auto; max-width: 600px; margin-top: 50px; }
    </style>
</head>
<body>

    <h1>PLAYTIME CO. DATABASE</h1>
    <p class="warning">SISTEMA RESTRINGIDO - PERSONAL AUTORIZADO</p>
    
    <button id="btn-entrar" onclick="lanzarSusto()">OPEN / ABRIR</button>

    <div id="scare">
        <h2 style="color: white; margin-top: 20px;">¡TE ENCONTRÓ!</h2>
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqL9Q-vW4zT2K8y3S_yqQ9Z2_u_X0O7O0_OA&s" alt="Jumpscare">
        <p style="color: grey;">Cerrando sistema...</p>
    </div>

    <script>
        function lanzarSusto() {
            // Sonido de alerta (opcional)
            const audio = new Audio('https://www.soundjay.com/buttons/sounds/button-10.mp3');
            audio.play();
            
            // Mostrar el susto después de un pequeño retraso
            setTimeout(() => {
                document.getElementById('scare').style.display = 'block';
                document.body.style.backgroundColor = "black";
            }, 500);
        }
    </script>
</body>
</html>
