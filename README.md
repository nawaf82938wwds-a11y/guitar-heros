<!DOCTYPE html>
<html>
<head>
  <title>Gitar Hero HP</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      font-family: sans-serif;
      background: #111;
      color: #fff;
      overflow: hidden;
      text-align: center;
    }
    #game {
      position: relative;
      width: 100%;
      height: 600px;
      background: #222;
      overflow: hidden;
    }
    .note {
      position: absolute;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      line-height: 60px;
      font-size: 30px;
      color: #fff;
      text-align: center;
    }
    #red { background: red; left: 50px; }
    #green { background: green; left: 150px; }
    #blue { background: blue; left: 250px; }
    #score { font-size: 24px; margin: 10px; }
    #level { font-size: 18px; }
  </style>
</head>
<body>
  <h1>Gitar Hero HP</h1>
  <div id="score">Score: 0</div>
  <div id="level">Level: 1</div>
  <div id="game"></div>

  <!-- Audio online -->
  <audio id="soundRed" src="https://freesound.org/data/previews/66/66717_931655-lq.mp3"></audio>
  <audio id="soundGreen" src="https://freesound.org/data/previews/66/66719_931655-lq.mp3"></audio>
  <audio id="soundBlue" src="https://freesound.org/data/previews/66/66721_931655-lq.mp3"></audio>

  <script>
    const notes = ["red","green","blue"];
    let score = 0;
    let level = 1;
    let speed = 2;
    const game = document.getElementById('game');

    function createNote() {
      const noteId = notes[Math.floor(Math.random()*notes.length)];
      const div = document.createElement('div');
      div.className = 'note';
      div.id = noteId + '_' + Date.now();
      div.style.top = '-60px';
      div.style.left = noteId === 'red' ? '50px' : noteId === 'green' ? '150px' : '250px';
      div.dataset.color = noteId;
      div.innerText = noteId.charAt(0).toUpperCase();
      game.appendChild(div);
    }

    function moveNotes() {
      const allNotes = document.querySelectorAll('.note');
      allNotes.forEach(n => {
        let top = parseInt(n.style.top);
        top += speed;
        n.style.top = top + 'px';
        if(top > 540) {
          n.remove();
          score = Math.max(0, score -1);
          document.getElementById('score').innerText = 'Score: ' + score;
        }
      });
    }

    function playSound(color) {
      document.getElementById('sound'+color.charAt(0).toUpperCase() + color.slice(1)).play();
    }

    function hitNote(color) {
      const note = document.querySelector('.note[data-color="'+color+'"]');
      if(note) {
        note.remove();
        score +=1;
        document.getElementById('score').innerText = 'Score: ' + score;
        playSound(color);
        if(score % 10 === 0) { level +=1; speed +=0.5; document.getElementById('level').innerText='Level: '+level; }
      }
    }

    // Buat tombol klik untuk HP
    notes.forEach(c=>{
      const btn = document.createElement('div');
      btn.className='note';
      btn.style.position='relative';
      btn.style.display='inline-block';
      btn.style.margin='10px';
      btn.style.background=c;
      btn.style.width='80px';
      btn.style.height='80px';
      btn.style.borderRadius='50%';
      btn.style.lineHeight='80px';
      btn.style.fontSize='30px';
      btn.style.color='#fff';
      btn.innerText=c.charAt(0).toUpperCase();
      btn.addEventListener('click', ()=>hitNote(c));
      document.body.appendChild(btn);
    });

    setInterval(createNote, 1000);
    setInterval(moveNotes, 30);
  </script>
</body>
</html>
