# Luca2521.github.io.
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>¡Feliz Cumple Vicki!</title>
    <style>
        /* Fondo y estilo general */
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #ffe4e1; /* Color rosa pastel */
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            text-align: center;
        }

        /* Decoración de globos */
        .decoracion {
            position: absolute;
            font-size: 2rem;
            z-index: 0;
        }

        /* El botón central */
        #btnAbrir {
            padding: 15px 30px;
            font-size: 1.2rem;
            background-color: #ff69b4;
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            z-index: 10;
            transition: transform 0.2s;
        }

        #btnAbrir:active {
            transform: scale(0.9);
        }

        /* Estilo de la carta oculta */
        #carta {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80%;
            max-width: 300px;
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            z-index: 20;
            border: 2px solid #ff69b4;
        }

        h1 { color: #d02090; margin-bottom: 10px; }
        p { font-size: 1.1rem; color: #555; }

        /* Animación simple */
        .fade-in {
            animation: fadeIn 0.5s ease-in forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translate(-50%, -60%); }
            to { opacity: 1; transform: translate(-50%, -50%); }
        }
    </style>
</head>
<body>

    <div class="decoracion" style="top: 10%; left: 10%;">🎈</div>
    <div class="decoracion" style="top: 20%; right: 15%;">✨</div>
    <div class="decoracion" style="bottom: 15%; left: 20%;">🎂</div>
    <div class="decoracion" style="bottom: 10%; right: 10%;">🎁</div>

    <button id="btnAbrir" onclick="mostrarCarta()">Toca aquí para tu sorpresa 🌸</button>

    <div id="carta">
        <h1>¡Feliz Cumple Vicki!</h1>
        <p>Espero que tengas un día increíble lleno de alegrías. 💖</p>
        <button onclick="cerrarCarta()" style="margin-top: 20px; background: none; border: 1px solid #ccc; border-radius: 5px;">Cerrar</button>
    </div>

    <script>
        function mostrarCarta() {
            document.getElementById('carta').style.display = 'block';
            document.getElementById('carta').classList.add('fade-in');
            document.getElementById('btnAbrir').style.display = 'none';
        }

        function cerrarCarta() {
            document.getElementById('carta').style.display = 'none';
            document.getElementById('btnAbrir').style.display = 'block';
        }
    </script>
</body>
</html>
