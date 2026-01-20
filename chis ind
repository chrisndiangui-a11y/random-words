
<!DOCTYPE html>
<html>
<head>
  <title>Auto Random Word Typer</title>
  <style>
    body {
      background: #111;
      color: #0f0;
      font-family: monospace;
      font-size: 32px;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      flex-direction: column;
      text-align: center;
    }
    #wordBox { margin-bottom: 40px; }
    button {
      font-size: 20px;
      padding: 10px 20px;
      margin: 5px;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <div id="wordBox"></div>

  <button onclick="startTyping()">START</button>
  <button onclick="stopTyping()">STOP</button>

<script>
  let running = false;

  function getRandomWord() {
    const words = [
      "alpha","storm","river","light","pulse","nova","trace","rapid","specter",
      "flare","shift","echo","zone","cobalt","tiger","orbit","phase","crystal",
      "vector","neon","void","prism","ember","fusion","gamma","pixel","flux"
    ];
    return words[Math.floor(Math.random() * words.length)];
  }

  function typeWord(word, callback) {
    const box = document.getElementById("wordBox");
    box.textContent = "";
    let idx = 0;

    function typeNext() {
      if (!running) return;
      if (idx < word.length) {
        box.textContent += word[idx];
        idx++;
        requestAnimationFrame(typeNext);
      } else {
        callback();
      }
    }
    typeNext();
  }

  function loopWords() {
    if (!running) return;
    const w = getRandomWord();
    typeWord(w, loopWords);
  }

  function startTyping() {
    if (running) return;
    running = true;
    loopWords();
  }

  function stopTyping() {
    running = false;
  }
</script>

</body>
</html>
