<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LOVE.EXE - System</title>
    <style>
        body {
            background-color: #D36B8B;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        .app-window {
            width: 90%;
            max-width: 340px;
            background-color: #F194B4;
            border: 3px solid #000000;
            border-radius: 10px;
            box-shadow: 5px 5px 0px #000000;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        .title-bar {
            background-color: #B03A62;
            padding: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid #000000;
        }
        .window-dots {
            display: flex;
            gap: 5px;
        }
        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            border: 1px solid #000000;
        }
        .dot-red { background-color: #FF5F56; }
        .dot-yellow { background-color: #FFBD2E; }
        .dot-green { background-color: #27C93F; }
        .title-text {
            color: #FFFFFF;
            font-size: 12px;
            font-weight: bold;
        }
        .app-content {
            padding: 25px;
            text-align: center;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            min-height: 320px;
        }
        h2 { 
            margin-top: 0; 
            color: #000000; 
            font-size: 22px;
        }
        p { 
            color: #222222; 
            font-size: 16px; 
            line-height: 1.6; 
        }
        .custom-button {
            background-color: #FFFFFF;
            border: 2px solid #000000;
            padding: 12px 24px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 3px 3px 0px #000000;
            border-radius: 5px;
            transition: transform 0.1s, box-shadow 0.1s;
        }
        .custom-button:active {
            box-shadow: 1px 1px 0px #000000;
            transform: translate(2px, 2px);
        }
        .button-yes { 
            background-color: #4CAF50; 
            color: #FFFFFF; 
        }
        .button-no { 
            background-color: #F44336; 
            color: #FFFFFF; 
            position: absolute; 
            transition: all 0.1s ease;
        }
        .buttons-wrapper {
            margin-top: 30px;
            display: flex;
            justify-content: space-around;
            position: relative;
            height: 70px;
            align-items: center;
        }
        .hidden-stage { 
            display: none !important; 
        }
        .progress-container {
            width: 100%;
            background-color: #E0E0E0;
            border: 2px solid #000000;
            height: 20px;
            margin-top: 25px;
            border-radius: 5px;
            overflow: hidden;
        }
        .progress-bar-fill {
            height: 100%;
            width: 0%;
            background-color: #B03A62;
            transition: width 0.4s ease;
        }
    </style>
</head>
<body>

<div class="app-window">
    <div class="title-bar">
        <div class="window-dots">
            <div class="dot dot-red"></div>
            <div class="dot dot-yellow"></div>
            <div class="dot dot-green"></div>
        </div>
        <div class="title-text">LOVE.EXE - System</div>
    </div>

    <!-- Stage 0: Welcome Screen -->
    <div id="stage-welcome" class="app-content">
        <h2>ئاگادارییەکی گرنگ! ⚠️</h2>
        <p>سیستەمەکەمان ڕێژەیەکی نائاسایی لە شیرینی لە تۆدا دۆزیوەتەوە، پێویستە پشکنین بکەین!</p>
        <button class="custom-button" onclick="startProcess()">دەستپێکردنی پشکنین</button>
    </div>

    <!-- Stage 1: Loading Screen -->
    <div id="stage-loading" class="app-content hidden-stage">
        <p id="status-message">خەریکی شیکردنەوەی دڵتین...</p>
        <div class="progress-container">
            <div id="bar-fill" class="progress-bar-fill"></div>
        </div>
    </div>

    <!-- Stage 2: Question Screen -->
    <div id="stage-question" class="app-content hidden-stage">
        <h2 style="color: #B03A62;">ئەنجامەکان دەرکەوتن!</h2>
        <p>ئایا ئامادەی تا کۆتایی تەمەن بەرگەی گاڵتە بێزارکەرەکانم بگریت و پێکەوە شەڕی گرانی بازاڕ بکەین؟</p>
        <div class="buttons-wrapper">
            <button class="custom-button button-yes" onclick="finishHack()">بەڵێ، بێگومان!</button>
            <button class="custom-button button-no" id="btn-no" onmouseover="escapeButton()" onclick="escapeButton()">نەخێر</button>
        </div>
    </div>

    <!-- Stage 3: Success Screen -->
    <div id="stage-success" class="app-content hidden-stage">
        <h2>هاکەکە سەرکەوتوو بوو! 🎉</h2>
        <p>ئیتر ڕزگارت نابێت لێم! بە فەرمی بوویت بە موڵکی من. زۆرم خۆشدەوێیت! 💖</p>
    </div>
</div>

<script>
    function startProcess() {
        document.getElementById('stage-welcome').classList.add('hidden-stage');
        document.getElementById('stage-loading').classList.remove('hidden-stage');
        
        const bar = document.getElementById('bar-fill');
        const msg = document.getElementById('status-message');
        
        // Simulating the stages from the video 1398335746000050669.mp4
        setTimeout(() => { bar.style.width = '25%'; msg.innerText = 'دابەزاندنی خۆشەویستی...'; }, 800);
        setTimeout(() => { bar.style.width = '50%'; msg.innerText = 'تێپەڕاندنی قۆناغی هاوڕێیەتی...'; }, 1600);
        setTimeout(() => { bar.style.width = '75%'; msg.innerText = 'پێکەوەبەستنی ترپەی دڵەکان...'; }, 2400);
        setTimeout(() => { bar.style.width = '100%'; msg.innerText = 'ئامادەیە بۆ پرسیارە گەورەکە!'; }, 3200);
        
        setTimeout(() => {
            document.getElementById('stage-loading').classList.add('hidden-stage');
            document.getElementById('stage-question').classList.remove('hidden-stage');
        }, 4000);
    }

    function escapeButton() {
        const button = document.getElementById('btn-no');
        
        // Generate random position within the card boundaries
        let randomX = Math.floor(Math.random() * 160) + 10;
        let randomY = Math.floor(Math.random() * 100) - 50;

        button.style.left = randomX + 'px';
        button.style.top = randomY + 'px';
    }

    function finishHack() {
        document.getElementById('stage-question').classList.add('hidden-stage');
        document.getElementById('stage-success').classList.remove('hidden-stage');
    }
</script>

</body>
</html>
