<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>سکانەری ئامادەبوون</title>
    <script defer src="https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/dist/face-api.min.js"></script>
    <style>
        body { font-family: Tahoma; text-align: center; background: #2c3e50; color: white; }
        #video-container { position: relative; display: inline-block; margin-top: 20px; }
        canvas { position: absolute; top: 0; left: 0; }
        #info { margin-top: 20px; font-size: 1.5em; color: #2ecc71; }
    </style>
</head>
<body>

    <h2>سیستەمی ناسینەوەی دەموچاو (ڵایڤ)</h2>
    <div id="video-container">
        <video id="video" width="640" height="480" autoplay muted></video>
    </div>
    <div id="info">چاوەڕێ بکە... داتای قوتابیان باردەکرێت</div>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
    import { getFirestore, collection, getDocs, addDoc } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

    // کلیکەکەی تۆ
    const firebaseConfig = {
        apiKey: "AIzaSyCuf_6tebOLgddWUsWjuz-QAY5zCRQDhxc",
        authDomain: "smart-attendance-system-db51a.firebaseapp.com",
        projectId: "smart-attendance-system-db51a",
        storageBucket: "smart-attendance-system-db51a.firebasestorage.app",
        messagingSenderId: "293108861060",
        appId: "1:293108861060:web:e05fc9b9e270c9936b1ad1",
        measurementId: "G-BRTLBB5Q2P"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const video = document.getElementById('video');

    async function startScanner() {
        const MODEL_URL = 'https://raw.githubusercontent.com/justadudewhohacks/face-api.js/master/weights';
        
        // بارکردنی مۆدێلەکان
        await faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL);
        await faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL);
        await faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL);
        await faceapi.nets.ssdMobilenetv1.loadFromUri(MODEL_URL);

        // هێنانی داتای قوتابیان لە Firebase
        const querySnapshot = await getDocs(collection(db, "students"));
        const labeledDescriptors = [];

        querySnapshot.forEach((doc) => {
            const data = doc.data();
            // گۆڕینەوەی Array بۆ Float32Array چونکە face-api ئاوا دەیخوێنێتەوە
            const descriptor = new Float32Array(data.faceDescriptor);
            labeledDescriptors.push(new faceapi.LabeledFaceDescriptors(data.name, [descriptor]));
        });

        if (labeledDescriptors.length === 0) {
            document.getElementById('info').innerText = "هیچ قوتابییەک لە داتابەیس نییە!";
            return;
        }

        const faceMatcher = new faceapi.FaceMatcher(labeledDescriptors, 0.6);
        
        // دەستپێکردنی کامێرا
        navigator.mediaDevices.getUserMedia({ video: {} }).then(stream => {
            video.srcObject = stream;
        });

        video.addEventListener('play', () => {
            const canvas = faceapi.createCanvasFromMedia(video);
            document.getElementById('video-container').append(canvas);
            const displaySize = { width: video.width, height: video.height };
            faceapi.matchDimensions(canvas, displaySize);

            setInterval(async () => {
                const detections = await faceapi.detectAllFaces(video).withFaceLandmarks().withFaceDescriptors();
                const resizedDetections = faceapi.resizeResults(detections, displaySize);
                canvas.getContext('2d').clearRect(0, 0, canvas.width, canvas.height);

                resizedDetections.forEach(detection => {
                    const result = faceMatcher.findBestMatch(detection.descriptor);
                    const box = detection.detection.box;
                    const drawBox = new faceapi.draw.DrawBox(box, { label: result.toString() });
                    drawBox.draw(canvas);

                    if (result.label !== 'unknown') {
                        document.getElementById('info').innerText = "بەخێربێیت: " + result.label;
                        // لێرەدا دەتوانیت کۆدێک بنووسیت کە ئامادەبوونی لە خشتەیەکی تر تۆمار بکات
                    }
                });
            }, 1000);
        });
    }

    startScanner();
</script>
</body>
</html>
