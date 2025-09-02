<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Website</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #6e8efb, #a777e3);
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
    }
    h1 {
      font-size: 3rem;
      margin: 0;
      animation: glow 2s infinite alternate;
    }
    @keyframes glow {
      from { text-shadow: 0 0 10px white; }
      to { text-shadow: 0 0 25px yellow; }
    }
    p {
      font-size: 1.2rem;
      margin-top: 10px;
    }
    button {
      background: white;
      color: #6e8efb;
      border: none;
      padding: 10px 20px;
      font-size: 1rem;
      border-radius: 8px;
      margin-top: 20px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #ffed4a;
      color: black;
      transform: scale(1.1);
    }
  </style>
</head>
<body>
  <h1>🚀 Welcome to My Website!</h1>
  <p>This is my first project using GitHub & Netlify.</p>
  <button onclick="alert('Thanks for visiting my website! 😎')">Click Me</button>
</body>
</html>
