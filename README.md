<!DOCTYPE html>
<html>
<head>
    <title>Be My Valentine</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #ff5f6d, #ffc371);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .popup {
            background: white;
            padding: 30px;
            border-radius: 20px;
            text-align: center;
            width: 300px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        h2 {
            color: #ff3366;
        }

        .btns {
            margin-top: 20px;
        }

        button {
            padding: 10px 20px;
            border: none;
            border-radius: 20px;
            font-size: 16px;
            cursor: pointer;
            margin: 10px;
        }

        .yes {
            background: #ff3366;
            color: white;
        }

        .no {
            background: #ccc;
            color: black;
        }

        .result {
            margin-top: 15px;
            font-size: 18px;
            color: #444;
        }
    </style>
    <script>
        function handleYes() {
            document.querySelector('.result').innerHTML = '❤️ Love youuuuu 😘💖';
        }

        function handleNo() {
            // "Pop yes" interpreted as making the yes button more prominent (e.g., larger) and displaying "Please say yes"
            document.querySelector('.no').style.display = 'none'; // Hide the no button
            document.querySelector('.yes').style.fontSize = '20px'; // Make yes button bigger
            document.querySelector('.yes').style.padding = '15px 30px'; // Increase padding
            document.querySelector('.result').innerHTML = 'Please say yes 😏👉';
        }
    </script>
</head>
<body>

<div class="popup">
    <h2>💌 Will you be my Valentine?</h2>

    <div class="btns">
        <button class="yes" onclick="handleYes()">Yes ❤️</button>
        <button class="no" onclick="handleNo()">No 💔</button>
    </div>

    <div class="result"></div>
</div>

</body>
</html>
