# Eid-Mubarak-
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<title>Eid Mubarak</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: black;
    overflow: hidden;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

/* Eid Text */
h1 {
    font-size: 70px;
    font-family: 'Arial', sans-serif;
    text-align: center;
    color: white;
    text-shadow: 0 0 10px #00ffcc,
                 0 0 20px #00ffcc,
                 0 0 30px #00ffcc,
                 0 0 40px #00ffcc;
    animation: glow 2s infinite alternate;
}

/* Glow Animation */
@keyframes glow {
    from {
        text-shadow: 0 0 10px #00ffcc,
                     0 0 20px #00ffcc,
                     0 0 30px #00ffcc;
    }
    to {
        text-shadow: 0 0 20px #ff00ff,
                     0 0 30px #ff00ff,
                     0 0 40px #ff00ff,
                     0 0 60px #ff00ff;
    }
}

/* Floating Lights */
.light {
    position: absolute;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    animation: move 5s linear infinite;
}

/* Random Colors */
.light:nth-child(1) { background: red; left: 10%; animation-duration: 6s;}
.light:nth-child(2) { background: yellow; left: 20%; animation-duration: 4s;}
.light:nth-child(3) { background: blue; left: 30%; animation-duration: 5s;}
.light:nth-child(4) { background: green; left: 40%; animation-duration: 3s;}
.light:nth-child(5) { background: pink; left: 50%; animation-duration: 6s;}
.light:nth-child(6) { background: cyan; left: 60%; animation-duration: 4s;}
.light:nth-child(7) { background: orange; left: 70%; animation-duration: 5s;}
.light:nth-child(8) { background: white; left: 80%; animation-duration: 3s;}

/* Light Movement */
@keyframes move {
    0% {
        top: 100%;
        opacity: 0;
    }
    50% {
        opacity: 1;
    }
    100% {
        top: -10%;
        opacity: 0;
    }
}
</style>

</head>

<body>

<h1>🌙 Eid Mubarak 🌙</h1>

<!-- Lights -->
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>
<div class="light"></div>

</body>
</html>
