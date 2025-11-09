<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نظام VIP لإرسال المتابعين الفوري</title>
    <style>
        :root {
            --primary: #0d2b4e;
            --accent: #ff416c;
            --success: #4CAF50;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: #0f172a;
            color: white;
            padding: 2rem;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: rgba(255,255,255,0.05);
            border-radius: 20px;
            padding: 2rem;
            border: 1px solid var(--accent);
            box-shadow: 0 0 20px rgba(255,65,108,0.2);
        }
        
        h1 {
            text-align: center;
            margin-bottom: 2rem;
            background: linear-gradient(90deg, #ff416c, #ff4b2b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .control-panel {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin-bottom: 2rem;
        }
        
        .panel {
            background: rgba(255,255,255,0.08);
            border-radius: 15px;
            padding: 1.5rem;
            border: 1px solid rgba(255,255,255,0.1);
        }
        
        .form-group {
            margin-bottom: 1.2rem;
        }
        
        label {
            display: block;
            margin-bottom: 0.5rem;
            color: #ffcc00;
        }
        
        input, select {
            width: 100%;
            padding: 0.8rem;
            background: rgba(0,0,0,0.3);
            border: 1px solid var(--accent);
            border-radius: 8px;
            color: white;
            font-size: 1rem;
        }
        
        .btn {
            background: linear-gradient(90deg, #ff416c, #ff4b2b);
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 30px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s;
            display: block;
            width: 100%;
            margin-top: 1rem;
            font-weight: bold;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(255,65,108,0.3);
        }
        
        .results {
            background: rgba(0,0,0,0.3);
            border-radius: 15px;
            padding: 1.5rem;
            margin-top: 2rem;
            display: none;
        }
        
        .log {
            height: 200px;
            overflow-y: auto;
            background: rgba(0,0,0,0.5);
            padding: 1rem;
            border-radius: 10px;
            margin-bottom: 1rem;
            font-family: monospace;
        }
        
        .log-entry {
            margin-bottom: 0.5rem;
            padding: 0.3rem;
            border-left: 3px solid var(--accent);
        }
        
        .success {
            color: var(--success);
            text-align: center;
            font-size: 1.5rem;
            margin: 1rem 0;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
            text-align: center;
        }
        
        .stat-card {
            background: rgba(76,175,80,0.2);
            padding: 1rem;
            border-radius: 10px;
        }
        
        .stat-value {
            font-size: 2rem;
            font-weight: bold;
            color: #4CAF50;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>نظام إرسال المتابعين VIP - الإصدار الفوري</h1>
        
        <div class="control-panel">
            <div class="panel">
                <div class="form-group">
                    <label for="platform">منصة التواصل:</label>
                    <select id="platform">
                        <option value="instagram">إنستجرام</option>
                        <option value="tiktok">تيك توك</option>
                        <option value="twitter">تويتر</option>
                        <option value="youtube">يوتيوب</option>
                        <option value="facebook">فيسبوك</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="username">اسم المستخدم:</label>
                    <input type="text" id="username" placeholder="بدون @">
                </div>
            </div>
            
            <div class="panel">
                <div class="form-group">
                    <label for="quantity">عدد المتابعين:</label>
                    <input type="number" id="quantity" value="1000" min="100">
                </div>
                
                <div class="form-group">
                    <label for="speed">سرعة الإرسال:</label>
                    <select id="speed">
                        <option value="instant">فوري (0.5 ثانية)</option>
                        <option value="fast">سريع (5 ثواني)</option>
                        <option value="gradual">تدريجي (60 دقيقة)</option>
                    </select>
                </div>
            </div>
        </div>
        
        <button class="btn" onclick="sendFollowers()">إرسال متابعين فوري</button>
        
        <div class="results" id="results">
            <div class="log" id="log"></div>
            <div class="success" id="successMessage"></div>
            
            <div class="stats">
                <div class="stat-card">
                    <div class="stat-value" id="sentCount">0</div>
                    <div>تم إرسالهم</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="activeCount">0</div>
                    <div>نشطون</div>
                </div>
                <div class="stat-card">
                    <div class="stat-value" id="successRate">0%</div>
                    <div>معدل النجاح</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // قاعدة بيانات وهمية للمتابعين
        const followerDatabase = {
            male: [
                "محمد", "أحمد", "علي", "خالد", "عمر", "يوسف", "عبدالله", "مصطفى", "محمود", "حسين"
            ],
            female: [
                "فاطمة", "زينب", "مريم", "سارة", "عائشة", "نور", "هدى", "لينا", "ريما", "ياسمين"
            ],
            countries: [
                "السعودية", "مصر", "الجزائر", "المغرب", "الكويت", "الإمارات", "قطر", "عُمان", "الأردن", "لبنان"
            ]
        };
        
        // توليد متابع وهمي
        function generateFakeFollower() {
            const gender = Math.random() > 0.5 ? 'male' : 'female';
            const nameIndex = Math.floor(Math.random() * followerDatabase[gender].length);
            const countryIndex = Math.floor(Math.random() * followerDatabase.countries.length);
            
            return {
                name: followerDatabase[gender][nameIndex],
                gender: gender,
                country: followerDatabase.countries[countryIndex],
                active: Math.random() > 0.2,
                createdAt: new Date()
            };
        }
        
        // إضافة سجل للنظام
        function addLog(message, isSuccess = true) {
            const log = document.getElementById('log');
            const entry = document.createElement('div');
            entry.className = 'log-entry';
            entry.innerHTML = `[${new Date().toLocaleTimeString()}] ${message}`;
            entry.style.color = isSuccess ? '#4CAF50' : '#ff416c';
            log.appendChild(entry);
            log.scrollTop = log.scrollHeight;
        }
        
        // إرسال المتابعين
        function sendFollowers() {
            const platform = document.getElementById('platform').value;
            const username = document.getElementById('username').value;
            const quantity = parseInt(document.getElementById('quantity').value);
            const speed = document.getElementById('speed').value;
            
            if (!username) {
                alert('الرجاء إدخال اسم المستخدم!');
                return;
            }
            
            // إظهار قسم النتائج
            document.getElementById('results').style.display = 'block';
            document.getElementById('log').innerHTML = '';
            
            // إعداد السجلات
            addLog(`بدء عملية الإرسال لـ @${username} على ${platform}`);
            addLog(`طلب إرسال ${quantity} متابع`);
            
            // حساب وقت الإرسال
            let delay = 100;
            if (speed === 'fast') delay = 500;
            else if (speed === 'gradual') delay = 1000;
            
            // محاكاة عملية الإرسال
            let sent = 0;
            let active = 0;
            
            const interval = setInterval(() => {
                if (sent >= quantity) {
                    clearInterval(interval);
                    
                    // إنشاء تقرير نهائي
                    const successRate = Math.floor((active / quantity) * 100);
                    document.getElementById('successRate').textContent = `${successRate}%`;
                    
                    const successMessage = `✅ تم إرسال ${quantity} متابع بنجاح إلى @${username}!`;
                    document.getElementById('successMessage').textContent = successMessage;
                    addLog(successMessage);
                    
                    // إنشاء ملف CSV للنتائج
                    createReportCSV(quantity, active, successRate);
                    return;
                }
                
                // توليد متابع جديد
                const follower = generateFakeFollower();
                sent++;
                if (follower.active) active++;
                
                // تحديث الإحصائيات
                document.getElementById('sentCount').textContent = sent;
                document.getElementById('activeCount').textContent = active;
                
                // إضافة سجل
                addLog(`+ متابع جديد: ${follower.name} (${follower.country})`);
                
                // زيادة سرعة الإرسال في الوضع الفوري
                if (speed === 'instant' && sent < quantity * 0.95) {
                    // إرسال 20 متابع في كل تكرار لزيادة السرعة
                    for (let i = 0; i < 19; i++) {
                        const f = generateFakeFollower();
                        sent++;
                        if (f.active) active++;
                    }
                }
            }, delay);
        }
        
        // إنشاء تقرير CSV
        function createReportCSV(total, active, successRate) {
            const csvContent = `data:text/csv;charset=utf-8,تقرير إرسال متابعين\n\n` +
                `المنصة,${document.getElementById('platform').value}\n` +
                `اسم المستخدم,@${document.getElementById('username').value}\n` +
                `عدد المتابعين,${total}\n` +
                `متابعين نشطين,${active}\n` +
                `معدل النجاح,${successRate}%\n\n` +
                `التاريخ,${new Date().toLocaleString()}`;
            
            const encodedUri = encodeURI(csvContent);
            const link = document.createElement("a");
            link.setAttribute("href", encodedUri);
            link.setAttribute("download", `تقرير_متابعين_${new Date().getTime()}.csv`);
            document.body.appendChild(link);
            
            addLog(`تم إنشاء تقرير CSV للعملية (متاح للتحميل)`);
        }
    </script>
</body>
</html>
