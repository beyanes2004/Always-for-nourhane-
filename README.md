
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You, Babe 🖤</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  color: #f6e9ed;
  font-family: Georgia, serif;
  background:
    radial-gradient(ellipse at 20% 15%, #70102f47, transparent 38%),
    radial-gradient(ellipse at 85% 85%, #4c0a2340, transparent 40%),
    linear-gradient(145deg, #080609, #160a11, #090609);
}

.card {
  width: min(100%, 480px);
  text-align: center;
  padding: 38px 25px;
  border: 1px solid #cf708f59;
  border-radius: 22px;
  background: #110a0fee;
  box-shadow: 0 20px 70px #0009;
}

.heart {
  color: #b8325c;
  font-size: 25px;
  letter-spacing: 8px;
}

h1 {
  font-size: 32px;
  font-weight: normal;
}

p {
  color: #d9c4cc;
  line-height: 1.65;
}

button {
  width: 100%;
  margin-top: 14px;
  padding: 15px;
  border-radius: 12px;
  border: 1px solid #9c3456;
  background: linear-gradient(135deg, #5d1731, #2b101d);
  color: white;
  font: 17px Georgia, serif;
  cursor: pointer;
}

button:hover {
  background: linear-gradient(135deg, #792342, #3b1425);
}

.hidden { display: none; }

.message {
  font-size: 21px;
  color: #ffe4ec;
  margin: 25px 0;
  line-height: 1.6;
}

.back {
  background: transparent;
  border-color: #684052;
  color: #d8b9c5;
}

.small {
  font-size: 12px;
  color: #8f7580;
  margin-top: 25px;
}
</style>
</head>

<body>
<main class="card">

<div class="heart">♥ ♥ ♥</div>

<section id="welcome">
<h1>A cute little something for u Nourhane</h1>
<p>Hey babe… I have a tiny mission for you.</p>

<button onclick="show('choices')">
If u see this click me babe 🖤
</button>
</section>

<section id="choices" class="hidden">
<h1>Choose your fate</h1>
<p>Two buttons. Two very important messages.</p>

<button onclick="show('first')">
Click me first 🖤
</button>

<button onclick="show('second')">
Click me
</button>

<button class="back" onclick="show('welcome')">
Go back
</button>
</section>

<section id="first" class="hidden">
<div class="message">
If u see this I love u 🖤
</div>

<p>Now go back and click the second choice, babe.</p>

<button class="back" onclick="show('choices')">
Go back
</button>
</section>

<section id="second" class="hidden">
<div class="message">
If u see this I love u so much mama. I just wasted ur time mwah 😘🖤
</div>

<p>Worth every second.</p>

<button class="back" onclick="show('choices')">
Start again
</button>
</section>

<div class="small">made with love, just for you ♡</div>

</main>

<script>
function show(id) {
  document.querySelectorAll("section").forEach(section => {
    section.classList.add("hidden");
  });

  document.getElementById(id).classList.remove("hidden");
}
</script>

</body>
</html>
