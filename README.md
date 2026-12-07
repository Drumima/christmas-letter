# christmas-letter
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>A Little Christmas Gift for You</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #F8F5EF;
            color: #493D35;
            font-family: Georgia, serif;
        }

        /* COVER */

        .cover {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 30px;
        }

        .small-title {
            font-family: Arial, sans-serif;
            font-size: 11px;
            letter-spacing: 4px;
            color: #977C6A;
            margin-bottom: 25px;
        }

        .cover h1 {
            font-size: clamp(38px, 7vw, 70px);
            font-weight: normal;
            line-height: 1.2;
            max-width: 700px;
        }

        .cover p {
            margin-top: 20px;
            font-size: 15px;
            color: #89796D;
        }

        .cover a {
            display: inline-block;
            margin-top: 40px;
            padding: 15px 30px;
            background: #783C42;
            color: white;
            font-size: 13px;
            letter-spacing: 1px;
            text-decoration: none;
        }

        .cover a:hover {
            background: #5D2D34;
        }

        /* GENERAL SECTION */

        section {
            padding: 90px 8%;
            text-align: center;
        }

        .section-label {
            font-family: Arial, sans-serif;
            font-size: 11px;
            letter-spacing: 3px;
            color: #A17D69;
            margin-bottom: 15px;
        }

        h2 {
            font-size: clamp(30px, 5vw, 45px);
            font-weight: normal;
            margin-bottom: 20px;
        }

        .description {
            color: #887B70;
            font-size: 15px;
            line-height: 1.8;
        }

        /* PHOTOBOOK */

        .gallery {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 25px;
            max-width: 850px;
            margin: 50px auto 0;
        }

        .photo {
            background: white;
            padding: 12px 12px 25px;
            box-shadow: 0 5px 20px #00000010;
            transform: rotate(-1deg);
        }

        .photo:nth-child(even) {
            transform: rotate(1deg);
        }

        .photo img {
            width: 100%;
            aspect-ratio: 4 / 3;
            object-fit: cover;
        }

        .photo p {
            margin-top: 15px;
            font-size: 14px;
            color: #76665B;
        }

        /* LETTER */

        .letter {
            background: #EEE6D9;
        }

        .letter-content {
            max-width: 650px;
            margin: 35px auto 0;
            background: #FFFCF6;
            padding: 45px;
            text-align: left;
            line-height: 2;
            font-size: 16px;
        }

        .letter-content p {
            margin-bottom: 20px;
        }

        /* CHRISTMAS ENDING */

        .ending {
            background: #783C42;
            color: #FFF8EF;
        }

        .ending .section-label,
        .ending .description {
            color: #E7CEC0;
        }

        .ending-note {
            margin-top: 35px;
        }

        footer {
            padding: 25px;
            text-align: center;
            font-family: Arial, sans-serif;
            font-size: 11px;
            color: #A18E7E;
        }

        .action-buttons {
            margin-top: 35px;
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 14px 26px;
            font-family: Arial, sans-serif;
            font-size: 12px;
            letter-spacing: 1px;
            cursor: pointer;
            border: none;
            transition: 0.2s ease;
        }

        .btn-primary {
            background: #783C42;
            color: #FFF8EF;
        }

        .btn-primary:hover {
            background: #5D2D34;
        }

        .btn-secondary {
            background: transparent;
            color: #783C42;
            border: 1px solid #783C42;
        }

        .btn-secondary:hover {
            background: #783C42;
            color: #FFF8EF;
        }

        /* MOBILE */

        @media (max-width: 600px) {
            .gallery {
                grid-template-columns: 1fr;
                max-width: 380px;
            }

            .letter-content {
                padding: 25px;
                font-size: 14px;
            }

            section {
                padding: 70px 7%;
            }
        }
    </style>
</head>

<body>

    <!-- COVER -->
    <header class="cover">

        <div class="small-title">
            CHRISTMAS · 2026
        </div>

        <h1>
            A Little Christmas
            Gift to You
        </h1>

        <p>
            Made Special Just for You🤍
        </p>

        <a href="#photobook">
            OPEN YOUR GIFT →
        </a>

    </header>

    <main>
        <section id="photobook">

            <div class="section-label">
                BEST MEMORIES OF 2026
            </div>

            <div class="gallery">
                <div class="photo">

                    <img id="preview1" src="photos/photo-1.jpg" alt="Memory one">

                    <input type="file" accept="image/*" onchange="previewPhoto(event, 'preview1')">

                    <h3 id="title1" contenteditable="true"
                        style="margin-top: 15px; font-size: 14px; font-weight: normal; color: #76665B;"
                        placeholder="Enter memory name">Enter memory name</h3>
                    <p id="caption1" contenteditable="true" style="font-size: 13px; color: #89796D;"
                        placeholder="Enter memory caption">Enter memory caption</p>

                </div>

                <div class="photo">

                    <img id="preview2" src="photos/photo-2.jpg" alt="Memory one">

                    <input type="file" accept="image/*" onchange="previewPhoto(event, 'preview2')">

                    <h3 id="title2" contenteditable="true"
                        style="margin-top: 15px; font-size: 14px; font-weight: normal; color: #76665B;"
                        placeholder="Enter memory name">Enter memory name</h3>
                    <p id="caption2" contenteditable="true" style="font-size: 13px; color: #89796D;"
                        placeholder="Enter memory caption">
                        Enter memory caption</p>


                </div>

                <div class="photo">

                    <img id="preview3" src="photos/photo-3.jpg" alt="Memory one">

                    <input type="file" accept="image/*" onchange="previewPhoto(event, 'preview3')">

                    <h3 id="title3" contenteditable="true"
                        style="margin-top: 15px; font-size: 14px; font-weight: normal; color: #76665B;"
                        placeholder="Enter memory name">Enter memory name</h3>
                    <p id="caption3" contenteditable="true" style="font-size: 13px; color: #89796D;"
                        placeholder="Enter memory caption">
                        Enter memory caption</p>

                </div>


                <div class="photo">

                    <img id="preview4" src="photos/photo-4.jpg" alt="Memory one">

                    <input type="file" accept="image/*" onchange="previewPhoto(event, 'preview4')">


                    <h3 id="title4" contenteditable="true"
                        style="margin-top: 15px; font-size: 14px; font-weight: normal; color: #76665B;"
                        placeholder="Enter memory name">Enter memory name</h3>
                    <p id="caption4" contenteditable="true" style="font-size: 13px; color: #89796D;"
                        placeholder="Enter memory caption">
                        Enter memory caption</p>


                </div>

            </div>

        </section>

        <section class="letter" id="letter-section">

            <div class="section-label">
                PERSONAL LETTER
            </div>

            <h2>A Few Words From <span id="sender-top" contenteditable="true" oninput="syncSender('top')"
                    style="border-bottom: 1px dashed #A17D69; padding: 0 5px;">Your Name</span></h2>

            <div class="letter-content">

                <p>Dear <span id="recipient-name" contenteditable="true"
                        style="border-bottom: 1px dashed #A17D69; padding: 0 5px; color: #783C42;"
                        placeholder="Name">Recipient's name</span>,</p>

                <p>
                    Looking back at 2026, I realize how special our memories are.
                </p>


                <p id="message" contenteditable="true" style="outline: none; min-height: 80px;"
                    placeholder="Write your personal message here...">
                    Write your personal message here... (Click to start typing)

                </p>

                <p>
                    From someone who loves you a lot,<br>
                    <span id="sender-bottom" contenteditable="true" oninput="syncSender('bottom')"
                        style="border-bottom: 1px dashed #A17D69; padding: 0 5px; color: #783C42;">Your Name</span>.
                </p>

            </div>

            <div class="action-buttons">
                <button class="btn btn-primary" onclick="copyShareLink()">Copy Link to Share</button>
                <button class="btn btn-secondary" onclick="resetLetter()">Make Your Own Letter</button>
            </div>
        </section>

        <section class="ending">

            <div class="section-label">
                MERRY CHRISTMAS 2026
            </div>

            <h2>I'll meet you very soon🤍</h2>

            <p class="description">
                May God bless your 2027 with joy, peace,
                and countless beautiful moments.
                And remember, I will always love you hihi.
            </p>

            <p class="ending-note">
                Merry Christmas and Happy New Year!
            </p>

        </section>
    </main>

    <footer>
        MERRY CHRISTMAS · HAPPY NEW YEAR · 2026/2027
    </footer>
    <script>
        function previewPhoto(event, imageId) {
            const file = event.target.files[0];
            if (file) {
                const image = document.getElementById(imageId);
                image.src = URL.createObjectURL(file);
            }
        }

        function syncSender(source) {
            const topEl = document.getElementById('sender-top');
            const bottomEl = document.getElementById('sender-bottom');

            if (source === 'top') {
                bottomEl.innerText = topEl.innerText;
            } else {
                topEl.innerText = bottomEl.innerText;
            }
        }

        function copyShareLink() {
            const params = new URLSearchParams();

            params.set('to', document.getElementById('recipient-name').innerText.trim());
            params.set('msg', document.getElementById('message').innerText.trim());
            params.set('from', document.getElementById('sender-bottom').innerText.trim());

            for (let i = 1; i <= 4; i++) {
                params.set('t' + i, document.getElementById('title' + i).innerText.trim());
                params.set('c' + i, document.getElementById('caption' + i).innerText.trim());
            }

            const shareUrl = window.location.origin + window.location.pathname + '?' + params.toString();

            navigator.clipboard.writeText(shareUrl).then(() => {
                alert("Link Copied Successfully! Send It to The Special Ones🤍");
            }).catch(() => {
                prompt("Copy This Link to Share:", shareUrl);
            });
        }

        window.addEventListener('DOMContentLoaded', () => {
            const params = new URLSearchParams(window.location.search);

            if (params.has('to')) document.getElementById('recipient-name').innerText = params.get('to');
            if (params.has('msg')) document.getElementById('message').innerText = params.get('msg');
            if (params.has('from')) {
                document.getElementById('sender-top').innerText = params.get('from');
                document.getElementById('sender-bottom').innerText = params.get('from');
            }

            for (let i = 1; i <= 4; i++) {
                if (params.has('t' + i)) document.getElementById('title' + i).innerText = params.get('t' + i);
                if (params.has('c' + i)) document.getElementById('caption' + i).innerText = params.get('c' + i);
            }
        });

        function resetLetter() {
            window.history.replaceState({}, document.title, window.location.pathname);

            document.getElementById('recipient-name').innerText = "Recipient's name";
            document.getElementById('message').innerText = "Write your personal message here... (Click to start typing)";
            document.getElementById('sender-top').innerText = "Your Name";
            document.getElementById('sender-bottom').innerText = "Your Name";

            for (let i = 1; i <= 4; i++) {
                document.getElementById('title' + i).innerText = "Enter memory name";
                document.getElementById('caption' + i).innerText = "Enter memory caption";
            }

            document.getElementById('letter-section').scrollIntoView({ behavior: 'smooth' });
        }
    </script>
</body>

</html>
