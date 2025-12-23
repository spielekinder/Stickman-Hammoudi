#   
  
<!DOCTYPE html>  
  
<html lang="de">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Strichmännchen Kampf</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 20px;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            background: linear-gradient(to bottom, #1a1a2e, #16213e);  
            font-family: Arial, sans-serif;  
            color: white;  
        }  
  
```  
    #gameCanvas {  
        border: 3px solid #0f3460;  
        background: linear-gradient(to bottom, #0f3460, #16213e);  
        box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);  
    }  
      
    .controls {  
        margin-top: 20px;  
        padding: 20px;  
        background: rgba(15, 52, 96, 0.6);  
        border-radius: 10px;  
        text-align: center;  
    }  
      
    .player-info {  
        display: flex;  
        justify-content: space-between;  
        width: 800px;  
        margin-bottom: 20px;  
        gap: 20px;  
    }  
      
    .player {  
        flex: 1;  
        padding: 15px;  
        background: rgba(15, 52, 96, 0.6);  
        border-radius: 10px;  
    }  
      
    .player h3 {  
        margin: 0 0 10px 0;  
    }  
      
    .health-bar {  
        width: 100%;  
        height: 30px;  
        background: #333;  
        border-radius: 15px;  
        overflow: hidden;  
        border: 2px solid #0f3460;  
    }  
      
    .health-fill {  
        height: 100%;  
        transition: width 0.3s;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        font-weight: bold;  
    }  
      
    .player1 .health-fill {  
        background: linear-gradient(to right, #00d2ff, #3a7bd5);  
    }  
      
    .player2 .health-fill {  
        background: linear-gradient(to right, #ff416c, #ff4b2b);  
    }  
      
    .controls p {  
        margin: 10px 0;  
        font-size: 16px;  
    }  
      
    button {  
        margin-top: 10px;  
        padding: 10px 30px;  
        font-size: 18px;  
        background: #0f3460;  
        color: white;  
        border: none;  
        border-radius: 5px;  
        cursor: pointer;  
    }  
      
    button:hover {  
        background: #16213e;  
    }  
      
    .mode-selection {  
        display: flex;  
        gap: 20px;  
        margin-bottom: 20px;  
    }  
      
    .mode-btn {  
        padding: 15px 30px;  
        font-size: 18px;  
        background: #0f3460;  
        color: white;  
        border: 2px solid #0f3460;  
        border-radius: 5px;  
        cursor: pointer;  
    }  
      
    .mode-btn.active {  
        background: #00d2ff;  
        border-color: #00d2ff;  
        color: #000;  
    }  
      
    .touch-controls {  
        display: none;  
        margin-top: 20px;  
        gap: 20px;  
    }  
      
    @media (max-width: 900px) {  
        .touch-controls {  
            display: flex;  
            justify-content: space-between;  
            width: 100%;  
            max-width: 800px;  
        }  
          
        #gameCanvas {  
            width: 100%;  
            max-width: 800px;  
            height: auto;  
        }  
          
        .player-info {  
            width: 100%;  
            max-width: 800px;  
        }  
          
        .controls {  
            display: none;  
        }  
    }  
      
    .player-controls {  
        display: flex;  
        flex-direction: column;  
        gap: 10px;  
        flex: 1;  
    }  
      
    .control-row {  
        display: flex;  
        gap: 10px;  
        justify-content: center;  
    }  
      
    .control-btn {  
        width: 70px;  
        height: 70px;  
        font-size: 24px;  
        background: rgba(15, 52, 96, 0.8);  
        border: 2px solid #0f3460;  
        border-radius: 10px;  
        color: white;  
        display: flex;  
        align-items: center;  
        justify-content: center;  
        user-select: none;  
        touch-action: none;  
    }  
      
    .control-btn:active {  
        background: rgba(15, 52, 96, 1);  
        transform: scale(0.95);  
    }  
      
    .control-btn.attack {  
        width: 150px;  
        background: rgba(255, 65, 108, 0.6);  
        border-color: #ff416c;  
    }  
      
    .control-btn.attack:active {  
        background: rgba(255, 65, 108, 0.9);  
    }  
      
    .player1-controls .control-btn.attack {  
        background: rgba(0, 210, 255, 0.6);  
        border-color: #00d2ff;  
    }  
      
    .player1-controls .control-btn.attack:active {  
        background: rgba(0, 210, 255, 0.9);  
    }  
      
    .control-btn.special {  
        width: 150px;  
        background: rgba(255, 215, 0, 0.6);  
        border-color: #FFD700;  
        font-size: 16px;  
    }  
      
    .control-btn.special:active {  
        background: rgba(255, 215, 0, 0.9);  
    }  
      
    #gameOver {  
        display: none;  
        position: fixed;  
        top: 50%;  
        left: 50%;  
        transform: translate(-50%, -50%);  
        background: rgba(0, 0, 0, 0.9);  
        padding: 40px;  
        border-radius: 20px;  
        text-align: center;  
        border: 3px solid #0f3460;  
    }  
      
    #gameOver h2 {  
        font-size: 36px;  
        margin: 0 0 20px 0;  
    }  
</style>  
```  
  
</head>  
<body>  
    <h1>⚔️ Strichmännchen Kampf ⚔️</h1>  
  
```  
<div class="mode-selection">  
    <button class="mode-btn active" onclick="setGameMode('pvp')">2 Spieler</button>  
    <button class="mode-btn" onclick="setGameMode('bot')">Gegen Bot</button>  
</div>  
  
<div class="player-info">  
    <div class="player player1">  
        <h3>Spieler 1 (Blau)</h3>  
        <div class="health-bar">  
            <div class="health-fill" id="health1" style="width: 100%">100 HP</div>  
        </div>  
    </div>  
    <div class="player player2">  
        <h3 id="player2-label">Spieler 2 (Rot)</h3>  
        <div class="health-bar">  
            <div class="health-fill" id="health2" style="width: 100%">100 HP</div>  
        </div>  
    </div>  
</div>  
  
<canvas id="gameCanvas" width="800" height="400"></canvas>  
  
<div class="touch-controls">  
    <div class="player-controls player1-controls">  
        <h4 style="text-align: center; margin: 0;">Spieler 1</h4>  
        <div class="control-row">  
            <div class="control-btn" id="p1-up">↑</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn" id="p1-left">←</div>  
            <div class="control-btn" id="p1-right">→</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn attack" id="p1-attack">ANGRIFF</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn special" id="p1-special">💨 GEHEIM</div>  
        </div>  
    </div>  
      
    <div class="player-controls player2-controls">  
        <h4 style="text-align: center; margin: 0;">Spieler 2</h4>  
        <div class="control-row">  
            <div class="control-btn" id="p2-up">↑</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn" id="p2-left">←</div>  
            <div class="control-btn" id="p2-right">→</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn attack" id="p2-attack">ANGRIFF</div>  
        </div>  
        <div class="control-row">  
            <div class="control-btn special" id="p2-special">💨 GEHEIM</div>  
        </div>  
    </div>  
</div>  
  
<div class="controls">  
    <p><strong>Spieler 1:</strong> W/A/S/D zum Bewegen | LEERTASTE zum Angreifen | Q für Geheimtrick (Pupsen)</p>  
    <p><strong>Spieler 2:</strong> Pfeiltasten zum Bewegen | ENTER zum Angreifen | SHIFT für Geheimtrick (Pupsen)</p>  
    <button onclick="resetGame()">Neues Spiel</button>  
</div>  
  
<div id="gameOver">  
    <h2 id="winnerText"></h2>  
    <button onclick="resetGame()">Nochmal spielen</button>  
</div>  
  
<script>  
    const canvas = document.getElementById('gameCanvas');  
    const ctx = canvas.getContext('2d');  
      
    let gameMode = 'pvp'; // 'pvp' oder 'bot'  
    let bloodParticles = [];  
      
    class BloodParticle {  
        constructor(x, y, color) {  
            this.x = x;  
            this.y = y;  
            this.vx = (Math.random() - 0.5) * 8;  
            this.vy = (Math.random() - 0.5) * 8 - 2;  
            this.size = Math.random() * 4 + 2;  
            this.life = 1.0;  
            this.gravity = 0.3;  
            this.color = color; // Spielerfarbe speichern  
        }  
          
        update() {  
            this.x += this.vx;  
            this.y += this.vy;  
            this.vy += this.gravity;  
            this.life -= 0.02;  
            return this.life > 0;  
        }  
          
        draw() {  
            // RGB-Werte aus der Spielerfarbe extrahieren  
            let r, g, b;  
            if (this.color === '#00d2ff') {  
                // Blau (Spieler 1)  
                r = 0;  
                g = 210;  
                b = 255;  
            } else {  
                // Rot (Spieler 2)  
                r = 255;  
                g = 65;  
                b = 108;  
            }  
              
            ctx.fillStyle = `rgba(${r}, ${g}, ${b}, ${this.life})`;  
            ctx.beginPath();  
            ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);  
            ctx.fill();  
        }  
    }  
      
    function createBloodEffect(x, y, playerColor) {  
        for (let i = 0; i < 15; i++) {  
            bloodParticles.push(new BloodParticle(x, y, playerColor));  
        }  
    }  
      
    function setGameMode(mode) {  
        gameMode = mode;  
        document.querySelectorAll('.mode-btn').forEach(btn => {  
            btn.classList.remove('active');  
        });  
        event.target.classList.add('active');  
          
        // Label aktualisieren  
        const player2Label = document.getElementById('player2-label');  
        if (mode === 'bot') {  
            player2Label.textContent = 'Bot (Rot)';  
            // Spieler 2 Controls verstecken  
            const p2Controls = document.querySelector('.player2-controls');  
            if (p2Controls) p2Controls.style.display = 'none';  
        } else {  
            player2Label.textContent = 'Spieler 2 (Rot)';  
            const p2Controls = document.querySelector('.player2-controls');  
            if (p2Controls) p2Controls.style.display = 'flex';  
        }  
          
        resetGame();  
    }  
      
    let player1 = {  
        x: 150,  
        y: 250,  
        health: 100,  
        velocityX: 0,  
        velocityY: 0,  
        attacking: false,  
        attackCooldown: 0,  
        facingRight: true,  
        color: '#00d2ff',  
        specialCooldown: 0,  
        fartEffect: false  
    };  
      
    let player2 = {  
        x: 650,  
        y: 250,  
        health: 100,  
        velocityX: 0,  
        velocityY: 0,  
        attacking: false,  
        attackCooldown: 0,  
        facingRight: false,  
        color: '#ff416c',  
        specialCooldown: 0,  
        fartEffect: false  
    };  
      
    const keys = {};  
    const gravity = 0.5;  
    const groundY = 300;  
    const moveSpeed = 5;  
    const jumpPower = 12;  
      
    // Bot KI  
    let botTimer = 0;  
    let botAction = null;  
      
    function updateBot() {  
        if (gameMode !== 'bot') return;  
          
        botTimer++;  
          
        const distance = Math.abs(player2.x - player1.x);  
        const verticalDist = Math.abs(player2.y - player1.y);  
          
        // Bot Entscheidungen  
        if (botTimer % 20 === 0) {  
            if (distance > 100) {  
                // Näher kommen  
                botAction = player2.x < player1.x ? 'right' : 'left';  
            } else if (distance < 50) {  
                // Zu nah, zurückweichen  
                botAction = player2.x < player1.x ? 'left' : 'right';  
            } else {  
                // Optimaler Abstand, angreifen oder ausweichen  
                if (Math.random() > 0.5 && player2.attackCooldown === 0) {  
                    botAction = 'attack';  
                } else {  
                    botAction = Math.random() > 0.5 ? 'jump' : null;  
                }  
            }  
        }  
          
        // Bot Aktionen ausführen  
        touchControls.p2.left = false;  
        touchControls.p2.right = false;  
        touchControls.p2.up = false;  
          
        if (botAction === 'left') {  
            touchControls.p2.left = true;  
        } else if (botAction === 'right') {  
            touchControls.p2.right = true;  
        } else if (botAction === 'jump' && player2.y >= groundY) {  
            touchControls.p2.up = true;  
            botAction = null;  
        } else if (botAction === 'attack' && player2.attackCooldown === 0) {  
            player2.attacking = true;  
            player2.attackCooldown = 30;  
            checkHit(player2, player1);  
            botAction = null;  
        }  
    }  
      
    // Touch-Steuerung  
    const touchControls = {  
        p1: { left: false, right: false, up: false },  
        p2: { left: false, right: false, up: false }  
    };  
      
    // Spieler 2 Touch-Steuerung  
    setupTouchControl('p2-left', { type: 'move', player: 'p2', direction: 'left' });  
    setupTouchControl('p2-right', { type: 'move', player: 'p2', direction: 'right' });  
    setupTouchControl('p2-up', { type: 'move', player: 'p2', direction: 'up' });  
    setupTouchControl('p2-attack', { type: 'attack', player: 'p2' });  
      
    // Special Move Touch-Steuerung  
    setupTouchControl('p1-special', { type: 'special', player: 'p1' });  
    setupTouchControl('p2-special', { type: 'special', player: 'p2' });  
      
    function activateSpecialMove(player) {  
        if (player.specialCooldown === 0) {  
            player.specialCooldown = 180; // 3 Sekunden Cooldown  
            player.fartEffect = true;  
              
            // Pups-Boost: Hoch fliegen  
            player.velocityY = -20;  
              
            // Zur anderen Seite fliegen  
            if (player.facingRight) {  
                player.velocityX = 15;  
            } else {  
                player.velocityX = -15;  
            }  
              
            setTimeout(() => {  
                player.fartEffect = false;  
            }, 500);  
        }  
    }  
      
    // Touch-Steuerung erweitern  
    function setupTouchControl(elementId, action) {  
        const element = document.getElementById(elementId);  
        if (!element) return;  
          
        element.addEventListener('touchstart', (e) => {  
            e.preventDefault();  
            if (action.type === 'move') {  
                touchControls[action.player][action.direction] = true;  
            } else if (action.type === 'attack') {  
                const player = action.player === 'p1' ? player1 : player2;  
                const opponent = action.player === 'p1' ? player2 : player1;  
                if (player.attackCooldown === 0) {  
                    player.attacking = true;  
                    player.attackCooldown = 30;  
                    checkHit(player, opponent);  
                }  
            } else if (action.type === 'special') {  
                const player = action.player === 'p1' ? player1 : player2;  
                activateSpecialMove(player);  
            }  
        });  
          
        element.addEventListener('touchend', (e) => {  
            e.preventDefault();  
            if (action.type === 'move') {  
                touchControls[action.player][action.direction] = false;  
            }  
        });  
          
        element.addEventListener('touchcancel', (e) => {  
            e.preventDefault();  
            if (action.type === 'move') {  
                touchControls[action.player][action.direction] = false;  
            }  
        });  
    }  
      
    // Spieler 1 Touch-Steuerung  
    setupTouchControl('p1-left', { type: 'move', player: 'p1', direction: 'left' });  
    setupTouchControl('p1-right', { type: 'move', player: 'p1', direction: 'right' });  
    setupTouchControl('p1-up', { type: 'move', player: 'p1', direction: 'up' });  
    setupTouchControl('p1-attack', { type: 'attack', player: 'p1' });  
      
    // Spieler 2 Touch-Steuerung  
    setupTouchControl('p2-left', { type: 'move', player: 'p2', direction: 'left' });  
    setupTouchControl('p2-right', { type: 'move', player: 'p2', direction: 'right' });  
    setupTouchControl('p2-up', { type: 'move', player: 'p2', direction: 'up' });  
    setupTouchControl('p2-attack', { type: 'attack', player: 'p2' });  
      
    // Special Move Touch-Steuerung (zweiter Aufruf)  
    setupTouchControl('p1-special', { type: 'special', player: 'p1' });  
    setupTouchControl('p2-special', { type: 'special', player: 'p2' });  
      
    document.addEventListener('keydown', (e) => {  
        keys[e.key.toLowerCase()] = true;  
          
        // Spieler 1 Angriff  
        if (e.key === ' ' && player1.attackCooldown === 0) {  
            player1.attacking = true;  
            player1.attackCooldown = 30;  
            checkHit(player1, player2);  
        }  
          
        // Spieler 1 Special Move  
        if (e.key.toLowerCase() === 'q') {  
            activateSpecialMove(player1);  
        }  
          
        // Spieler 2 Angriff  
        if (e.key === 'Enter' && player2.attackCooldown === 0) {  
            player2.attacking = true;  
            player2.attackCooldown = 30;  
            checkHit(player2, player1);  
        }  
          
        // Spieler 2 Special Move  
        if (e.key === 'Shift') {  
            activateSpecialMove(player2);  
        }  
    });  
      
    document.addEventListener('keyup', (e) => {  
        keys[e.key.toLowerCase()] = false;  
    });  
      
    function checkHit(attacker, defender) {  
        const distance = Math.abs(attacker.x - defender.x);  
        const verticalDist = Math.abs(attacker.y - defender.y);  
          
        if (distance < 80 && verticalDist < 50) {  
            defender.health -= 5;  
            updateHealthBar(defender === player1 ? 1 : 2);  
              
            // Blut-Effekt in der Farbe des getroffenen Spielers  
            createBloodEffect(defender.x, defender.y - 20, defender.color);  
              
            // Rückstoß  
            if (attacker.x < defender.x) {  
                defender.velocityX = 8;  
            } else {  
                defender.velocityX = -8;  
            }  
              
            if (defender.health <= 0) {  
                gameOver(attacker === player1 ? 1 : 2);  
            }  
        }  
    }  
      
    function updateHealthBar(playerNum) {  
        const player = playerNum === 1 ? player1 : player2;  
        const healthBar = document.getElementById('health' + playerNum);  
        const percentage = Math.max(0, player.health);  
        healthBar.style.width = percentage + '%';  
        healthBar.textContent = player.health + ' HP';  
    }  
      
    function gameOver(winner) {  
        document.getElementById('winnerText').textContent = 'Spieler ' + winner + ' gewinnt!';  
        document.getElementById('gameOver').style.display = 'block';  
    }  
      
    function resetGame() {  
        player1 = {  
            x: 150,  
            y: 250,  
            health: 100,  
            velocityX: 0,  
            velocityY: 0,  
            attacking: false,  
            attackCooldown: 0,  
            facingRight: true,  
            color: '#00d2ff',  
            specialCooldown: 0,  
            fartEffect: false  
        };  
          
        player2 = {  
            x: 650,  
            y: 250,  
            health: 100,  
            velocityX: 0,  
            velocityY: 0,  
            attacking: false,  
            attackCooldown: 0,  
            facingRight: false,  
            color: '#ff416c',  
            specialCooldown: 0,  
            fartEffect: false  
        };  
          
        bloodParticles = [];  
        botTimer = 0;  
        botAction = null;  
          
        updateHealthBar(1);  
        updateHealthBar(2);  
        document.getElementById('gameOver').style.display = 'none';  
    }  
      
    function updatePlayer(player, leftKey, rightKey, upKey, touchPlayer) {  
        // Bewegung (Tastatur oder Touch)  
        const leftPressed = keys[leftKey] || (touchPlayer && touchControls[touchPlayer].left);  
        const rightPressed = keys[rightKey] || (touchPlayer && touchControls[touchPlayer].right);  
        const upPressed = keys[upKey] || (touchPlayer && touchControls[touchPlayer].up);  
          
        if (leftPressed) {  
            player.velocityX = -moveSpeed;  
            player.facingRight = false;  
        } else if (rightPressed) {  
            player.velocityX = moveSpeed;  
            player.facingRight = true;  
        } else {  
            player.velocityX *= 0.8;  
        }  
          
        // Springen  
        if (upPressed && player.y >= groundY) {  
            player.velocityY = -jumpPower;  
        }  
          
        // Gravitation  
        player.velocityY += gravity;  
          
        // Position aktualisieren  
        player.x += player.velocityX;  
        player.y += player.velocityY;  
          
        // Boden  
        if (player.y > groundY) {  
            player.y = groundY;  
            player.velocityY = 0;  
        }  
          
        // Grenzen  
        player.x = Math.max(30, Math.min(770, player.x));  
          
        // Angriff-Cooldown  
        if (player.attackCooldown > 0) {  
            player.attackCooldown--;  
        }  
        if (player.attackCooldown === 0) {  
            player.attacking = false;  
        }  
          
        // Special-Cooldown  
        if (player.specialCooldown > 0) {  
            player.specialCooldown--;  
        }  
    }  
      
    function drawStickman(player) {  
        ctx.save();  
        ctx.translate(player.x, player.y);  
        if (!player.facingRight) {  
            ctx.scale(-1, 1);  
        }  
          
        // Pups-Wolke zeichnen  
        if (player.fartEffect) {  
            ctx.fillStyle = 'rgba(150, 150, 100, 0.6)';  
            ctx.beginPath();  
            ctx.ellipse(-15, 5, 12, 8, 0, 0, Math.PI * 2);  
            ctx.fill();  
            ctx.beginPath();  
            ctx.ellipse(-10, 10, 8, 6, 0, 0, Math.PI * 2);  
            ctx.fill();  
            ctx.beginPath();  
            ctx.ellipse(-20, 8, 6, 5, 0, 0, Math.PI * 2);  
            ctx.fill();  
        }  
          
        ctx.strokeStyle = player.color;  
        ctx.lineWidth = 3;  
        ctx.lineCap = 'round';  
          
        // Kopf  
        ctx.beginPath();  
        ctx.arc(0, -40, 10, 0, Math.PI * 2);  
        ctx.stroke();  
          
        // Körper  
        ctx.beginPath();  
        ctx.moveTo(0, -30);  
        ctx.lineTo(0, -10);  
        ctx.stroke();  
          
        // Arme  
        ctx.beginPath();  
        ctx.moveTo(0, -25);  
        if (player.attacking) {  
            ctx.lineTo(25, -20);  
        } else {  
            ctx.lineTo(15, -15);  
        }  
        ctx.stroke();  
          
        ctx.beginPath();  
        ctx.moveTo(0, -25);  
        ctx.lineTo(-10, -20);  
        ctx.stroke();  
          
        // Beine  
        ctx.beginPath();  
        ctx.moveTo(0, -10);  
        ctx.lineTo(-8, 0);  
        ctx.stroke();  
          
        ctx.beginPath();  
        ctx.moveTo(0, -10);  
        ctx.lineTo(8, 0);  
        ctx.stroke();  
          
        // Katana (immer sichtbar)  
        ctx.strokeStyle = '#ffffff';  
        ctx.lineWidth = 3;  
          
        if (player.attacking) {  
            // Angriffs-Position (ausgestreckt)  
            ctx.beginPath();  
            ctx.moveTo(25, -20);  
            ctx.lineTo(55, -25);  
            ctx.stroke();  
              
            // Katana Griff  
            ctx.fillStyle = '#8B4513';  
            ctx.fillRect(20, -22, 10, 4);  
              
            // Katana Guard (Tsuba)  
            ctx.fillStyle = '#FFD700';  
            ctx.fillRect(28, -24, 3, 8);  
        } else {  
            // Ruhe-Position (am Gürtel/Rücken)  
            ctx.beginPath();  
            ctx.moveTo(5, -15);  
            ctx.lineTo(5, -35);  
            ctx.stroke();  
              
            // Katana Griff  
            ctx.fillStyle = '#8B4513';  
            ctx.fillRect(3, -18, 4, 8);  
              
            // Katana Guard (Tsuba)  
            ctx.fillStyle = '#FFD700';  
            ctx.fillRect(2, -18, 6, 2);  
        }  
          
        ctx.restore();  
    }  
      
    function draw() {  
        ctx.clearRect(0, 0, canvas.width, canvas.height);  
          
        // Boden  
        ctx.fillStyle = '#0a2e4d';  
        ctx.fillRect(0, groundY + 10, canvas.width, canvas.height - groundY - 10);  
          
        // Blut-Partikel zeichnen und aktualisieren  
        bloodParticles = bloodParticles.filter(particle => {  
            const alive = particle.update();  
            if (alive) particle.draw();  
            return alive;  
        });  
          
        drawStickman(player1);  
        drawStickman(player2);  
    }  
      
    function gameLoop() {  
        updateBot();  
        updatePlayer(player1, 'a', 'd', 'w', 'p1');  
        updatePlayer(player2, 'arrowleft', 'arrowright', 'arrowup', 'p2');  
        draw();  
        requestAnimationFrame(gameLoop);  
    }  
      
    gameLoop();  
</script>  
```  
  
</body>  
</html>  
