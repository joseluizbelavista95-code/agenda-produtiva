[index.html.txt](https://github.com/user-attachments/files/36301024/index.html.txt)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Vídeo</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }



        body {
            background: #0f0f0f;
            color: white;
            font-family: Arial, sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 900px;
            text-align: center;
        }

        h1 {
            margin-bottom: 25px;
            font-size: 26px;
        }

        video {
            width: 100%;
            border-radius: 12px;
            background: black;
            box-shadow: 0 5px 30px rgba(0,0,0,0.5);
        }

        p {
            margin-top: 18px;
            color: #888;
            font-size: 14px;
        }
    </style>
</head>

<body>

    <div class="container">
        <h1>Meu Vídeo</h1>

        <video controls playsinline>
            <source src="video.mp4" type="video/mp4">
            Seu navegador não suporta vídeos.
        </video>

        <p>Assista ao vídeo.</p>
    </div>

</body>
</html>
