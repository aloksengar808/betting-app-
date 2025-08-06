index.html
style.css
script.js
DOCTYPE html>
<html>
<head>
  <title>Simple Betting App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Welcome to Betting App</h1>
  <p>Choose your bet:</p>
  <button onclick="placeBet('Team A')">Bet on Team A</button>
  <button onclick="placeBet('Team B')">Bet on Team B</button>
  <p id="result"></p>
  <script src="script.js"></script>
</body>
</html>
body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; }
button { margin: 10px; padding: 10px 20px; font-size: 16px; }
function placeBet(team) {
  document.getElementById('result').innerText = 'You placed a bet on ' + team;
}
index.html
