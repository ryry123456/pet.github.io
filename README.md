<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>毛孩照護完全指南</title>
    <style>
        :root {
            --primary-yellow: #FFD54F;
            --light-yellow: #FFF9C4;
            --white: #FFFFFF;
            --text-dark: #3E2723;
            --danger-red: #E53935;
            --safe-green: #43A047;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--white);
            color: var(--text-dark);
            margin: 0;
            padding: 0;
            line-height: 1.8;
        }

        /* 頂部橫幅 */
        header {
            background-color: var(--primary-yellow);
            color: var(--text-dark);
            text-align: center;
            padding: 40px 20px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        header h1 {
            font-size: 32px;
            margin: 0;
            position: relative;
            z-index: 2;
        }

        /* 動態貼圖動畫 */
        .sticker {
            font-size: 40px;
            position: absolute;
            z-index: 1;
        }

        .dog-sticker {
            bottom: 10px;
            left: 20%;
            animation: bounce 2s infinite ease-in-out;
        }

        .cat-sticker {
            bottom: 10px;
            right: 20%;
            animation: wave 2.5s infinite ease-in-out;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        @keyframes wave {
            0%, 100% { transform: rotate(-15deg); }
            50% { transform: rotate(15deg); }
        }

        /* 內容區塊 */
        .container {
            max-width: 900px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .pet-section {
            background-color: var(--light-yellow);
            border: 3px solid var(--primary-yellow);
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 40px;
            box-shadow: 0 8px 15px rgba(255, 213, 79, 0.2);
        }

        h2 {
            text-align: center;
            color: #F57F17;
            font-size: 28px;
            border-bottom: 2px dashed var(--primary-yellow);
            padding-bottom: 15px;
        }

        h3 {
            color: #E65100;
            background-color: var(--white);
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            margin-top: 25px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        /* 飲食清單樣式 */
        .food-box {
            background: var(--white);
            padding: 15px;
            border-radius: 10px;
        }

        .can-eat h4 { color: var(--safe-green); }
        .cannot-eat h4 { color: var(--danger-red); }

        ul { padding-left: 20px; }
        li { margin-bottom: 8px; }

        /* 緊急送醫區塊 */
        .emergency-box {
            background-color: #FFEBEE;
            border-left: 6px solid var(--danger-red);
            padding: 15px 20px;
            border-radius: 0 10px 10px 0;
            margin-top: 20px;
        }
        
        .emergency-box h4 {
            color: var(--danger-red);
            margin-top: 0;
            font-size: 20px;
        }

        /* 手機版排版調整 */
        @media (max-width: 768px) {
            .grid-2 { grid-template-columns: 1fr; }
            .dog-sticker { left: 5%; }
            .cat-sticker { right: 5%; }
        }
    </style>
</head>
<body>

    <header>
        <div class="sticker dog-sticker">🐕</div>
        <h1>🐾 毛孩照護完全指南 🐾</h1>
        <p>最完善的貓狗飲食、習性與健康照護手冊</p>
        <div class="sticker cat-sticker">🐈</div>
    </header>

    <div class="container">
        
        <!-- 狗狗專區 -->
        <div class="pet-section">
            <h2>🐶 狗狗篇：忠心活潑的伴侶</h2>
            
            <div class="grid-2">
                <div class="food-box can-eat">
                    <h4>✅ 可以吃甚麼（需無調味、煮熟）</h4>
                    <ul>
                        <li>雞肉、牛肉、瘦豬肉</li>
                        <li>蘋果（去籽）、香蕉、藍莓</li>
                        <li>胡蘿蔔、南瓜、高麗菜</li>
                        <li>無糖燕麥、白飯</li>
                    </ul>
                </div>
                <div class="food-box cannot-eat">
                    <h4>❌ 絕對不能吃（具毒性）</h4>
                    <ul>
                        <li>巧克力、咖啡因（引發心臟問題）</li>
                        <li>葡萄與葡萄乾（導致急性腎衰竭）</li>
                        <li>洋蔥、大蒜、青蔥（破壞紅血球）</li>
                        <li>夏威夷豆、木醣醇（口香糖中常見）</li>
                    </ul>
                </div>
            </div>

            <h3>📍 天性與習性</h3>
            <p>狗狗是群居動物，需要明確的社會階級與領袖。牠們擁有極強的嗅覺與聽覺，精力充沛，透過啃咬、吠叫和嗅聞來探索世界。戶外活動對牠們的心理健康至關重要。</p>

            <h3>❤️ 如何培養感情</h3>
            <p><strong>陪伴與遊戲：</strong>每天定時散步、玩拋接球或拔河遊戲。狗狗非常重視「共同活動」。<br>
               <strong>正向訓練：</strong>利用小零食進行簡單指令訓練（坐下、握手），這能建立信任感並讓牠知道你是領導者。<br>
               <strong>肢體接觸：</strong>輕柔地撫摸牠們的下巴、耳後和胸口，避免一開始就直接拍打頭頂。</p>

            <h3>🩺 日常健康檢查</h3>
            <ul>
                <li><strong>毛髮與皮膚：</strong>毛髮應有光澤，皮膚無紅腫、皮屑或寄生蟲。</li>
                <li><strong>五官：</strong>眼睛明亮無過多分泌物；牙齦應呈粉紅色；耳朵乾淨無異味。</li>
                <li><strong>排泄物：</strong>糞便成形且能輕易撿起，尿液呈淡黃色。</li>
            </ul>

            <div class="emergency-box">
                <h4>🚨 需盡速送醫的危險情況</h4>
                <ul>
                    <li><strong>胃扭轉前兆：</strong>肚子異常腫脹、不斷作嘔卻吐不出東西、極度焦躁。</li>
                    <li><strong>呼吸困難：</strong>舌頭或牙齦發紫/蒼白、喘氣聲異常沉重。</li>
                    <li><strong>神經症狀：</strong>抽搐、癲癇、走路東倒西歪、頭部異常傾斜。</li>
                    <li><strong>極度虛弱：</strong>超過24小時拒絕進食且精神極度萎靡。</li>
                </ul>
            </div>
        </div>

        <!-- 貓咪專區 -->
        <div class="pet-section">
            <h2>🐱 貓咪篇：優雅獨立的獵手</h2>
            
            <div class="grid-2">
                <div class="food-box can-eat">
                    <h4>✅ 可以吃甚麼（需無調味、煮熟）</h4>
                    <ul>
                        <li>水煮雞胸肉、牛肉</li>
                        <li>大部分的魚類（需去骨去刺）</li>
                        <li>少量南瓜、地瓜（幫助化毛與消化）</li>
                        <li>專屬貓草、木天蓼</li>
                    </ul>
                </div>
                <div class="food-box cannot-eat">
                    <h4>❌ 絕對不能吃（具毒性）</h4>
                    <ul>
                        <li>百合花（所有部位皆具劇毒，導致腎衰竭）</li>
                        <li>洋蔥、大蒜等蔥韭類</li>
                        <li>巧克力、茶、咖啡</li>
                        <li>人類的藥物（如普拿疼對貓是致命毒藥）</li>
                        <li>柑橘類水果及精油</li>
                    </ul>
                </div>
            </div>

            <h3>📍 天性與習性</h3>
            <p>貓咪是天生的獨行獵手，喜歡隱蔽、高處的空間以獲得安全感。牠們有強烈的領域意識，天生需要磨爪來留下氣味並保養指甲。對於環境的改變非常敏感，容易感到壓力。</p>

            <h3>❤️ 如何培養感情</h3>
            <p><strong>尊重空間：</strong>不要強抱貓咪，讓牠們主動靠近你。當貓咪主動蹭你時，才是最佳的互動時機。<br>
               <strong>模擬狩獵：</strong>每天使用逗貓棒與牠們玩耍 10-15 分鐘，消耗精力並滿足狩獵本能。<br>
               <strong>「緩慢眨眼」：</strong>看著貓咪的眼睛緩慢閉上再睜開，這在貓咪語言中代表「我信任你、我愛你」。</p>

            <h3>🩺 日常健康檢查</h3>
            <ul>
                <li><strong>食慾與飲水：</strong>貓咪非常能忍痛，食慾下降通常是生病的第一徵兆。</li>
                <li><strong>貓砂盆觀察：</strong>每天記錄尿塊大小與糞便形狀，頻繁進出貓砂盆卻沒排泄是警訊。</li>
                <li><strong>行為改變：</strong>原本親人的貓突然躲在陰暗角落不出來，或是性情突然變得暴躁。</li>
            </ul>

            <div class="emergency-box">
                <h4>🚨 需盡速送醫的危險情況</h4>
                <ul>
                    <li><strong>尿閉（無法排尿）：</strong>頻繁蹲貓砂盆、痛苦哀嚎、滴尿，這可能導致急性腎衰竭（公貓尤其常見），是致死率極高的急症！</li>
                    <li><strong>張口呼吸：</strong>貓咪正常情況下絕對不會像狗一樣張嘴喘氣，這代表嚴重的呼吸或心臟問題。</li>
                    <li><strong>頻繁嘔吐：</strong>一天內連續嘔吐多次，且伴隨精神不振。</li>
                    <li><strong>誤食異物/毒物：</strong>吞下線繩、巧拼，或是啃食了百合花等有毒植物。</li>
                </ul>
            </div>
        </div>

    </div>

</body>
</html>
