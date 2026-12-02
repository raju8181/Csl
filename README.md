# Csl
batch sticker scanner 
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Batch Sticker Scanner</title>
    <!-- Cropper.js -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/cropperjs/1.5.13/cropper.min.js"></script>
    <!-- Tesseract.js -->
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@4/dist/tesseract.min.js"></script>
    <!-- QRCode.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <!-- Exif.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/exif-js/2.3.0/exif.min.js"></script>
    <style>
        body { font-family: sans-serif; margin: 20px; text-align: center; }
        #image-container { max-width: 100%; max-height: 400px; margin: 20px auto; display: none; }
        img { max-width: 100%; display: block; }
        .btn { padding: 10px 20px; font-size: 16px; margin: 5px; cursor: pointer; }
        #results { margin-top: 20px; display: flex; flex-wrap: wrap; justify-content: center; }
        .qr-card { margin: 15px; border: 1px solid #ccc; padding: 10px; border-radius: 8px; }
        .loader { display: none; font-weight: bold; color: blue; }
    </style>
</head>
<body>

    <h2>Batch Sticker Scanner</h2>
    <div>
        <input type="file" id="upload" accept="image/*" style="display: none;">
        <button class="btn" onclick="document.getElementById('upload').click()">Upload Sticker Image</button>
    </div>

    <div id="image-container">
        <img id="image" alt="Source">
    </div>
    <br>
    <button class="btn" id="crop-btn" style="display: none;">Crop & Scan</button>

    <div class="loader" id="loader">Processing OCR...</div>
    <div id="results"></div>

    <script>
        const upload = document.getElementById('upload');
        const image = document.getElementById('image');
        const imageContainer = document.getElementById('image-container');
        const cropBtn = document.getElementById('crop-btn');
        const loader = document.getElementById('loader');
        const results = document.getElementById('results');
        let cropper = null;
        let correctOrientation = 1;

        upload.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;

            // Read EXIF orientation
            EXIF.getData(file, function() {
                correctOrientation = EXIF.getTag(this, "Orientation") || 1;
            });

            const reader = new FileReader();
            reader.onload = function(event) {
                image.src = event.target.result;
                imageContainer.style.display = 'block';
                if (cropper) cropper.destroy();

                image.onload = function() {
                    // Apply rotation based on EXIF
                    let rotation = 0;
                    if (correctOrientation === 3) rotation = 180;
                    else if (correctOrientation === 6) rotation = 90;
                    else if (correctOrientation === 8) rotation = 270;
                    
                    image.style.transform = `rotate(${rotation}deg)`;

                    cropper = new Cropper(image, {
                        aspectRatio: NaN,
                        viewMode: 1,
                    });
                    cropBtn.style.display = 'inline-block';
                };
            };
            reader.readAsDataURL(file);
        });

        cropBtn.addEventListener('click', () => {
            if (!cropper) return;
            
            loader.style.display = 'block';
            results.innerHTML = '';

            const canvas = cropper.getCroppedCanvas();
            const croppedImageData = canvas.toDataURL('image/jpeg');

            Tesseract.recognize(
                croppedImageData,
                'eng',
                { logger: m => console.log(m) }
            ).then(({ data: { text } }) => {
                loader.style.display = 'none';
                processOcrText(text);
            }).catch(err => {
                console.error(err);
                loader.style.display = 'none';
                alert('OCR failed.');
            });
        });

        function processOcrText(text) {
            // Updated Regex to find common batch/lot patterns (e.g., LOT12345, BATCH: 998877)
            const regex = /(?:BATCH|LOT)?[\s:]*([A-Z0-9]{5,10})/gi;
            const matches = new Set();
            let match;

            while ((match = regex.exec(text)) !== null) {
                if (match[1].length >= 5) {
                    matches.add(match[1].toUpperCase());
                }
            }

            if (matches.size === 0) {
                results.innerHTML = '<p>No valid batch numbers found. Try cropping closer.</p>';
                return;
            }

            matches.forEach(batchCode => {
                const card = document.createElement('div');
                card.className = 'qr-card';
                
                const label = document.createElement('p');
                label.innerText = `Batch: ${batchCode}`;
                card.appendChild(label);

                const qrWrapper = document.createElement('div');
                card.appendChild(qrWrapper);

                const copyBtn = document.createElement('button');
                copyBtn.className = 'btn';
                copyBtn.innerText = 'Copy Code';
                copyBtn.onclick = () => {
                    navigator.clipboard.writeText(batchCode);
                    alert(`Copied: ${batchCode}`);
                };
                card.appendChild(copyBtn);

                results.appendChild(card);

                new QRCode(qrWrapper, {
                    text: batchCode,
                    width: 128,
                    height: 128
                });
            });
        }
    </script>
</body>
</html>


