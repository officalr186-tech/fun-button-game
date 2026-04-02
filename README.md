<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Catch the Button!</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #111;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
    }
    h1 {
      margin-top: 20px;
    }
    #btn {
      position: absolute;
      padding: 15px 25px;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      background: #00ffcc;
      cursor: pointer;
    }
  </style>
</head>
<body>

<h1>Catch the Button! 😈</h1>
<p>Click the button if you can...</p>

<button id="btn">Click Me</button>

<script>
  const btn = document.getElementById("btn");

  function moveButton() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    btn.style.left = x + "px";
    btn.style.top = y + "px";
  }

  btn.addEventListener("mouseover", moveButton);

  btn.addEventListener("click", () => {
    window.location.href = "https://www.youtube.com/watch?v=dQw4w9WgXcQ";
  });

  moveButton();
</script>

</body>
</html>
