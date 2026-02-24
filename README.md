# cybersecurity-deface-demo
Simulated cybersecurity awareness deface page (educational project)
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <title>Hacked by Nu\/oL4+u$Uk1 </title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: black;
            color: #00ff99;
            font-family: 'Courier New', monospace;
            overflow-y: auto;
        }

        body::before {
            content: "";
            position: fixed;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #ff0000 1px, transparent 1px);
            background-size: 10px 10px;
            opacity: 0.25;
            z-index: 0;
        }

        .code-stream {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            pointer-events: none;
        }

        .line {
            position: absolute;
            top: -20px;
            font-size: 18px;
            color: #00ff99;
            animation-name: fall;
            animation-timing-function: linear;
            animation-iteration-count: infinite;
        }

        @keyframes fall {
            0% {
                top: -20px;
                opacity: 0;
            }

            50% {
                opacity: 1;
            }

            100% {
                top: 100vh;
                opacity: 0;
            }
        }

        .content {
            position: relative;
            z-index: 2;
            text-align: center;
            padding: 80px 20px;
        }

        .headline {
            font-size: 48px;
            text-shadow: 0 0 30px #327f60, 0 0 20px #39b380;
            margin: 0;
            color: #0e7a2b;
            font-weight: 900;
            animation: glitch 1s infinite;
        }

        .glitch {
            position: relative;
            font-size: 50px;
            font-weight: 900;
            color: #00ff99;
            text-transform: uppercase;
            text-align: center;
            animation: glitch-animation 1s infinite;
        }

        .glitch::before,
        .glitch::after {
            content: attr(data-text);
            position: absolute;
            left: 0;
            top: 0;
            width: 100%;
            color: #ff00c8;
            overflow: hidden;
            clip: rect(0, 0, 0, 0);
        }

        .glitch::before {
            animation: glitch-before 2s infinite linear alternate-reverse;
            color: #ff0066;
        }

        .glitch::after {
            animation: glitch-after 2s infinite linear alternate-reverse;
            color: #00ffff;
        }

        @keyframes glitch-before {
            0% {
                clip: rect(0, 9999px, 0, 0);
                transform: translate(-2px, -2px);
            }

            10% {
                clip: rect(10px, 9999px, 60px, 0);
                transform: translate(-4px, -1px);
            }

            20% {
                clip: rect(30px, 9999px, 80px, 0);
                transform: translate(2px, -2px);
            }

            100% {
                clip: rect(0, 9999px, 0, 0);
                transform: translate(0, 0);
            }
        }

        @keyframes glitch-after {
            0% {
                clip: rect(0, 9999px, 0, 0);
                transform: translate(2px, 2px);
            }

            10% {
                clip: rect(20px, 9999px, 70px, 0);
                transform: translate(4px, 1px);
            }

            20% {
                clip: rect(40px, 9999px, 90px, 0);
                transform: translate(-2px, 2px);
            }

            100% {
                clip: rect(0, 9999px, 0, 0);
                transform: translate(0, 0);
            }
        }

        .by-line {
            font-size: 28px;
            margin: 10px 0;
            color: #e7f1f1;
        }

        .hacker-name {
            font-size: 35px;
            text-shadow: 0 0 10px #1a4433;
            margin: 0;
            color: #146d36;
            font-weight: bold;
        }

        .hack-img {
            width: 300px;
            margin-top: 30px;
            border: 3px solid #00ff99;
            border-radius: 10px;
            box-shadow: 0 0 20px #df7b3d;
        }

        .quote {
            font-size: 20px;
            margin-top: 30px;
            color: #fcadad;
        }

        .light-text {
            color: #cccccc;
            display: block;
            margin-top: 10px;
            font-style: italic;
        }

        .warning {
            color: red;
            font-weight: bold;
            font-size: 22px;
            margin-top: 40px;
            animation: blink 1s infinite;
        }

        @keyframes blink {

            0%,
            100% {
                opacity: 1;
            }

            50% {
                opacity: 0;
            }
        }

        .partners {
            color: red;
            font-weight: 900;
            font-size: 30px;
            text-align: center;
            margin-top: 30px;
            text-shadow: 0 0 5px rgb(73, 45, 45), 0 0 10px rgb(125, 111, 111);
            background-color: #423030;
            height: 20px;
            padding: 5px 10px;
            line-height: 20px;
            display: inline-block;


        }

        .scroll-banner {
            width: 100%;
            background-color: #423030;
            overflow: hidden;
            white-space: nowrap;
            box-sizing: border-box;
            border-top: 5px solid #481c1e;
            border-bottom: 2px solid #481c1e;
            padding: 6px 0;
            margin-top: 40px;
            box-shadow: #c6cdca;
        }

        .scroll-banner p {
            display: inline-block;
            padding-left: 100%;
            font-size: 18px;
            font-weight: bold;
            color: rgb(7, 249, 56);
            text-shadow: #ba494b;
            line-height: 1.2;
            animation: scroll-left 600s linear infinite;
            margin: 0;
        }

        @keyframes scroll-left {
            0% {
                transform: translateX(0%);
            }

            100% {
                transform: translateX(-100%);
            }
        }

        .footer-text {
            margin-top: 80px;
            font-size: 18px;
            color: #00ff99;
            opacity: 0.8;
        }
    </style>
</head>

<body>


    <div class="code-stream"></div>

    <main class="content">
        <h1 class="glitch" data-text="You Have Been Hacked">You Have Been Hacked</h1>
        <h3 class="by-line">by</h3>
        <h2 class="hacker-name">Nu\/oL4+u$Uk1</h2>


        <img class="hack-img" src="https://i.imgur.com/zINgYkt.jpeg" alt="Hacked Image" />

        <p class="quote">
            The Cloud Covered the Moon, Now Darkness Prevails<br>
            <span class="light-text">But I Follow the Light</span>
        </p>

        <p class="warning">Your Website is Vulnerable,fixed iT ASAP!!!</p>


        <div class="partners">
            Ash || Hackers || Alpha || Cyber World
        </div>

        <div class="scroll-banner">
            <p>Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
                Hackers are not criminals || They are the ones who expose the cracks before the wrong ones do || Don't
                fear the hacker || Fear your system's weaknesses || Hackers are not criminals || They are the ones who
                expose the cracks before the wrong ones do || Don't fear the hacker || Fear your system's weaknesses ||
            </p>
        </div>

        <footer>
            <p class="footer-text">Owned by Nu\/oL4+u$Uk1 </p>
        </footer>
    </main>


    <audio id="bg-music" loop>
        <source src="https://files.catbox.moe/1k7fw1.mp3" type="audio/mpeg">
    </audio>


    <script>

        const codeStream = document.querySelector('.code-stream');
        const lines = 120;

        for (let i = 0; i < lines; i++) {
            let line = document.createElement('div');
            line.className = 'line';
            line.style.left = Math.random() * 100 + 'vw';
            line.style.animationDuration = (Math.random() * 3 + 2) + 's';
            codeStream.appendChild(line);
        }


        setInterval(() => {
            const chars = '01><{}[]$#%&*!';
            const lineElements = document.querySelectorAll('.line');
            lineElements.forEach(el => {
                el.textContent = chars.charAt(Math.floor(Math.random() * chars.length));
            });
        }, 100);
    </script>


    <script>

        let musicPlayed = false;
        document.body.addEventListener('click', function () {
            if (!musicPlayed) {
                document.getElementById('bg-music').play();
                musicPlayed = true;
            }
        });
    </script>


    <div id="flashMsg" style="
         display:none;
         position: fixed;
         top: 50%;
         left: 50%;
         transform: translate(-50%, -50%);
         font-size: 20px;
         font-weight: bold;
         color: rgb(169, 27, 27);
         background-color: rgb(31, 12, 12);
         padding: 25px 50px;
         border: 2px solid rgb(128, 27, 27);
         box-shadow: 0 0 20px rgb(121, 10, 10);
         z-index: 9999;
         text-shadow: 0 0 10px rgb(250, 12, 12);
         justify-content: center;
         align-items: center;
         flex-direction: column;
         white-space: pre-line;">
        "Behind every firewall I break,<br>
        There's a silence I never fake. <br>
        The world calls me a shadow in the net,<br>
        But all I ever wanted, I never met."

    </div>

    <script>
        const audio = new Audio("https://files.catbox.moe/1k7fw1.mp3");
        let isAudioPlaying = false;


        audio.addEventListener("ended", () => {
            audio.currentTime = 0;
            audio.play();
        });

        function playAudioOnce() {
            if (!isAudioPlaying) {
                audio.play().then(() => {
                    isAudioPlaying = true;
                    console.log("Audio started");
                }).catch((e) => {
                    console.warn("Playback failed:", e);
                });
            }
        }

        function showFlashMessage() {
            const flash = document.getElementById('flashMsg');
            flash.style.display = 'block';
            setTimeout(() => {
                flash.style.display = 'none';
            }, 4000);
        }


        document.body.addEventListener('click', () => {
            playAudioOnce();
            showFlashMessage();
        });


        window.addEventListener('scroll', () => {
            playAudioOnce();
        });


        window.addEventListener('touchstart', () => {
            playAudioOnce();
        });
    </script>

</body>

</html>