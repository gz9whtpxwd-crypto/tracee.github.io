# tracee.github.io

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HACKED BY RIVATOR</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
            -webkit-touch-callout: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: #000;
            color: #fff;
            overflow: hidden;
            height: 100vh;
            position: relative;
            cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 28 28"><circle cx="14" cy="14" r="12" fill="%23ff6b6b" opacity="0.9"/><circle cx="10" cy="12" r="1.5" fill="%23fff"/><circle cx="18" cy="12" r="1.5" fill="%23fff"/><path d="M10 17c0 2 1.8 3.5 4 3.5s4-1.5 4-3.5" stroke="%23fff" stroke-width="1.5" fill="none" stroke-linecap="round"/></svg>') 14 14, auto;
        }

        a, button, .discord-button {
            cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 28 28"><circle cx="14" cy="14" r="12" fill="%235865F2" opacity="0.9"/><circle cx="10" cy="12" r="1.5" fill="%23fff"/><circle cx="18" cy="12" r="1.5" fill="%23fff"/><path d="M10 17c0 2 1.8 3.5 4 3.5s4-1.5 4-3.5" stroke="%23fff" stroke-width="1.5" fill="none" stroke-linecap="round"/></svg>') 14 14, pointer;
        }

        /* Prevent text selection highlighting */
        ::selection {
            background: transparent;
        }

        ::-moz-selection {
            background: transparent;
        }

        /* Particle Canvas */
        #particles-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
        }

        /* Glowing Orbs Background */
        .orbs-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            overflow: hidden;
        }

        .orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(60px);
            opacity: 0.6;
            animation: float 20s infinite ease-in-out;
        }

        .orb-1 {
            width: 400px;
            height: 400px;
            background: #ff00ff;
            top: -100px;
            left: -100px;
            animation-delay: 0s;
        }

        .orb-2 {
            width: 300px;
            height: 300px;
            background: #00ffff;
            bottom: -50px;
            right: -50px;
            animation-delay: 5s;
        }

        .orb-3 {
            width: 350px;
            height: 350px;
            background: #ffff00;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            animation-delay: 10s;
        }

        .orb-4 {
            width: 250px;
            height: 250px;
            background: #ff0080;
            top: 20%;
            right: 20%;
            animation-delay: 15s;
        }

        @keyframes float {
            0%, 100% {
                transform: translate(0, 0) scale(1);
            }
            25% {
                transform: translate(100px, -100px) scale(1.2);
            }
            50% {
                transform: translate(-50px, 50px) scale(0.8);
            }
            75% {
                transform: translate(50px, 100px) scale(1.1);
            }
        }

        /* Main Container */
        .container {
            position: relative;
            z-index: 10;
            padding: 20px;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 60px;
            position: relative;
        }

        .header h1 {
            font-size: 5em;
            font-weight: 900;
            letter-spacing: 10px;
            margin-bottom: 30px;
            text-transform: uppercase;
            background: linear-gradient(45deg, #ff00ff, #00ffff, #ffff00, #ff0080, #00ff80);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: gradientShift 3s ease infinite, glow 2s ease-in-out infinite alternate;
            text-shadow: 0 0 30px rgba(255, 0, 255, 0.5);
            position: relative;
        }

        @keyframes gradientShift {
            0% {
                background-position: 0% 50%;
            }
            50% {
                background-position: 100% 50%;
            }
            100% {
                background-position: 0% 50%;
            }
        }

        @keyframes glow {
            from {
                filter: drop-shadow(0 0 20px rgba(255, 0, 255, 0.5));
            }
            to {
                filter: drop-shadow(0 0 40px rgba(0, 255, 255, 0.8));
            }
        }

        .header .subtitle {
            font-size: 6em;
            font-weight: 900;
            letter-spacing: 15px;
            margin-top: 30px;
            animation: colorShift 2s infinite, pulse 3s infinite;
            text-transform: uppercase;
            position: relative;
            z-index: 20;
            line-height: 1.2;
        }
        
        @keyframes rivatorGlow {
            0%, 100% {
                filter: drop-shadow(0 0 10px rgba(255, 0, 255, 0.4));
                transform: scale(1);
            }
            50% {
                filter: drop-shadow(0 0 15px rgba(0, 255, 255, 0.5));
                transform: scale(1.01);
            }
        }

        @keyframes colorShift {
            0% {
                color: #ff00ff;
                text-shadow: 
                    0 0 10px rgba(255, 0, 255, 0.6),
                    0 0 20px rgba(255, 0, 255, 0.4),
                    0 0 30px rgba(255, 0, 255, 0.2);
            }
            20% {
                color: #00ffff;
                text-shadow: 
                    0 0 10px rgba(0, 255, 255, 0.6),
                    0 0 20px rgba(0, 255, 255, 0.4),
                    0 0 30px rgba(0, 255, 255, 0.2);
            }
            40% {
                color: #ffff00;
                text-shadow: 
                    0 0 10px rgba(255, 255, 0, 0.6),
                    0 0 20px rgba(255, 255, 0, 0.4),
                    0 0 30px rgba(255, 255, 0, 0.2);
            }
            60% {
                color: #ff0080;
                text-shadow: 
                    0 0 10px rgba(255, 0, 128, 0.6),
                    0 0 20px rgba(255, 0, 128, 0.4),
                    0 0 30px rgba(255, 0, 128, 0.2);
            }
            80% {
                color: #00ff80;
                text-shadow: 
                    0 0 10px rgba(0, 255, 128, 0.6),
                    0 0 20px rgba(0, 255, 128, 0.4),
                    0 0 30px rgba(0, 255, 128, 0.2);
            }
            100% {
                color: #ff00ff;
                text-shadow: 
                    0 0 10px rgba(255, 0, 255, 0.6),
                    0 0 20px rgba(255, 0, 255, 0.4),
                    0 0 30px rgba(255, 0, 255, 0.2);
            }
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.02);
            }
        }

        @keyframes textGlow {
            0%, 100% {
                filter: blur(0px);
            }
            50% {
                filter: blur(2px);
            }
        }

        /* Info Cards */
        .info-grid {
            display: none;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            width: 90%;
            max-width: 1200px;
            margin-top: 40px;
        }

        .info-grid.show {
            display: grid;
        }

        .info-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 2px solid transparent;
            border-radius: 15px;
            padding: 25px;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            animation: cardFadeIn 0.8s forwards;
            opacity: 0;
        }

        .info-card:nth-child(1) { animation-delay: 0.2s; }
        .info-card:nth-child(2) { animation-delay: 0.4s; }
        .info-card:nth-child(3) { animation-delay: 0.6s; }
        .info-card:nth-child(4) { animation-delay: 0.8s; }
        .info-card:nth-child(5) { animation-delay: 1.0s; }
        .info-card:nth-child(6) { animation-delay: 1.2s; }

        .info-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            animation: shine 3s infinite;
        }

        .info-card:hover {
            transform: translateY(-10px) scale(1.05);
            border-color: #ff00ff;
            box-shadow: 
                0 10px 30px rgba(255, 0, 255, 0.3),
                inset 0 0 20px rgba(255, 0, 255, 0.1);
        }

        @keyframes cardFadeIn {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes shine {
            0% {
                left: -100%;
            }
            100% {
                left: 100%;
            }
        }

        .info-label {
            font-size: 0.9em;
            color: #00ffff;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 10px;
            font-weight: bold;
            text-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
        }

        .info-value {
            font-size: 1.3em;
            color: #ffff00;
            font-weight: bold;
            text-shadow: 
                0 0 10px rgba(255, 255, 0, 0.8),
                0 0 20px rgba(255, 255, 0, 0.5);
            word-break: break-word;
        }

        /* Animated Background Lines */
        .lines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 2;
            pointer-events: none;
        }

        .line {
            position: absolute;
            width: 2px;
            height: 100%;
            background: linear-gradient(to bottom, transparent, rgba(255, 0, 255, 0.3), transparent);
            animation: lineMove 10s infinite;
        }

        .line:nth-child(1) { left: 10%; animation-delay: 0s; }
        .line:nth-child(2) { left: 30%; animation-delay: 2s; }
        .line:nth-child(3) { left: 50%; animation-delay: 4s; }
        .line:nth-child(4) { left: 70%; animation-delay: 6s; }
        .line:nth-child(5) { left: 90%; animation-delay: 8s; }

        @keyframes lineMove {
            0% {
                transform: translateY(-100%);
                opacity: 0;
            }
            50% {
                opacity: 1;
            }
            100% {
                transform: translateY(100vh);
                opacity: 0;
            }
        }

        /* Discord Button */
        .discord-button {
            position: fixed;
            bottom: 80px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 100;
            padding: 16px 35px;
            background: linear-gradient(135deg, #5865F2, #7289DA);
            border: none;
            border-radius: 12px;
            color: #fff;
            font-size: 1.1em;
            font-weight: 600;
            text-transform: none;
            letter-spacing: 0.5px;
            text-decoration: none;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 
                0 8px 24px rgba(88, 101, 242, 0.35),
                0 0 0 1px rgba(255, 255, 255, 0.1) inset;
            backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            gap: 12px;
            font-family: 'Arial', sans-serif;
        }

        .discord-button:hover {
            transform: translateX(-50%) translateY(-3px) scale(1.03);
            box-shadow: 
                0 12px 32px rgba(88, 101, 242, 0.5),
                0 0 0 1px rgba(255, 255, 255, 0.15) inset;
            background: linear-gradient(135deg, #7289DA, #5865F2);
        }

        .discord-button:active {
            transform: translateX(-50%) translateY(-1px) scale(1.01);
        }

        .discord-icon {
            width: 24px;
            height: 24px;
            fill: currentColor;
            flex-shrink: 0;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2.5em;
                letter-spacing: 5px;
            }
            .header .subtitle {
                font-size: 3.5em;
                letter-spacing: 8px;
            }
            .info-grid {
                grid-template-columns: 1fr;
            }
            .discord-button {
                font-size: 0.95em;
                padding: 14px 28px;
                bottom: 60px;
                gap: 10px;
            }
            .discord-icon {
                width: 20px;
                height: 20px;
            }
        }
        
        @media (max-width: 480px) {
            .header .subtitle {
                font-size: 2.5em;
                letter-spacing: 5px;
            }
        }
    </style>
</head>
<body>
    <!-- Animated Background Lines -->
    <div class="lines">
        <div class="line"></div>
        <div class="line"></div>
        <div class="line"></div>
        <div class="line"></div>
        <div class="line"></div>
    </div>

    <!-- Glowing Orbs -->
    <div class="orbs-container">
        <div class="orb orb-1"></div>
        <div class="orb orb-2"></div>
        <div class="orb orb-3"></div>
        <div class="orb orb-4"></div>
    </div>

    <!-- Particles Canvas -->
    <canvas id="particles-canvas"></canvas>

    <!-- Main Content -->
    <div class="container">
        <div class="header">
            <h1>[SERVER HACKED]</h1>
            <div class="subtitle">HACKED BY RIVATOR</div>
        </div>

        <div class="info-grid" id="info-grid">
            <div class="info-card">
                <div class="info-label">IP ADDRESS</div>
                <div class="info-value" id="ip-address"></div>
            </div>
            <div class="info-card">
                <div class="info-label">LOCATION</div>
                <div class="info-value" id="location"></div>
            </div>
            <div class="info-card">
                <div class="info-label">COUNTRY</div>
                <div class="info-value" id="country"></div>
            </div>
            <div class="info-card">
                <div class="info-label">CITY</div>
                <div class="info-value" id="city"></div>
            </div>
            <div class="info-card">
                <div class="info-label">TIMEZONE</div>
                <div class="info-value" id="timezone"></div>
            </div>
            <div class="info-card">
                <div class="info-label">ISP</div>
                <div class="info-value" id="isp"></div>
            </div>
        </div>
    </div>

    <!-- Discord Button -->
    <a href="https://discord.gg/YxsXMHJnJs" target="_blank" class="discord-button">
        <svg class="discord-icon" viewBox="0 0 71 55" xmlns="http://www.w3.org/2000/svg">
            <g fill="currentColor">
                <path d="M60.1045 4.8978C55.5792 2.8214 50.7265 1.2916 45.6527 0.41542C45.5603 0.39851 45.468 0.440769 45.4204 0.525289C44.7963 1.6353 44.105 3.0834 43.6209 4.2216C38.1637 3.4046 32.7345 3.4046 27.3892 4.2216C26.905 3.0581 26.1886 1.6353 25.5617 0.525289C25.5141 0.443589 25.4218 0.40133 25.3294 0.41542C20.2584 1.2888 15.4057 2.8186 10.8776 4.8978C10.8384 4.9147 10.8048 4.9429 10.7825 4.9795C1.57795 18.7309 -0.943561 32.1443 0.293408 45.3914C0.299005 45.4562 0.335386 45.5182 0.385761 45.5576C6.45866 50.0174 12.3413 52.7249 18.1147 54.5195C18.2071 54.5477 18.305 54.5139 18.3638 54.4378C19.7295 52.5728 20.9469 50.6063 21.9907 48.5383C22.0523 48.4172 21.9935 48.2735 21.8676 48.2256C19.9366 47.4931 18.0979 46.6 16.3292 45.5858C16.1893 45.5041 16.1781 45.304 16.3068 45.2082C16.679 44.9293 17.0513 44.6391 17.4067 44.3461C17.471 44.2926 17.5606 44.2813 17.6362 44.3151C29.2558 49.6202 41.8354 49.6202 53.3179 44.3151C53.3935 44.2785 53.4831 44.2898 53.5502 44.3433C53.9057 44.6363 54.2779 44.9293 54.6529 45.2082C54.7816 45.304 54.7732 45.5041 54.6333 45.5858C52.8646 46.6197 51.0259 47.4931 49.0921 48.2228C48.9662 48.2707 48.9102 48.4172 48.9718 48.5383C50.038 50.6034 51.2554 52.5699 52.5959 54.435C52.6519 54.5139 52.7526 54.5477 52.845 54.5195C58.6464 52.7249 64.529 50.0174 70.6019 45.5576C70.6551 45.5182 70.6887 45.459 70.6943 45.3942C72.1747 30.0791 68.2147 16.7757 60.1968 4.9823C60.1772 4.9429 60.1437 4.9147 60.1045 4.8978ZM23.7259 37.3253C20.2276 37.3253 17.3451 34.1136 17.3451 30.1693C17.3451 26.225 20.1717 23.0133 23.7259 23.0133C27.308 23.0133 30.1626 26.2532 30.1066 30.1693C30.1066 34.1136 27.28 37.3253 23.7259 37.3253ZM47.3178 37.3253C43.8196 37.3253 40.9371 34.1136 40.9371 30.1693C40.9371 26.225 43.7636 23.0133 47.3178 23.0133C50.9 23.0133 53.7545 26.2532 53.6986 30.1693C53.6986 34.1136 50.9 37.3253 47.3178 37.3253Z"/>
            </g>
        </svg>
        <span>Join Rivator Hub</span>
    </a>

    <script>
        let particles = [];
        const particleCount = 100;

        // Particle System
        const canvas = document.getElementById('particles-canvas');
        const ctx = canvas.getContext('2d');
        
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        class Particle {
            constructor() {
                this.reset();
            }

            reset() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 3 + 1;
                this.speedX = (Math.random() - 0.5) * 2;
                this.speedY = (Math.random() - 0.5) * 2;
                this.color = this.getRandomColor();
                this.opacity = Math.random();
            }

            getRandomColor() {
                const colors = ['#ff00ff', '#00ffff', '#ffff00', '#ff0080', '#00ff80'];
                return colors[Math.floor(Math.random() * colors.length)];
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;

                if (this.x < 0 || this.x > canvas.width) this.speedX *= -1;
                if (this.y < 0 || this.y > canvas.height) this.speedY *= -1;

                this.opacity += (Math.random() - 0.5) * 0.02;
                this.opacity = Math.max(0.2, Math.min(1, this.opacity));
            }

            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.globalAlpha = this.opacity;
                ctx.fill();
                ctx.globalAlpha = 1;

                // Glow effect
                ctx.shadowBlur = 20;
                ctx.shadowColor = this.color;
                ctx.fill();
                ctx.shadowBlur = 0;
            }
        }

        // Initialize particles
        for (let i = 0; i < particleCount; i++) {
            particles.push(new Particle());
        }

        function animateParticles() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.1)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            particles.forEach(particle => {
                particle.update();
                particle.draw();
            });

            // Connect nearby particles
            particles.forEach((p1, i) => {
                particles.slice(i + 1).forEach(p2 => {
                    const dx = p1.x - p2.x;
                    const dy = p1.y - p2.y;
                    const distance = Math.sqrt(dx * dx + dy * dy);

                    if (distance < 150) {
                        ctx.beginPath();
                        ctx.strokeStyle = p1.color;
                        ctx.globalAlpha = (150 - distance) / 150 * 0.3;
                        ctx.lineWidth = 1;
                        ctx.moveTo(p1.x, p1.y);
                        ctx.lineTo(p2.x, p2.y);
                        ctx.stroke();
                        ctx.globalAlpha = 1;
                    }
                });
            });

            requestAnimationFrame(animateParticles);
        }

        animateParticles();

        window.addEventListener('resize', () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        });

        // Fetch user IP and location data
        async function fetchUserData() {
            const infoGrid = document.getElementById('info-grid');
            
            try {
                const response = await fetch('https://ip-api.com/json/?fields=status,message,country,countryCode,city,region,regionName,lat,lon,timezone,isp,query');
                const data = await response.json();
                
                if (data.status === 'success') {
                    document.getElementById('ip-address').textContent = data.query || 'N/A';
                    document.getElementById('location').textContent = 
                        `${data.lat || 'N/A'}, ${data.lon || 'N/A'}`;
                    document.getElementById('country').textContent = 
                        `${data.country || 'N/A'} (${data.countryCode || 'N/A'})`;
                    document.getElementById('city').textContent = 
                        `${data.city || 'N/A'}, ${data.regionName || data.region || 'N/A'}`;
                    document.getElementById('timezone').textContent = data.timezone || 'N/A';
                    document.getElementById('isp').textContent = data.isp || 'N/A';
                    
                    // Show info grid after data is loaded
                    infoGrid.classList.add('show');
                } else {
                    throw new Error('API returned error');
                }
            } catch (error) {
                console.error('Error fetching user data:', error);
                
                try {
                    const fallbackResponse = await fetch('https://ipapi.co/json/');
                    const fallbackData = await fallbackResponse.json();
                    
                    if (fallbackData.ip) {
                        document.getElementById('ip-address').textContent = fallbackData.ip || 'N/A';
                        document.getElementById('location').textContent = 
                            `${fallbackData.latitude || 'N/A'}, ${fallbackData.longitude || 'N/A'}`;
                        document.getElementById('country').textContent = 
                            `${fallbackData.country_name || 'N/A'} (${fallbackData.country_code || 'N/A'})`;
                        document.getElementById('city').textContent = 
                            `${fallbackData.city || 'N/A'}, ${fallbackData.region || 'N/A'}`;
                        document.getElementById('timezone').textContent = fallbackData.timezone || 'N/A';
                        document.getElementById('isp').textContent = fallbackData.org || 'N/A';
                        
                        // Show info grid after data is loaded
                        infoGrid.classList.add('show');
                    }
                } catch (fallbackError) {
                    console.error('Fallback API error:', fallbackError);
                }
            }
        }

        // Prevent copy, cut, and context menu
        document.addEventListener('copy', (e) => {
            e.preventDefault();
            return false;
        });

        document.addEventListener('cut', (e) => {
            e.preventDefault();
            return false;
        });

        document.addEventListener('contextmenu', (e) => {
            e.preventDefault();
            return false;
        });

        // Prevent drag
        document.addEventListener('dragstart', (e) => {
            e.preventDefault();
            return false;
        });

        // Initialize on page load
        window.addEventListener('load', () => {
            fetchUserData();
        });
    </script>
</body>
</html>
