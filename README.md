<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Nicolas — portfolio</title>
    <!-- removed hardcoded site domain -->
        <meta name="theme-color" content="#0f0f0f">
        <style>
            .top-nav {
                position: fixed;
                top: 20px;
                left: 160px;
                z-index: 1000;
            }
            .top-nav select {
                padding: 10px 15px;
                background-color: rgba(255, 255, 255, 0.1);
                color: white;
                border: none;
                border-radius: 10px;
                font-size: 14px;
                cursor: pointer;
                backdrop-filter: blur(5px);
                transition: all 0.3s ease;
                appearance: none;
                -webkit-appearance: none;
                -moz-appearance: none;
                min-width: 150px;
            }
            .top-nav select:hover {
                background-color: rgba(255, 255, 255, 0.2);
                transform: translateY(-2px);
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            }
            .top-nav select:focus {
                outline: none;
                background-color: rgba(255, 255, 255, 0.15);
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            }
            .top-nav select option {
                background-color: #1a1a1a;
                color: white;
                padding: 10px;
            }
            /* Custom dropdown arrow */
            .top-nav {
                position: relative;
            }
            .top-nav::after {
                content: '▾';
                position: absolute;
                top: 50%;
                right: 15px;
                transform: translateY(-50%);
                color: white;
                pointer-events: none;
                font-size: 12px;
            }
            .settings-container {
                position: fixed;
                top: 20px;
                right: 20px;
                z-index: 1001;
                display: flex;
                gap: 10px;
            }
            /* Hamburger Menu Button */
            .menu-btn {
                width: 40px;
                height: 40px;
                background-color: rgba(255, 255, 255, 0.1);
                border: none;
                border-radius: 10px;
                display: flex;
                flex-direction: column;
                align-items: center;
                justify-content: center;
                gap: 6px;
                cursor: pointer;
                backdrop-filter: blur(5px);
                transition: all 0.3s ease;
            }
            .menu-btn span {
                width: 20px;
                height: 2px;
                background: #fff;
                border-radius: 2px;
                transition: all 0.3s ease;
            }
            .menu-btn:hover {
                background-color: rgba(255, 255, 255, 0.2);
                transform: translateY(-2px);
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            }
            .menu-btn.active span:nth-child(1) { transform: translateY(8px) rotate(45deg); }
            .menu-btn.active span:nth-child(2) { opacity: 0; }
            .menu-btn.active span:nth-child(3) { transform: translateY(-8px) rotate(-45deg); }
            /* Menu Panel */
            .menu-panel {
                position: fixed;
                top: 80px;
                right: 20px;
                background: rgba(20, 20, 20, 0.95);
                backdrop-filter: blur(10px);
                border-radius: 12px;
                padding: 8px;
                min-width: 180px;
                transform: translateY(-20px);
                opacity: 0;
                pointer-events: none;
                transition: all 0.3s ease;
                z-index: 1000;
            }
            .menu-panel.active {
                transform: translateY(0);
                opacity: 1;
                pointer-events: all;
            }
            .menu-panel a {
                display: block;
                padding: 12px 16px;
                color: #fff;
                text-decoration: none;
                border-radius: 8px;
                transition: all 0.2s ease;
            }
            .menu-panel a:hover {
                background: rgba(255,255,255,0.1);
            }
            .settings-btn {
                width: 40px;
                height: 40px;
                background-color: rgba(255, 255, 255, 0.1);
                border: none;
                border-radius: 10px;
                color: #fff;
                display: flex;
                align-items: center;
                justify-content: center;
                cursor: pointer;
                backdrop-filter: blur(5px);
                transition: all 0.3s ease;
            }
            .settings-btn svg {
                width: 20px;
                height: 20px;
                fill: currentColor;
            }
            .settings-btn:hover {
                background-color: rgba(255, 255, 255, 0.2);
                transform: translateY(-2px);
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            }
            body {
                padding-top: 50px;
                color: #fff;
                min-height: 100vh;
                /* Aurora-style layered background */
                background-color: #070717;
                background-image:
                    radial-gradient(600px 300px at 10% 20%, rgba(168,178,255,0.14), transparent 30%),
                    radial-gradient(700px 360px at 85% 30%, rgba(180,100,220,0.12), transparent 25%),
                    radial-gradient(500px 260px at 50% 80%, rgba(255,100,120,0.08), transparent 20%),
                    linear-gradient(135deg, #021028 0%, #0b0730 40%, #200018 100%);
                background-blend-mode: screen, screen, screen, normal;
                background-size: 180% 180%, 160% 160%, 140% 140%, 100% 100%;
                background-position: 0% 50%, 100% 40%, 50% 100%, 50% 50%;
                animation: auroraShift 18s ease-in-out infinite;
            }

            @keyframes auroraShift {
                0% {
                    background-position: 0% 50%, 100% 40%, 50% 100%, 50% 50%;
                }
                50% {
                    background-position: 100% 50%, 0% 60%, 20% 80%, 50% 50%;
                }
                100% {
                    background-position: 0% 50%, 100% 40%, 50% 100%, 50% 50%;
                }
            }

            /* Add drifting, wispy "air dust" layers to the aurora using pseudo-elements */
            body::before,
            body::after {
                content: '';
                position: fixed;
                inset: 0;
                pointer-events: none;
                z-index: 0;
                mix-blend-mode: screen;
                filter: blur(40px) saturate(120%);
                opacity: 0.45;
            }

            /* Large slow-moving wisps */
            body::before {
                background: radial-gradient(40% 30% at 10% 20%, rgba(140,170,255,0.22), transparent 25%),
                            radial-gradient(30% 25% at 80% 30%, rgba(200,120,220,0.18), transparent 20%);
                transform: translate3d(0,0,0);
                animation: wispFloat 28s linear infinite;
            }

            /* Secondary subtle layer for depth */
            body::after {
                background: radial-gradient(30% 22% at 50% 85%, rgba(255,110,120,0.12), transparent 22%),
                            radial-gradient(25% 18% at 30% 40%, rgba(120,160,255,0.10), transparent 18%);
                transform: translate3d(0,0,0);
                animation: wispFloat 38s linear infinite reverse;
                opacity: 0.35;
            }

            @keyframes wispFloat {
                0% { transform: translate3d(-6%, -2%, 0) rotate(-2deg); }
                25% { transform: translate3d(8%, 4%, 0) rotate(2deg); }
                50% { transform: translate3d(6%, -6%, 0) rotate(-1deg); }
                75% { transform: translate3d(-4%, 6%, 0) rotate(1deg); }
                100% { transform: translate3d(-6%, -2%, 0) rotate(-2deg); }
            }

            /* Fine particle/dust texture moving slowly across the scene */
            .aurora-dust {
                position: fixed;
                inset: 0;
                pointer-events: none;
                z-index: 0;
                background-image: radial-gradient(rgba(255,255,255,0.02) 1px, transparent 1px);
                background-size: 40px 40px;
                opacity: 0.25;
                mix-blend-mode: overlay;
                transform: translate3d(0,0,0);
                animation: dustDrift 24s linear infinite;
            }

            @keyframes dustDrift {
                from { background-position: 0 0; }
                to { background-position: 800px 200px; }
            }

            /* Respect users who prefer reduced motion: turn off all movement */
            @media (prefers-reduced-motion: reduce) {
                body { animation: none; }
                body::before, body::after, .aurora-dust { animation: none; }
                .aurora-dust { opacity: 0.08; }
            }
            /* Branding (upper-left) */
            .brand {
                position: fixed;
                top: 14px;
                left: 20px;
                display: flex;
                align-items: center;
                gap: 10px;
                z-index: 1002;
                cursor: default;
            }
            .brand .logo {
                width: 0; /* logo removed from markup, keep rule harmless */
                height: 0;
                display: none;
            }
            .brand .title {
                font-weight: 800;
                font-size: 4rem; /* much larger on desktop */
                line-height: 1;
                letter-spacing: 0.4px;
                text-transform: lowercase;
                background: none;
                color: #ffffff;
                -webkit-text-fill-color: #ffffff;
                margin: 0;
            }

            /* Add a white rounded underline (using pseudo-element) under the strong text */
            .brand .title strong {
                position: relative;
                display: inline-block;
                padding-bottom: 2px; /* give a little breathing room for the underline */
            }
            .brand .title strong::after {
                content: '';
                position: absolute;
                left: 0;
                right: 0;
                height: 6px; /* thickness of the underline bar */
                background: #ffffff;
                bottom: -10px; /* gap between text baseline and underline */
                border-radius: 6px;
                opacity: 1;
                transform-origin: center;
            }

            /* Responsive fallback: keep brand readable on small screens */
            @media (max-width: 480px) {
                .brand .title { font-size: 1.8rem; }
                .brand .title strong::after { height: 3px; bottom: -6px; border-radius: 3px; }
                .brand { top: 10px; left: 12px; }
            }
            /* Center search bar */
            .search-wrapper {
                position: fixed;
                top: 18px;
                left: 50%;
                transform: translateX(-50%);
                z-index: 1002;
                width: 48%;
                max-width: 640px;
                min-width: 260px;
            }
            .search-form {
                display: flex;
                align-items: center;
                gap: 8px;
            }
            .search-input {
                flex: 1;
                padding: 10px 14px 10px 40px;
                border-radius: 12px;
                border: none;
                background: rgba(255,255,255,0.06);
                color: #fff;
                font-size: 14px;
                backdrop-filter: blur(6px);
                box-shadow: 0 6px 20px rgba(0,0,0,0.4);
            }
            .search-input::placeholder { color: rgba(255,255,255,0.6); }
            .search-icon {
                position: absolute;
                left: 12px;
                width: 20px;
                height: 20px;
                display: inline-block;
                pointer-events: none;
                opacity: 0.95;
            }
            .search-btn {
                background: transparent;
                border: none;
                color: #fff;
                padding: 8px 10px;
                border-radius: 10px;
                cursor: pointer;
                font-weight: 600;
            }
            @media (max-width: 720px) {
                .search-wrapper { width: 80%; left: 50%; transform: translateX(-50%); }
            }
            /* Layout for intro: image and text side-by-side */
            .container {
                max-width: 1100px;
                margin: 0 auto;
                padding: 40px 20px;
            }
            .intro {
                display: grid;
                grid-template-columns: 1fr 1fr;
                gap: 36px;
                align-items: center;
                margin-top: 40px;
            }
            .intro-text h1 { font-size: 2.4rem; margin-bottom: 8px; }
            .intro-text i { display: block; color: rgb(136,136,210); margin-bottom: 16px; }
            .intro-text p { color: #eaeaea; line-height: 1.6; }
            .intro-image { border-radius: 14px; overflow: hidden; box-shadow: 0 12px 30px rgba(0,0,0,0.45); }
            .intro-image img { display:block; width:100%; height:100%; object-fit:cover; min-height:260px; }
            /* (Video sections removed) */
            @media (max-width: 840px) {
                .intro { grid-template-columns: 1fr; }
                .intro-text h1 { font-size: 1.8rem; }
            }
        </style>
    </head>
    <body bgcolor = "black" align = "center">
        <div class="brand" aria-hidden="true">
            <div class="logo" aria-hidden="true">
                <svg viewBox="0 0 24 24" width="22" height="22" fill="#fff" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                    <path d="M12 2c-1 0-2 .5-3 1.2C8 3.9 6.6 4 5.8 4.6 4 6 3 8 3 10c0 2 .9 3.9 2.4 5-.2 1.1-.6 2.1-.6 3 0 .8.6 1.5 1.5 1.5.9 0 2.2-.3 3.7-1.5 1 .4 2.2.6 3.5.6 1.3 0 2.5-.2 3.5-.6 1.6 1.2 2.8 1.5 3.7 1.5.9 0 1.5-.7 1.5-1.5 0-.9-.4-1.9-.6-3 1.5-1.1 2.4-3 2.4-5 0-2-1-4-2.8-5.4-.8-.6-2.2-.7-3.2-1.4C14 2.5 13 2 12 2z"/>
                </svg>
            </div>
            <div class="title"><strong>neil.</strong></div>
        </div>

        <div class="top-nav" aria-hidden="false">
            <select id="main-select" aria-label="Main menu">
                <option value="">Menu</option>
                <option value="owner.html">Owner's Info</option>
                <option value="#projects">Projects</option>
                <option value="#contact">Contact</option>
            </select>
        </div>
        <div class="search-wrapper">
            <form id="search-form" class="search-form" role="search">
                <svg class="search-icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                    <path d="M21 21l-4.35-4.35" stroke="#fff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                    <circle cx="10.5" cy="10.5" r="6.5" stroke="#fff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                <input id="search-input" class="search-input" type="search" placeholder="Search this site or page..." aria-label="Search">
                <button class="search-btn" type="submit" aria-label="Search">Search</button>
            </form>
        </div>
        <div class="settings-container">
            <button class="menu-btn" aria-label="Menu">
                <span></span>
                <span></span>
                <span></span>
            </button>
            <button class="settings-btn" title="Settings">
                <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path d="M12 15.5A3.5 3.5 0 0 1 8.5 12 3.5 3.5 0 0 1 12 8.5a3.5 3.5 0 0 1 3.5 3.5 3.5 3.5 0 0 1-3.5 3.5m7.43-2.53c.04-.32.07-.65.07-.97 0-.32-.03-.66-.07-.98l2.11-1.65c.19-.15.24-.42.12-.64l-2-3.46c-.12-.22-.39-.3-.61-.22l-2.49 1c-.52-.4-1.08-.73-1.69-.98l-.38-2.65A.488.488 0 0 0 14 2h-4c-.25 0-.46.18-.49.42l-.38 2.65c-.61.25-1.17.59-1.69.98l-2.49-1c-.23-.09-.49 0-.61.22l-2 3.46c-.13.22-.07.49.12.64l2.11 1.65c-.04.32-.07.65-.07.98 0 .33.03.66.07.98l-2.11 1.65c-.19.15-.24.42-.12.64l2 3.46c.12.22.39.3.61.22l2.49-1c.52.4 1.08.73 1.69.98l.38 2.65c.03.24.24.42.49.42h4c.25 0 .46-.18.49-.42l.38-2.65c.61-.25 1.17-.59 1.69-.98l2.49 1c.23.09.49 0 .61-.22l2-3.46c.12-.22.07-.49-.12-.64l-2.11-1.65Z"/>
                </svg>
            </button>
        </div>
        <div class="container">
            <section class="intro">
                <div class="intro-text">
                    <h1 style="color: white;">Hello, I am Nicolas</h1>
                    <i style="color: rgb(88, 88, 168);">this is my experience page</i>
                    <p>I am Nicolas, a passionate developer with 2 years of hands-on experience in creating innovative solutions. I specialize in building efficient and scalable applications, constantly learning and adapting to new technologies. My commitment to clean code and problem-solving drives me to deliver high-quality results in every project.</p>
                </div>
                <div class="intro-image">
                    <img src="https://images.unsplash.com/photo-1537432376769-00f5c2f4c8d2?auto=format&fit=crop&w=1200&q=80" alt="Gaming PC setup" loading="lazy">
                </div>
            </section>
        </div>
        <div class="menu-panel">
            <a href="owner.html">Owner's Info</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </div>
        <script>
            // Menu toggle functionality
            (function(){
                const menuBtn = document.querySelector('.menu-btn');
                const menuPanel = document.querySelector('.menu-panel');
                
                menuBtn.addEventListener('click', function() {
                    this.classList.toggle('active');
                    menuPanel.classList.toggle('active');
                });

                // Close menu when clicking outside
                document.addEventListener('click', function(e) {
                    if (!menuBtn.contains(e.target) && !menuPanel.contains(e.target)) {
                        menuBtn.classList.remove('active');
                        menuPanel.classList.remove('active');
                    }
                });
            })();

            // Search functionality: try to highlight on-page text, otherwise fallback to site search
            (function(){
                const form = document.getElementById('search-form');
                const input = document.getElementById('search-input');
                if(!form || !input) return;
                form.addEventListener('submit', function(e){
                    e.preventDefault();
                    const q = input.value && input.value.trim();
                    if(!q) return;
                    // try native find
                    try {
                        const found = window.find && window.find(q);
                        if(found) return;
                    } catch(err) {
                        // ignore
                    }
                    // fallback to site search on the current host
                    const site = 'site:' + window.location.hostname + '+';
                    const url = 'https://www.google.com/search?q=' + encodeURIComponent(site + q);
                    window.open(url, '_blank');
                });
            })();

            // Dropdown select navigation (top-nav)
            (function(){
                const sel = document.getElementById('main-select');
                if(!sel) return;
                sel.addEventListener('change', function(e){
                    const v = this.value;
                    if(!v) return;
                    // If anchor/hash, navigate in-page; otherwise go to the URL
                    if(v.startsWith('#')) {
                        const el = document.querySelector(v);
                        if(el) el.scrollIntoView({behavior: 'smooth'});
                        // keep the select on the placeholder after selection
                        setTimeout(()=>{ sel.value = ''; }, 300);
                    } else {
                        window.location.href = v;
                    }
                });
            })();
        </script>
    </body>
</html>
