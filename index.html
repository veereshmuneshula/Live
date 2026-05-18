<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>CP PLUS CCTV - 4-Channel DVR Surveillance</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #0a0e1a 0%, #0f1422 100%);
            min-height: 100vh;
            color: #e8e8e8;
            padding: 20px;
        }

        .container {
            max-width: 1600px;
            margin: 0 auto;
        }

        /* Header */
        .header {
            background: linear-gradient(135deg, #111827 0%, #1a1f2e 100%);
            border-radius: 24px;
            padding: 20px 28px;
            margin-bottom: 24px;
            border: 1px solid rgba(59, 130, 246, 0.2);
        }

        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 15px;
        }

        .logo-area h1 {
            font-size: 1.6rem;
            font-weight: 600;
            background: linear-gradient(135deg, #fff 0%, #60a5fa 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .logo-area p {
            font-size: 0.75rem;
            color: #6b7280;
            margin-top: 4px;
        }

        .status-badge {
            display: flex;
            align-items: center;
            gap: 10px;
            background: rgba(0, 0, 0, 0.4);
            padding: 8px 16px;
            border-radius: 40px;
        }

        .live-dot {
            width: 10px;
            height: 10px;
            background: #10b981;
            border-radius: 50%;
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.5; transform: scale(1.1); }
        }

        .device-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid rgba(75, 85, 99, 0.5);
        }

        .device-card {
            background: rgba(0, 0, 0, 0.3);
            padding: 6px 14px;
            border-radius: 30px;
            font-size: 0.75rem;
            font-family: monospace;
        }

        /* Main Grid */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 24px;
        }

        @media (min-width: 1100px) {
            .main-grid {
                grid-template-columns: 1.6fr 1fr;
            }
        }

        /* Video Panel */
        .video-panel {
            background: #111827;
            border-radius: 24px;
            overflow: hidden;
            border: 1px solid rgba(59, 130, 246, 0.2);
        }

        .panel-header {
            background: #1f2937;
            padding: 14px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            border-bottom: 1px solid #374151;
        }

        .channel-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .channel-btn {
            background: #374151;
            border: none;
            color: #e5e7eb;
            padding: 8px 20px;
            border-radius: 40px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 500;
            transition: all 0.2s;
        }

        .channel-btn:hover {
            background: #4b5563;
        }

        .channel-btn.active {
            background: #3b82f6;
            box-shadow: 0 2px 8px rgba(59, 130, 246, 0.4);
        }

        .method-selector {
            display: flex;
            gap: 8px;
        }

        .method-btn {
            background: #374151;
            border: none;
            color: #9ca3af;
            padding: 6px 14px;
            border-radius: 30px;
            cursor: pointer;
            font-size: 0.7rem;
            font-weight: 500;
        }

        .method-btn.active {
            background: #10b981;
            color: white;
        }

        .video-container {
            background: #000000;
            min-height: 480px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        #cameraImage {
            width: 100%;
            max-height: 520px;
            object-fit: contain;
            background: #000;
            display: none;
        }

        #rtspVideo {
            width: 100%;
            max-height: 520px;
            object-fit: contain;
            background: #000;
            display: none;
        }

        .fallback-message {
            text-align: center;
            padding: 40px;
            color: #6b7280;
        }

        .status-overlay {
            position: absolute;
            top: 15px;
            right: 15px;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(8px);
            padding: 6px 14px;
            border-radius: 30px;
            font-size: 0.7rem;
            font-family: monospace;
            z-index: 10;
        }

        .panel-footer {
            background: #1f2937;
            padding: 10px 20px;
            display: flex;
            justify-content: space-between;
            font-size: 0.7rem;
            border-top: 1px solid #374151;
            color: #9ca3af;
        }

        /* Controls Panel */
        .controls-panel {
            background: #111827;
            border-radius: 24px;
            border: 1px solid rgba(59, 130, 246, 0.2);
            overflow: hidden;
        }

        .section-title {
            background: #1f2937;
            padding: 14px 20px;
            font-weight: 600;
            font-size: 0.9rem;
            border-bottom: 1px solid #374151;
        }

        .ptz-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            padding: 20px;
        }

        .ptz-btn {
            background: #1f2937;
            border: 1px solid #374151;
            color: #e5e7eb;
            padding: 12px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.2s;
            text-align: center;
        }

        .ptz-btn:hover {
            background: #3b82f6;
            border-color: #3b82f6;
        }

        .info-card {
            background: #1f2937;
            margin: 20px;
            padding: 16px;
            border-radius: 16px;
            border-left: 3px solid #3b82f6;
        }

        .info-card h4 {
            font-size: 0.7rem;
            color: #60a5fa;
            margin-bottom: 12px;
            letter-spacing: 1px;
        }

        .info-card p {
            margin: 6px 0;
            font-size: 0.75rem;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .test-urls {
            margin: 20px;
            padding: 12px;
            background: #0f1422;
            border-radius: 12px;
            font-size: 0.7rem;
        }

        .test-urls a {
            color: #60a5fa;
            text-decoration: none;
            word-break: break-all;
            display: block;
            margin: 5px 0;
        }

        .btn {
            background: #3b82f6;
            border: none;
            color: white;
            padding: 10px 18px;
            border-radius: 12px;
            cursor: pointer;
            margin: 5px 5px 0 0;
            font-size: 0.8rem;
        }

        .btn-secondary {
            background: #374151;
        }

        .btn-warning {
            background: #f59e0b;
        }

        .note {
            background: rgba(245, 158, 11, 0.1);
            border-left: 3px solid #f59e0b;
            padding: 14px;
            margin: 20px;
            border-radius: 12px;
            font-size: 0.7rem;
        }

        .note code {
            background: #000;
            padding: 2px 6px;
            border-radius: 6px;
            color: #f59e0b;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="header">
        <div class="header-top">
            <div class="logo-area">
                <h1>📹 CP PLUS CCTV Surveillance</h1>
                <p>4-Channel DVR | Port 25001</p>
            </div>
            <div class="status-badge">
                <span class="live-dot"></span>
                <span>System: <span id="globalStatus">Connecting...</span></span>
            </div>
        </div>
        <div class="device-grid">
            <div class="device-card">📟 CP-UVR-0401E1-IC2</div>
            <div class="device-card">🌐 192.168.1.4:<span id="displayPort">25001</span></div>
            <div class="device-card">🖧 5c:35:48:e9:5d:ad</div>
            <div class="device-card">📀 V4.000.00AT003.0.R</div>
        </div>
    </div>

    <div class="main-grid">
        <div class="video-panel">
            <div class="panel-header">
                <div class="channel-buttons" id="channelButtons"></div>
                <div class="method-selector">
                    <button class="method-btn active" data-method="jpeg" onclick="setMethod('jpeg')">📸 JPEG Poll</button>
                    <button class="method-btn" data-method="rtsp" onclick="setMethod('rtsp')">🎥 RTSP (VLC)</button>
                </div>
            </div>
            <div class="video-container">
                <img id="cameraImage" src="" alt="Camera Feed">
                <video id="rtspVideo" controls autoplay playsinline></video>
                <div class="status-overlay" id="statusOverlay">
                    <span id="statusIcon">⏳</span> <span id="statusText">Initializing...</span>
                </div>
            </div>
            <div class="panel-footer">
                <span>🎥 Camera <strong id="currentCamLabel">1</strong></span>
                <span>🕐 Last update: <strong id="timestamp">--:--:--</strong></span>
                <span id="fpsIndicator">📡 -- fps</span>
            </div>
        </div>

        <div class="controls-panel">
            <div class="section-title">🎮 PTZ Camera Controls</div>
            <div class="ptz-grid">
                <button class="ptz-btn" onclick="sendPTZ('Up')">▲ Up</button>
                <button class="ptz-btn" onclick="sendPTZ('Down')">▼ Down</button>
                <button class="ptz-btn" onclick="sendPTZ('Left')">◀ Left</button>
                <button class="ptz-btn" onclick="sendPTZ('Right')">▶ Right</button>
                <button class="ptz-btn" onclick="sendPTZ('ZoomIn')">🔍 Zoom+</button>
                <button class="ptz-btn" onclick="sendPTZ('ZoomOut')">🔍 Zoom-</button>
                <button class="ptz-btn" onclick="sendPTZ('FocusIn')">🎯 Focus+</button>
                <button class="ptz-btn" onclick="sendPTZ('FocusOut')">🎯 Focus-</button>
                <button class="ptz-btn" onclick="sendPTZ('Preset1')">⭐ Preset 1</button>
            </div>

            <div class="info-card">
                <h4>📋 DEVICE INFORMATION</h4>
                <p><span>Device Model:</span><span>CP-UVR-0401E1-IC2</span></p>
                <p><span>IP Address:</span><span>192.168.1.4</span></p>
                <p><span>HTTP Port:</span><span>25001</span></p>
                <p><span>MAC Address:</span><span>5c:35:48:e9:5d:ad</span></p>
                <p><span>Firmware:</span><span>V4.000.00AT003.0.R</span></p>
                <p><span>Gateway:</span><span>192.168.1.1</span></p>
                <p><span>Serial No.:</span><span>VAY4K0CW5F7QWCT</span></p>
                <p><span>Channels:</span><span>4</span></p>
                <p><span>Status:</span><span style="color:#10b981;">✓ Initialized</span></p>
            </div>

            <div class="test-urls">
                <strong>🔗 Test these URLs directly in browser:</strong>
                <a href="http://192.168.1.4:25001/cgi-bin/snapshot.cgi?chn=1&u=admin&p=admin" target="_blank">1️⃣ Test Snapshot URL 1</a>
                <a href="http://192.168.1.4:25001/cgi-bin/jpeg.cgi?channel=1&user=admin&password=admin" target="_blank">2️⃣ Test Snapshot URL 2</a>
                <a href="http://admin:admin@192.168.1.4:25001/cgi-bin/snapshot.cgi?chn=1" target="_blank">3️⃣ Test with auth in URL</a>
                <a href="http://192.168.1.4:25001" target="_blank">4️⃣ Test DVR Web Interface</a>
            </div>

            <div class="note">
                <strong>🔧 TROUBLESHOOTING - No Video Feed:</strong><br><br>
                ✅ DVR is reachable (ping works)<br>
                ✅ Port 25001 is open<br><br>
                <strong>Click the test URLs above</strong> - if any show a camera image, copy that URL format!<br><br>
                <strong>Try RTSP in VLC Media Player:</strong><br>
                <code>rtsp://192.168.1.4:554/cam/realmonitor?channel=1&subtype=0</code><br>
                <code>rtsp://admin:admin@192.168.1.4:554/streaming/channels/101</code><br><br>
                <strong>Default CP Plus Credentials:</strong> admin / admin or admin / 12345
            </div>
        </div>
    </div>
</div>

<script>
    // ============================================
    // CP PLUS DVR - PORT 25001
    // Multiple URL attempts
    // ============================================
    
    let currentIp = "192.168.1.4";
    let currentPort = 25001;
    let currentChannel = 1;
    let username = "admin";
    let password = "admin";
    let refreshInterval = null;
    let fpsCount = 0;
    let lastFpsTime = Date.now();
    let currentMethod = "jpeg"; // jpeg or rtsp
    let urlAttemptIndex = 0;
    
    // All possible snapshot URL formats to try
    const snapshotUrls = [
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/cgi-bin/snapshot.cgi?chn=${ch}&u=${u}&p=${p}`, name: "Format 1" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/cgi-bin/snapshot.cgi?channel=${ch}&username=${u}&password=${p}`, name: "Format 2" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/cgi-bin/jpeg.cgi?chn=${ch}&user=${u}&password=${p}`, name: "Format 3" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/cgi-bin/jpeg.cgi?channel=${ch}&user=${u}&pwd=${p}`, name: "Format 4" },
        { url: (ip, port, ch, u, p) => `http://${u}:${p}@${ip}:${port}/cgi-bin/snapshot.cgi?chn=${ch}`, name: "Format 5" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/snapshot.jpg?chan=${ch}&user=${u}&pass=${p}`, name: "Format 6" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/image?ch=${ch}&user=${u}&password=${p}`, name: "Format 7" },
        { url: (ip, port, ch, u, p) => `http://${ip}:${port}/onvif/snapshot?channel=${ch}`, name: "Format 8" },
    ];
    
    let currentSnapshotIndex = 0;
    let consecutiveFails = 0;
    
    function getCurrentSnapshotUrl() {
        try {
            return snapshotUrls[currentSnapshotIndex].url(currentIp, currentPort, currentChannel, username, password);
        } catch(e) {
            return `http://${currentIp}:${currentPort}/cgi-bin/snapshot.cgi?chn=${currentChannel}&u=${username}&p=${password}`;
        }
    }
    
    function getRTSPUrl() {
        // Common RTSP formats for CP Plus
        const rtspFormats = [
            `rtsp://${username}:${password}@${currentIp}:554/cam/realmonitor?channel=${currentChannel}&subtype=0`,
            `rtsp://${username}:${password}@${currentIp}:554/streaming/channels/${currentChannel}01`,
            `rtsp://${username}:${password}@${currentIp}:554/live/ch${currentChannel}`,
            `rtsp://${currentIp}:554/cam/realmonitor?channel=${currentChannel}&subtype=0`,
        ];
        return rtspFormats[0];
    }
    
    function setMethod(method) {
        currentMethod = method;
        document.querySelectorAll('.method-btn').forEach(btn => {
            btn.classList.remove('active');
            if (btn.dataset.method === method) btn.classList.add('active');
        });
        
        // Hide both, show appropriate
        document.getElementById('cameraImage').style.display = method === 'jpeg' ? 'block' : 'none';
        document.getElementById('rtspVideo').style.display = method === 'rtsp' ? 'block' : 'none';
        
        if (method === 'jpeg') {
            if (refreshInterval) clearInterval(refreshInterval);
            startJPEGStream();
        } else if (method === 'rtsp') {
            if (refreshInterval) clearInterval(refreshInterval);
            startRTSPStream();
        }
    }
    
    function startJPEGStream() {
        const img = document.getElementById('cameraImage');
        
        const loadImage = () => {
            const url = getCurrentSnapshotUrl();
            const cacheBuster = Date.now();
            img.src = `${url}&_=${cacheBuster}`;
            document.getElementById('timestamp').innerHTML = new Date().toLocaleTimeString();
            fpsCount++;
            
            const now = Date.now();
            if (now - lastFpsTime >= 1000) {
                document.getElementById('fpsIndicator').innerHTML = `📡 ${fpsCount} fps`;
                fpsCount = 0;
                lastFpsTime = now;
            }
        };
        
        img.onload = () => {
            consecutiveFails = 0;
            currentSnapshotIndex = 0;
            document.getElementById('statusIcon').innerHTML = '🟢';
            document.getElementById('statusText').innerHTML = `Live (${snapshotUrls[currentSnapshotIndex].name})`;
            document.getElementById('globalStatus').innerHTML = 'Live ✅';
        };
        
        img.onerror = () => {
            consecutiveFails++;
            console.log(`Failed: ${snapshotUrls[currentSnapshotIndex].name} (${consecutiveFails})`);
            
            if (consecutiveFails >= 2 && currentSnapshotIndex < snapshotUrls.length - 1) {
                currentSnapshotIndex++;
                consecutiveFails = 0;
                document.getElementById('statusText').innerHTML = `Trying ${snapshotUrls[currentSnapshotIndex].name}...`;
            } else if (consecutiveFails >= 5) {
                document.getElementById('statusIcon').innerHTML = '⚠️';
                document.getElementById('statusText').innerHTML = 'No video. Try test URLs below.';
                document.getElementById('globalStatus').innerHTML = 'No Feed ⚠️';
            }
        };
        
        loadImage();
        
        if (refreshInterval) clearInterval(refreshInterval);
        refreshInterval = setInterval(loadImage, 300);
    }
    
    function startRTSPStream() {
        const video = document.getElementById('rtspVideo');
        const rtspUrl = getRTSPUrl();
        
        // HTML5 video doesn't natively support RTSP
        // Show instructions for VLC
        video.style.display = 'none';
        const container = document.querySelector('.video-container');
        let existingMsg = document.querySelector('.vlc-message');
        if (existingMsg) existingMsg.remove();
        
        const vlcMsg = document.createElement('div');
        vlcMsg.className = 'vlc-message';
        vlcMsg.style.cssText = 'text-align:center; padding:40px; color:#9ca3af;';
        vlcMsg.innerHTML = `
            <strong>🎥 RTSP Stream URL</strong><br><br>
            <code style="background:#000; padding:10px; display:inline-block; border-radius:8px; word-break:break-all;">${rtspUrl}</code><br><br>
            <strong>To view this camera feed:</strong><br>
            1. Download <a href="https://www.videolan.org/vlc/" target="_blank" style="color:#60a5fa;">VLC Media Player</a><br>
            2. Open VLC → Media → Open Network Stream<br>
            3. Paste the URL above and click Play<br><br>
            Or try <a href="${rtspUrl}" target="_blank" style="color:#60a5fa;">click here</a> if you have RTSP player installed.
        `;
        container.appendChild(vlcMsg);
        
        document.getElementById('statusText').innerHTML = 'RTSP Mode - Use VLC';
        document.getElementById('globalStatus').innerHTML = 'RTSP Ready';
    }
    
    function changeChannel(channel) {
        currentChannel = channel;
        document.getElementById('currentCamLabel').innerHTML = channel;
        
        document.querySelectorAll('.channel-btn').forEach(btn => {
            btn.classList.remove('active');
            if (parseInt(btn.dataset.channel) === channel) btn.classList.add('active');
        });
        
        consecutiveFails = 0;
        currentSnapshotIndex = 0;
        
        if (currentMethod === 'jpeg') {
            startJPEGStream();
        } else {
            startRTSPStream();
        }
    }
    
    function sendPTZ(command) {
        const ptzMap = {
            'Up': 'up', 'Down': 'down', 'Left': 'left', 'Right': 'right',
            'ZoomIn': 'zoomin', 'ZoomOut': 'zoomout',
            'FocusIn': 'focusin', 'FocusOut': 'focusout', 'Preset1': 'preset'
        };
        const cmd = ptzMap[command];
        if (!cmd) return;
        
        const ptzUrl = `http://${currentIp}:${currentPort}/cgi-bin/ptz.cgi?action=start&channel=${currentChannel}&code=${cmd}&username=${username}&password=${password}`;
        
        fetch(ptzUrl, { mode: 'no-cors' })
            .then(() => {
                const status = document.getElementById('statusText');
                const original = status.innerHTML;
                status.innerHTML = `🎮 ${command}`;
                setTimeout(() => { if (document.getElementById('statusText').innerHTML === `🎮 ${command}`) status.innerHTML = original; }, 1000);
            })
            .catch(err => console.log('PTZ:', err));
    }
    
    function initChannels() {
        const container = document.getElementById('channelButtons');
        container.innerHTML = '';
        for (let i = 1; i <= 4; i++) {
            const btn = document.createElement('button');
            btn.className = `channel-btn ${i === 1 ? 'active' : ''}`;
            btn.dataset.channel = i;
            btn.innerHTML = `📷 Camera ${i}`;
            btn.onclick = () => changeChannel(i);
            container.appendChild(btn);
        }
    }
    
    // Initialize
    window.onload = () => {
        initChannels();
        startJPEGStream();
    };
    
    window.onbeforeunload = () => {
        if (refreshInterval) clearInterval(refreshInterval);
    };
</script>
</body>
</html>
