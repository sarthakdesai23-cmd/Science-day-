<!DOCTYPE html>
<html>
<head>
<title>National Science Day 2026</title>
<style>
body {
  margin: 0;
  background: black;
  color: #00ffff;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

.container {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
}

h1 {
  font-size: 50px;
  animation: glow 1.5s infinite alternate;
}

p {
  font-size: 20px;
  color: white;
}

@keyframes glow {
  from {
    text-shadow: 0 0 10px #00ffff;
  }
  to {
    text-shadow: 0 0 30px #00ffff, 0 0 40px #00ffff;
  }
}

/* Floating particles */
span {
  position: absolute;
  background: #00ffff;
  width: 3px;
  height: 3px;
  animation: float 5s linear infinite;
}

@keyframes float {
  from { transform: translateY(100vh); }
  to { transform: translateY(-10vh); }
}
</style>
</head>

<body>

<div class="container">
  <h1>🚀 National Science Day 2026</h1>
  <p>Presented by Computer Science Department</p>
  <p>GJC RTN</p>
</div>

<script>
for (let i = 0; i < 50; i++) {
  let particle = document.createElement("span");
  particle.style.left = Math.random() * 100 + "vw";
  particle.style.animationDuration = (Math.random() * 5 + 3) + "s";
  document.body.appendChild(particle);
}
</script>

</body>
</html>
