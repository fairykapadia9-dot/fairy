<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Easy Quiz Game</title>
<style>
  body { font-family: Arial; text-align: center; margin-top: 50px; }
  h1 { color: darkblue; }
  .question { font-size: 20px; margin: 20px; }
  button { padding: 10px 20px; margin: 5px; }
  #result { font-size: 22px; margin-top: 20px; font-weight: bold; }
</style>
</head>
<body>

<h1>🧩 Easy Quiz Game</h1>
<div class="question" id="question"></div>
<div id="options"></div>
<div id="result"></div>

<script>
const questions = [
  { q: "2 + 2 = ?", options: [3,4,5], answer: 4 },
  { q: "Capital of India?", options: ["Delhi","Mumbai","Kolkata"], answer: "Delhi" },
  { q: "Sun rises in the?", options: ["East","West","North"], answer: "East" },
  { q: "5 x 3 = ?", options: [15,20,25], answer: 15 },
  { q: "Largest ocean?", options: ["Atlantic","Pacific","Indian"], answer: "Pacific" },
  { q: "Fastest land animal?", options: ["Cheetah","Horse","Lion"], answer: "Cheetah" },
  { q: "Which planet is red?", options: ["Mars","Venus","Earth"], answer: "Mars" }
];

let score = 0;
let current = 0;
let selected = [];

// Pick 5 random questions
while (selected.length < 5) {
  let r = Math.floor(Math.random() * questions.length);
  if (!selected.includes(r)) selected.push(r);
}

function loadQuestion() {
  if (current >= selected.length) {
    document.getElementById("question").innerHTML = "🎉 Quiz Finished!";
    document.getElementById("options").innerHTML = "";
    document.getElementById("result").innerHTML = "Your Score: " + score + "/5";
    return;
  }
  let qObj = questions[selected[current]];
  document.getElementById("question").innerHTML = qObj.q;
  let html = "";
  qObj.options.forEach(opt => {
    html += `<button onclick="checkAnswer('${opt}')">${opt}</button>`;
  });
  document.getElementById("options").innerHTML = html;
}

function checkAnswer(ans) {
  let qObj = questions[selected[current]];
  if (ans == qObj.answer) {
    score++;
    document.getElementById("result").innerHTML = "✅ Correct!";
  } else {
    document.getElementById("result").innerHTML = "❌ Wrong!";
  }
  current++;
  setTimeout(() => {
    document.getElementById("result").innerHTML = "";
    loadQuestion();
  }, 800);
}

// Start quiz
loadQuestion();
</script>

</body>
</html>
