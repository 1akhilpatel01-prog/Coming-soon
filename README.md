<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coming Soon</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap" rel="stylesheet">
<style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
    body, html {
        height: 100%;
        overflow: hidden;
        background: #0f0c29;
        background: linear-gradient(to right, #24243e, #302b63, #0f0c29);
        color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
    }

    /* Container */
    .container {
        text-align: center;
        z-index: 10;
        padding: 20px;
        backdrop-filter: blur(5px);
        border-radius: 15px;
        animation: fadeIn 2s ease-in-out;
    }

    h1 {
        font-size: 3em;
        margin-bottom: 20px;
        color: #00ffe7;
        text-shadow: 0 0 10px #00ffe7, 0 0 20px #00ffe7, 0 0 30px #00ffe7;
        animation: neonGlow 1.5s infinite alternate;
    }

    p {
        font-size: 1.2em;
        margin-bottom: 40px;
    }

    a {
        color: #00ffe7;
        text-decoration: none;
        font-weight: bold;
        transition: 0.3s;
    }
    a:hover { transform: scale(1.1); }

    .timer {
        display: flex;
        justify-content: center;
        gap: 15px;
        flex-wrap: wrap;
    }

    .timer div {
        background: rgba(0, 0, 0, 0.5);
        padding: 20px 25px;
        border-radius: 12px;
        font-size: 2em;
        color: #00ffe7;
        text-shadow: 0 0 5px #00ffe7, 0 0 10px #00ffe7;
        animation: pulse 1.5s infinite;
        min-width: 80px;
    }

    /* Animations */
    @keyframes neonGlow {
        0% { text-shadow: 0 0 5px #00ffe7, 0 0 10px #00ffe7, 0 0 20px #00ffe7; }
        100% { text-shadow: 0 0 20px #00ffe7, 0 0 30px #00ffe7, 0 0 40px #00ffe7; }
    }

    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.1); }
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(-50px); }
        to { opacity: 1; transform: translateY(0); }
    }

    /* Particles */
    canvas {
        position: absolute;
        top: 0;
        left: 0;
        z-index: 1;
    }

    /* Responsive */
    @media(max-width: 600px) {
        h1 { font-size: 2.2em; }
        .timer div { font-size: 1.5em; padding: 15px 20px; min-width: 60px; }
        p { font-size: 1em; }
    }
</style>
</head>
<body>
<canvas id="particles"></canvas>

<div class="container">
    <h1>Coming Soon</h1>
    <p>Follow us on Instagram: <a href="https://www.instagram.com/sarv_soul/" target="_blank">@sarv_soul</a></p>
    <div class="timer">
        <div><span id="hours">24</span>h</div>
        <div><span id="minutes">00</span>m</div>
        <div><span id="seconds">00</span>s</div>
    </div>
</div>

<script>
    // Countdown 24 hours
    let endTime = new Date().getTime() + 24*60*60*1000;

    const updateTimer = () => {
        const now = new Date().getTime();
        const distance = endTime - now;

        const hours = Math.floor((distance % (1000 * 60 * 60 * 24))/(1000*60*60));
        const minutes = Math.floor((distance % (1000*60*60))/(1000*60));
        const seconds = Math.floor((distance % (1000*60))/1000);

        document.getElementById("hours").innerText = hours.toString().padStart(2,'0');
        document.getElementById("minutes").innerText = minutes.toString().padStart(2,'0');
        document.getElementById("seconds").innerText = seconds.toString().padStart(2,'0');

        if(distance < 0){
            document.querySelector(".container").innerHTML = "<h1>We are Live!</h1>";
        }
    }

    setInterval(updateTimer, 1000);

    // Particles
    const canvas = document.getElementById('particles');
    const ctx = canvas.getContext('2d');
    let particlesArray;

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    class Particle {
        constructor(){
            this.x = Math.random() * canvas.width;
            this.y = Math.random() * canvas.height;
            this.size = Math.random() * 3 + 1;
            this.speedX = Math.random() * 1 - 0.5;
            this.speedY = Math.random() * 1 - 0.5;
        }
        update(){
            this.x += this.speedX;
            this.y += this.speedY;
            if(this.x > canvas.width) this.x = 0;
            if(this.x < 0) this.x = canvas.width;
            if(this.y > canvas.height) this.y = 0;
            if(this.y < 0) this.y = canvas.height;
        }
        draw(){
            ctx.fillStyle = 'rgba(0,255,231,0.7)';
            ctx.beginPath();
            ctx.arc(this.x,this.y,this.size,0,Math.PI*2);
            ctx.fill();
        }
    }

    function init(){
        particlesArray = [];
        let numberOfParticles = (canvas.width * canvas.height) / 9000;
        for(let i=0;i<numberOfParticles;i++){
            particlesArray.push(new Particle());
        }
    }

    function animate(){
        ctx.clearRect(0,0,canvas.width,canvas.height);
        particlesArray.forEach(p => {
            p.update();
            p.draw();
        });
        requestAnimationFrame(animate);
    }

    init();
    animate();

    window.addEventListener('resize', () => {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        init();
    });
</script>
</body>
</html>
