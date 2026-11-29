<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>CutZen Studio - Global Video Editor & Photo Maker</title>
  <style>
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
    body { margin: 0; background: #0f172a; color: #f8fafc; display: flex; flex-direction: column; align-items: center; padding: 15px; min-height: 100vh; top: 0 !important; }
    .header { width: 100%; max-width: 1050px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; flex-wrap: wrap; gap: 10px; }
    .title-group { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    h1 { color: #38bdf8; margin: 0; font-size: 24px; }
    .badge { background: #10b981; color: #fff; padding: 5px 12px; border-radius: 20px; font-size: 12px; font-weight: bold; }
    .translate-box { background: #1e293b; border: 1px solid #38bdf8; padding: 4px 10px; border-radius: 8px; display: flex; align-items: center; gap: 6px; }
    .goog-te-gadget { font-size: 0 !important; color: transparent !important; }
    .goog-te-gadget .goog-te-combo { background: #0f172a; color: #f8fafc; border: 1px solid #475569; padding: 5px 8px; border-radius: 6px; font-size: 13px; font-weight: bold; outline: none; cursor: pointer; margin: 0 !important; }
    .goog-te-banner-frame.skiptranslate, .VIpgJd-ZVi9od-ORHb-OEVmcd { display: none !important; }
    .mode-tabs { width: 100%; max-width: 1050px; display: flex; gap: 10px; margin-bottom: 15px; }
    .tab-btn { flex: 1; padding: 12px; border-radius: 10px; border: 1px solid #38bdf8; background: #1e293b; color: #cbd5e1; font-weight: bold; font-size: 14px; cursor: pointer; transition: 0.2s; }
    .tab-btn.active { background: #0284c7; color: #fff; border-color: #38bdf8; box-shadow: 0 4px 12px rgba(2, 132, 199, 0.4); }
    .container { max-width: 1050px; width: 100%; background: #1e293b; padding: 20px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.5); }
    .upload-box { display: block; border: 2px dashed #38bdf8; padding: 25px; text-align: center; border-radius: 12px; cursor: pointer; margin-bottom: 20px; background: #0f172a; transition: 0.2s; }
    .upload-box:hover { background: #172554; }
    .workspace { display: grid; grid-template-columns: 1.4fr 1fr; gap: 20px; }
    @media (max-width: 768px) { .workspace { grid-template-columns: 1fr; } }
    video, canvas { width: 100%; border-radius: 10px; background: #000; max-height: 440px; object-fit: contain; }
    canvas#processCanvas { display: none; }
    .controls { background: #0f172a; padding: 15px; border-radius: 12px; display: flex; flex-direction: column; gap: 12px; }
    .group { border-bottom: 1px solid #334155; padding-bottom: 10px; }
    .group h3 { margin: 0 0 8px 0; font-size: 15px; color: #38bdf8; }
    label { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 4px; color: #cbd5e1; }
    input[type="range"] { width: 100%; accent-color: #38bdf8; }
    .row { display: flex; gap: 8px; }
    .row input, select { width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #475569; background: #1e293b; color: #fff; font-size: 13px; }
    .btn-quick { background: #334155; color: #38bdf8; border: 1px solid #475569; padding: 8px; border-radius: 6px; cursor: pointer; font-size: 12px; width: 100%; margin-top: 6px; }
    button.primary { background: #0284c7; color: white; border: none; padding: 14px; border-radius: 8px; font-size: 15px; font-weight: bold; cursor: pointer; width: 100%; }
    button.record { background: #e11d48; color: white; border: none; padding: 11px; border-radius: 6px; font-weight: bold; cursor: pointer; width: 100%; margin-top: 6px; font-size: 13px; }
    button:disabled { background: #475569; cursor: not-allowed; }
    .status-text { text-align: center; margin-top: 10px; color: #fbbf24; font-size: 14px; font-weight: bold; }
    .thumb-list { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 10px; max-height: 110px; overflow-y: auto; }
    .thumb-list img { width: 55px; height: 55px; object-fit: cover; border-radius: 6px; border: 1px solid #38bdf8; }
    .footer { max-width: 1050px; width: 100%; text-align: center; margin-top: 25px; font-size: 12px; color: #94a3b8; line-height: 1.6; padding-bottom: 60px; }
  </style>
</head>
<body>
  <div class="header">
    <div class="title-group">
      <h1>🎬 CutZen Studio</h1>
      <span class="badge">100+ Ngôn Ngữ • Toàn Cầu</span>
    </div>
    <div class="translate-box">
      <span>🌐</span>
      <div id="google_translate_element"></div>
    </div>
  </div>

  <div class="mode-tabs">
    <button class="tab-btn active" id="tabVideo" type="button" onclick="switchMode('video')">🎬 1. Sửa Video Có Sẵn</button>
    <button class="tab-btn" id="tabPhoto" type="button" onclick="switchMode('photo')">🖼️ 2. Ghép Ảnh Động + Nhạc</button>
  </div>

  <div style="max-width: 1050px; width: 100%; background: rgba(56, 189, 248, 0.12); border: 1px solid #38bdf8; color: #e2e8f0; padding: 10px 15px; border-radius: 10px; font-size: 13px; text-align: center; margin-bottom: 15px;">
    🎁 <strong>Phiên bản Cộng đồng Miễn phí 100%:</strong> Hiện tại toàn bộ tính năng chỉnh sửa video và tạo video từ ảnh được mở miễn phí không giới hạn để phục vụ cộng đồng trải nghiệm.
  </div>

  <!-- CHẾ ĐỘ 1: SỬA VIDEO CÓ SẴN -->
  <div class="container" id="sectionVideo">
    <label for="videoInput" class="upload-box">
      <strong style="display:block; color:#fff; font-size:15px;">📁 Bấm chọn video từ điện thoại hoặc máy tính (Hỗ trợ mọi dòng máy)</strong>
      <p style="font-size: 12px; color: #94a3b8; margin: 5px 0 0 0;">Máy tính RAM mạnh hỗ trợ video dài nhiều giờ • Điện thoại nên dùng video ngắn • Bảo mật 100%</p>
      <input type="file" id="videoInput" accept="video/*,video/mp4,video/quicktime" style="display: none;">
    </label>

    <div class="workspace" id="workspace" style="display: none;">
      <div>
        <video id="videoPreview" controls playsinline webkit-playsinline preload="metadata"></video>
        <canvas id="processCanvas"></canvas>
        <div id="status" class="status-text"></div>
      </div>

      <div class="controls">
        <div class="group">
          <h3>✂️ 1. Cắt đoạn video (Giờ : Phút : Giây)</h3>
          <div class="row">
            <div>
              <label>Bắt đầu (VD: 00:00:00):</label>
              <input type="text" id="startTime" value="00:00:00">
              <button class="btn-quick" type="button" onclick="setMarker('start')">📍 Lấy mốc đang phát</button>
            </div>
            <div>
              <label>Kết thúc (VD: 01:30:00):</label>
              <input type="text" id="endTime" value="00:00:10">
              <button class="btn-quick" type="button" onclick="setMarker('end')">📍 Lấy mốc đang phát</button>
            </div>
          </div>
        </div>

        <div class="group">
          <h3>🎨 2. Chỉnh màu & Làm đẹp hình ảnh</h3>
          <label><span>Độ sáng:</span> <span id="valBright">100%</span></label>
          <input type="range" id="brightness" min="50" max="150" value="100">
          <label><span>Độ sắc nét (Tương phản):</span> <span id="valContrast">100%</span></label>
          <input type="range" id="contrast" min="50" max="150" value="100">
          <label><span>Độ tươi màu:</span> <span id="valSaturate">100%</span></label>
          <input type="range" id="saturate" min="0" max="200" value="100">
        </div>

        <div class="group" style="border: none;">
          <h3>🎙️ 3. Chỉnh giọng nói & Lồng tiếng</h3>
          <label><span>Âm lượng gốc:</span> <span id="valVol">100%</span></label>
          <input type="range" id="volume" min="0" max="200" value="100">
          <label><span>Tông giọng & Tốc độ:</span> <span id="valPitch">1.0x</span></label>
          <input type="range" id="pitch" min="0.7" max="1.5" step="0.05" value="1.0">
          <button class="record" id="voiceOverBtn" type="button">🎤 Bắt đầu ghi âm lồng tiếng</button>
          <div id="voiceOverStatus" style="font-size:12px; color:#fbbf24; margin-top:4px;">Chưa có bản ghi âm lồng tiếng</div>
          <audio id="voiceAudio" playsinline style="display:none;"></audio>
        </div>

        <button class="primary" id="exportBtn" type="button">⬇️ Xuất & Lưu Video Hoàn Chỉnh</button>
      </div>
    </div>
  </div>
  <!-- CHẾ ĐỘ 2: GHÉP HÌNH ẢNH ĐỘNG + NHẠC + GHI ÂM MICRO -->
  <div class="container" id="sectionPhoto" style="display: none;">
    <div class="workspace">
      <div>
        <canvas id="photoCanvas" width="1280" height="720" style="display:block;"></canvas>
        <div id="photoStatus" class="status-text">Chọn ảnh nền ở bên phải để xem trước và tạo video</div>
        <div class="thumb-list" id="thumbList"></div>
      </div>

      <div class="controls">
        <div class="group">
          <h3>🖼️ 1. Chọn ảnh, Nhạc & Lồng tiếng</h3>
          <label for="imageFilesInput" class="btn-quick" style="text-align:center; display:block; font-weight:bold; padding:10px; background:#1e293b; color:#38bdf8; border:1px dashed #38bdf8;">
            ➕ Chọn nhiều ảnh cảnh nền (JPG, PNG...)
            <input type="file" id="imageFilesInput" accept="image/*" multiple style="display:none;">
          </label>
          <div id="imgCountText" style="font-size:12px; color:#10b981; margin-top:4px;">Chưa chọn ảnh nền</div>

          <label for="musicFileInput" class="btn-quick" style="text-align:center; display:block; font-weight:bold; padding:10px; background:#1e293b; color:#38bdf8; border:1px dashed #38bdf8; margin-top:8px;">
            🎧 Chọn tệp nhạc nền có sẵn (MP3, WAV...)
            <input type="file" id="musicFileInput" accept="audio/*" style="display:none;">
          </label>
          <div id="musicNameText" style="font-size:12px; color:#10b981; margin-top:4px;">Chưa chọn nhạc nền</div>
          <audio id="bgMusicPlayer" playsinline style="display:none;"></audio>

          <button class="record" id="photoVoiceBtn" type="button" style="margin-top:8px;">🎤 Ghi âm lồng tiếng trực tiếp (Micro)</button>
          <div id="photoVoiceStatus" style="font-size:12px; color:#fbbf24; margin-top:4px;">Chưa có bản ghi âm lồng tiếng</div>
          <audio id="photoVoicePlayer" playsinline style="display:none;"></audio>
        </div>

        <div class="group">
          <h3>🧍 2. Chèn ảnh nhân vật / Lớp phủ (Tùy chọn)</h3>
          <label for="overlayInput" class="btn-quick" style="text-align:center; display:block; font-weight:bold; padding:10px; background:#1e293b; color:#38bdf8; border:1px dashed #38bdf8;">
            ✨ Chọn 1 ảnh nhân vật (PNG tách nền) đè lên cảnh
            <input type="file" id="overlayInput" accept="image/*" style="display:none;">
          </label>
          <div id="overlayNameText" style="font-size:12px; color:#fbbf24; margin-top:4px;">Không có ảnh nhân vật đè lên</div>
          <div class="row" style="margin-top:6px;">
            <div style="flex:1;">
              <label>Vị trí nhân vật:</label>
              <select id="overlayPos" onchange="refreshPhotoPreview()">
                <option value="center">Ở giữa cảnh</option>
                <option value="left">Góc bên trái</option>
                <option value="right">Góc bên phải</option>
              </select>
            </div>
            <div style="flex:1;">
              <label><span>Cỡ ảnh:</span> <span id="valOverlayScale">50%</span></label>
              <input type="range" id="overlayScale" min="20" max="100" value="50" oninput="document.getElementById('valOverlayScale').innerText = this.value + '%'; refreshPhotoPreview();">
            </div>
          </div>
        </div>

        <div class="group">
          <h3>🎨 3. Chuyển động & Làm đậm / Đổi tông màu</h3>
          <div class="row">
            <div style="flex:1;">
              <label>Hiệu ứng chuyển động:</label>
              <select id="motionEffect">
                <option value="zoomIn">🔍 Phóng to dần (Động)</option>
                <option value="zoomOut">🔎 Thu nhỏ dần (Động)</option>
                <option value="none">⏸️ Đứng yên</option>
              </select>
            </div>
            <div style="flex:1;">
              <label>Chuyển tông màu ảnh:</label>
              <select id="colorTone" onchange="refreshPhotoPreview()">
                <option value="none">🌈 Màu gốc ban đầu</option>
                <option value="vivid">🔥 Đậm màu & Rực rỡ</option>
                <option value="bw">⚫ Đen trắng (Cổ điển)</option>
                <option value="sepia">📜 Nâu vàng (Hoài niệm)</option>
                <option value="cool">❄️ Tông lạnh (Xanh dịu)</option>
                <option value="warm">☀️ Tông ấm (Vàng nắng)</option>
              </select>
            </div>
          </div>
          <label style="margin-top:6px;"><span>Làm đậm & Sắc nét ảnh:</span> <span id="valPhotoContrast">100%</span></label>
          <input type="range" id="photoContrast" min="60" max="180" value="100" oninput="document.getElementById('valPhotoContrast').innerText = this.value + '%'; refreshPhotoPreview();">
        </div>

        <div class="group" style="border:none;">
          <h3>⏱️ 4. Thời gian & Khung hình xuất</h3>
          <label><span>Thời gian mỗi ảnh:</span> <span id="valSecPerImg">4 giây</span></label>
          <input type="range" id="secPerImg" min="1" max="15" value="4" oninput="document.getElementById('valSecPerImg').innerText = this.value + ' giây'">
          <label style="margin-top:6px;">Tỷ lệ khung hình video:</label>
          <select id="aspectRatio" onchange="updatePhotoCanvasSize()">
            <option value="1280x720">16:9 Ngang (YouTube / TV)</option>
            <option value="720x1280">9:16 Dọc (TikTok / YouTube Shorts)</option>
            <option value="1080x1080">1:1 Vuông (Facebook / Instagram)</option>
          </select>
        </div>

        <button class="primary" id="exportPhotoBtn" type="button">🎬 Tạo & Xuất Video Hoàn Chỉnh</button>
      </div>
    </div>
  </div>

  <div class="footer">
    © 2026 CutZen Studio. Công cụ xử lý video trực tiếp trên thiết bị người dùng.<br>
    Điều khoản & Pháp lý: Người dùng tự chịu trách nhiệm về bản quyền nội dung, hình ảnh, âm thanh sử dụng và cam kết tuân thủ quy định pháp luật hiện hành.
  </div>

  <script type="text/javascript">
    function googleTranslateElementInit() {
      new google.translate.TranslateElement({
        pageLanguage: 'vi',
        layout: google.translate.TranslateElement.InlineLayout.SIMPLE,
        autoDisplay: false
      }, 'google_translate_element');
    }
  </script>
<script type="text/javascript" src="https://google.com"></script>
  <script>
    // --- TIỆN ÍCH 1: KHỬ TIẾNG ỒN MICRO & LỌC GIỌNG NÓI ---
    (function () {
      if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        const origGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
        navigator.mediaDevices.getUserMedia = function (constraints) {
          if (constraints && constraints.audio) {
            const audioCfg = typeof constraints.audio === 'object' ? constraints.audio : {};
            constraints.audio = Object.assign({}, audioCfg, {
              noiseSuppression: true,
              echoCancellation: true,
              autoGainControl: true
            });
          }
          return origGetUserMedia(constraints);
        };
      }

      let currentTone = 'warm';
      function applyVoiceFilter(mediaEl) {
        if (!mediaEl || mediaEl.dataset.filtered) return;
        mediaEl.dataset.filtered = 'true';
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;

        mediaEl.addEventListener('play', function () {
          if (!mediaEl._ctx) {
            const ctx = new AudioCtx();
            const src = ctx.createMediaElementSource(mediaEl);
            const breathCut = ctx.createBiquadFilter();
            breathCut.type = 'highpass'; breathCut.frequency.value = 120;
            const hissCut = ctx.createBiquadFilter();
            hissCut.type = 'lowpass'; hissCut.frequency.value = 6500;
            const toneEQ = ctx.createBiquadFilter();
            toneEQ.type = 'peaking';
            const compressor = ctx.createDynamicsCompressor();
            compressor.threshold.value = -24; compressor.ratio.value = 4;

            src.connect(breathCut);
            breathCut.connect(hissCut);
            hissCut.connect(toneEQ);
            toneEQ.connect(compressor);
            compressor.connect(ctx.destination);
            mediaEl._ctx = ctx; mediaEl._toneEQ = toneEQ;
          }
          if (mediaEl._ctx.state === 'suspended') mediaEl._ctx.resume();
          const eq = mediaEl._toneEQ;
          if (currentTone === 'clear') { eq.frequency.value = 2800; eq.gain.value = 6; }
          else if (currentTone === 'deep') { eq.frequency.value = 180; eq.gain.value = 7; }
          else { eq.frequency.value = 320; eq.gain.value = 5; }
        });
      }

      window.addEventListener('DOMContentLoaded', function () {
        const bar = document.createElement('div');
        bar.style.cssText = 'position:fixed;bottom:12px;right:12px;z-index:9999;background:#1e293b;color:#fff;padding:8px 12px;border-radius:10px;border:1px solid #38bdf8;font-size:13px;box-shadow:0 4px 12px rgba(0,0,0,0.4);';
        bar.innerHTML = '🎙️ Lọc hơi thở & Giọng: ' +
          '<select id="czVoiceTone" style="background:#0f172a;color:#38bdf8;border:1px solid #38bdf8;border-radius:6px;padding:3px 6px;font-weight:bold;">' +
          '<option value="warm">Trầm ấm</option>' +
          '<option value="clear">Thanh sáng</option>' +
          '<option value="deep">Trầm dày</option>' +
          '</select>';
        document.body.appendChild(bar);
        document.getElementById('czVoiceTone').addEventListener('change', function (e) { currentTone = e.target.value; });
        setInterval(function () { document.querySelectorAll('audio, video').forEach(applyVoiceFilter); }, 1000);
      });
    })();

    // --- TIỆN ÍCH 2: TỰ ĐỘNG NÉN ẢNH NẶNG (>3MB) CHO MÁY YẾU ---
    (function () {
      function compressHeavyImage(file) {
        return new Promise(function (resolve) {
          if (!file.type.startsWith('image/') || file.size < 3 * 1024 * 1024) return resolve(file);
          const img = new Image();
          const url = URL.createObjectURL(file);
          img.onload = function () {
            const maxSide = 1920;
            let w = img.width, h = img.height;
            if (w > maxSide || h > maxSide) {
              if (w > h) { h = Math.round(h * maxSide / w); w = maxSide; }
              else { w = Math.round(w * maxSide / h); h = maxSide; }
            }
            const canvas = document.createElement('canvas');
            canvas.width = w; canvas.height = h;
            canvas.getContext('2d').drawImage(img, 0, 0, w, h);
            URL.revokeObjectURL(url);
            canvas.toBlob(function (blob) {
              resolve(blob ? new File([blob], file.name, { type: 'image/jpeg' }) : file);
            }, 'image/jpeg', 0.85);
          };
          img.onerror = function () { URL.revokeObjectURL(url); resolve(file); };
          img.src = url;
        });
      }

      window.addEventListener('DOMContentLoaded', function () {
        document.addEventListener('change', async function (e) {
          const inp = e.target;
          if (inp && inp.type === 'file' && inp.files && inp.files.length > 0 && !inp.dataset.processed) {
            const dt = new DataTransfer();
            let changed = false;
            for (let i = 0; i < inp.files.length; i++) {
              const f = inp.files[i];
              if (f.type.startsWith('image/') && f.size >= 3 * 1024 * 1024) {
                dt.items.add(await compressHeavyImage(f));
                changed = true;
              } else { dt.items.add(f); }
            }
            if (changed) {
              inp.dataset.processed = 'true';
              inp.files = dt.files;
              inp.dispatchEvent(new Event('change', { bubbles: true }));
              setTimeout(function () { delete inp.dataset.processed; }, 500);
            }
          }
        }, true);
      });
    })();

    // --- LÕI XỬ LÝ CHÍNH CỦA CUTZEN STUDIO ---
    function switchMode(mode) {
      document.getElementById('sectionVideo').style.display = mode === 'video' ? 'block' : 'none';
      document.getElementById('sectionPhoto').style.display = mode === 'photo' ? 'block' : 'none';
      document.getElementById('tabVideo').classList.toggle('active', mode === 'video');
      document.getElementById('tabPhoto').classList.toggle('active', mode === 'photo');
    }

    function getSupportedVideoType() {
      const types = ['video/mp4', 'video/webm;codecs=vp8,opus', 'video/webm', ''];
      for (let t of types) {
        if (!t || (window.MediaRecorder && MediaRecorder.isTypeSupported(t))) return t;
      }
      return '';
    }

    function getSupportedAudioType() {
      const types = ['audio/mp4', 'audio/webm', 'audio/ogg', ''];
      for (let t of types) {
        if (!t || (window.MediaRecorder && MediaRecorder.isTypeSupported(t))) return t;
      }
      return '';
    }

    function formatTime(sec) {
      const h = String(Math.floor(sec / 3600)).padStart(2, '0');
      const m = String(Math.floor((sec % 3600) / 60)).padStart(2, '0');
      const s = String(Math.floor(sec % 60)).padStart(2, '0');
      return h + ':' + m + ':' + s;
    }

    function parseTime(str) {
      const p = str.split(':').map(Number);
            if (p.length === 3) return (p.at(0) || 0) * 3600 + (p.at(1) || 0) * 60 + (p.at(2) || 0);
      if (p.length === 2) return (p.at(0) || 0) * 60 + (p.at(1) || 0);

      return Number(str) || 0;
    }

    // === CHẾ ĐỘ 1: XỬ LÝ SỬA VIDEO CÓ SẴN ===
    const videoInput = document.getElementById('videoInput');
    const videoPreview = document.getElementById('videoPreview');
    const processCanvas = document.getElementById('processCanvas');
    const statusText = document.getElementById('status');

    videoInput.addEventListener('change', function (e) {
            const file = e.target.files;
      if (!file) return;
      videoPreview.src = URL.createObjectURL(file);
      document.getElementById('workspace').style.display = 'grid';
      videoPreview.onloadedmetadata = function () {
        document.getElementById('startTime').value = '00:00:00';
        document.getElementById('endTime').value = formatTime(videoPreview.duration);
        statusText.innerText = '✅ Đã tải video sẵn sàng chỉnh sửa!';
      };
    });

    function setMarker(type) {
      const cur = formatTime(videoPreview.currentTime || 0);
      if (type === 'start') document.getElementById('startTime').value = cur;
      else document.getElementById('endTime').value = cur;
    }

    function updateVideoFilterPreview() {
      const b = document.getElementById('brightness').value;
      const c = document.getElementById('contrast').value;
      const s = document.getElementById('saturate').value;
      const v = document.getElementById('volume').value;
      const p = document.getElementById('pitch').value;

      document.getElementById('valBright').innerText = b + '%';
      document.getElementById('valContrast').innerText = c + '%';
      document.getElementById('valSaturate').innerText = s + '%';
      document.getElementById('valVol').innerText = v + '%';
      document.getElementById('valPitch').innerText = p + 'x';

      videoPreview.style.filter = 'brightness(' + b + '%) contrast(' + c + '%) saturate(' + s + '%)';
      videoPreview.volume = Math.min(1, v / 100);
      videoPreview.playbackRate = parseFloat(p);
    }

    ['brightness', 'contrast', 'saturate', 'volume', 'pitch'].forEach(function (id) {
      document.getElementById(id).addEventListener('input', updateVideoFilterPreview);
    });
    // Ghi âm lồng tiếng Chế độ 1
    let vRecorder, vChunks = [];
    const voiceOverBtn = document.getElementById('voiceOverBtn');
    const voiceAudio = document.getElementById('voiceAudio');
    voiceOverBtn.addEventListener('click', async function () {
      if (vRecorder && vRecorder.state === 'recording') {
        vRecorder.stop();
        voiceOverBtn.innerText = '🎤 Bắt đầu ghi âm lồng tiếng';
        voiceOverBtn.style.background = '#e11d48';
        return;
      }
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        vChunks = [];
        const mime = getSupportedAudioType();
        vRecorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);
        vRecorder.ondataavailable = function (e) { if (e.data.size > 0) vChunks.push(e.data); };
        vRecorder.onstop = function () {
          const blob = new Blob(vChunks, { type: mime || 'audio/webm' });
          voiceAudio.src = URL.createObjectURL(blob);
          document.getElementById('voiceOverStatus').innerText = '✅ Đã lưu bản ghi âm lồng tiếng!';
          stream.getTracks().forEach(function (t) { t.stop(); });
        };
        vRecorder.start();
        voiceOverBtn.innerText = '⏹️ Dừng ghi âm lồng tiếng';
        voiceOverBtn.style.background = '#16a34a';
        document.getElementById('voiceOverStatus').innerText = '🔴 Đang thu âm...';
      } catch (err) {
        alert('Không thể truy cập Micro. Vui lòng cấp quyền Micro trên trình duyệt.');
      }
    });

    // Xuất video Chế độ 1
    document.getElementById('exportBtn').addEventListener('click', async function () {
      if (!videoPreview.src) return alert('Vui lòng chọn video trước!');
      const start = parseTime(document.getElementById('startTime').value);
      const end = parseTime(document.getElementById('endTime').value);
      if (end <= start) return alert('Thời gian kết thúc phải lớn hơn bắt đầu!');

      const btn = document.getElementById('exportBtn');
      btn.disabled = true;
      statusText.innerText = '⏳ Đang kết xuất video... Vui lòng giữ nguyên màn hình!';

      processCanvas.width = videoPreview.videoWidth || 1280;
      processCanvas.height = videoPreview.videoHeight || 720;
      const ctx = processCanvas.getContext('2d');

      const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const dest = audioCtx.createMediaStreamDestination();
      const vSrc = audioCtx.createMediaElementSource(videoPreview);
      const vGain = audioCtx.createGain();
      vGain.gain.value = document.getElementById('volume').value / 100;
      vSrc.connect(vGain); vGain.connect(dest); vGain.connect(audioCtx.destination);

      if (voiceAudio.src) {
        const voSrc = audioCtx.createMediaElementSource(voiceAudio);
        voSrc.connect(dest); voSrc.connect(audioCtx.destination);
      }

      const canvasStream = processCanvas.captureStream(30);
      const combined = new MediaStream([...canvasStream.getVideoTracks(), ...dest.stream.getAudioTracks()]);
      const mime = getSupportedVideoType();
      const recorder = mime ? new MediaRecorder(combined, { mimeType: mime }) : new MediaRecorder(combined);
      const chunks = [];

      recorder.ondataavailable = function (e) { if (e.data.size > 0) chunks.push(e.data); };
      recorder.onstop = function () {
        const blob = new Blob(chunks, { type: mime || 'video/webm' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'CutZen_Video_' + Date.now() + '.' + (mime.includes('mp4') ? 'mp4' : 'webm');
        a.click();
        statusText.innerText = '🎉 Xuất video hoàn tất! Đã lưu vào máy.';
        btn.disabled = false;
      };

      videoPreview.currentTime = start;
      await new Promise(function (r) { videoPreview.onseeked = r; });

      recorder.start();
      videoPreview.play();
      if (voiceAudio.src) { voiceAudio.currentTime = 0; voiceAudio.play(); }

      function renderFrame() {
        if (videoPreview.currentTime >= end || videoPreview.paused || videoPreview.ended) {
          videoPreview.pause();
          if (voiceAudio.src) voiceAudio.pause();
          if (recorder.state === 'recording') recorder.stop();
          return;
        }
        const b = document.getElementById('brightness').value;
        const c = document.getElementById('contrast').value;
        const s = document.getElementById('saturate').value;
        ctx.filter = 'brightness(' + b + '%) contrast(' + c + '%) saturate(' + s + '%)';
        ctx.drawImage(videoPreview, 0, 0, processCanvas.width, processCanvas.height);
        const pct = Math.min(100, Math.round(((videoPreview.currentTime - start) / (end - start)) * 100));
        statusText.innerText = '⏳ Đang xử lý: ' + pct + '%';
        requestAnimationFrame(renderFrame);
      }
      renderFrame();
    });
    // === CHẾ ĐỘ 2: GHÉP ẢNH ĐỘNG + NHẠC + NHÂN VẬT ===
    let loadedImages = [];
    let overlayImg = null;
    const photoCanvas = document.getElementById('photoCanvas');
    const photoCtx = photoCanvas.getContext('2d');

    document.getElementById('imageFilesInput').addEventListener('change', async function (e) {
      const files = Array.from(e.target.files);
      if (!files.length) return;
      loadedImages = [];
      const thumbList = document.getElementById('thumbList');
      thumbList.innerHTML = '';

      for (const f of files) {
        const url = URL.createObjectURL(f);
        const img = new Image();
        await new Promise(function (r) { img.onload = r; img.src = url; });
        loadedImages.push(img);
        const thumb = document.createElement('img');
        thumb.src = url;
        thumbList.appendChild(thumb);
      }
      document.getElementById('imgCountText').innerText = '✅ Đã tải ' + loadedImages.length + ' ảnh cảnh nền';
      document.getElementById('photoStatus').innerText = 'Xem trước khung hình đầu tiên bên trên';
      refreshPhotoPreview();
    });

    document.getElementById('musicFileInput').addEventListener('change', function (e) {
      const f = e.target.files.item(0);
      if (!f) return;
      document.getElementById('bgMusicPlayer').src = URL.createObjectURL(f);
      document.getElementById('musicNameText').innerText = '🎵 Nhạc nền: ' + f.name;
    });

    document.getElementById('overlayInput').addEventListener('change', function (e) {
      const f = e.target.files.item(0);
      if (!f) return;
      const img = new Image();
      img.onload = function () {
        overlayImg = img;
        document.getElementById('overlayNameText').innerText = '✅ Nhân vật: ' + f.name;
        refreshPhotoPreview();
      };
      img.src = URL.createObjectURL(f);
    });

    // Ghi âm lồng tiếng Chế độ 2
    let pRecorder, pChunks = [];
    const photoVoiceBtn = document.getElementById('photoVoiceBtn');
    const photoVoicePlayer = document.getElementById('photoVoicePlayer');
    photoVoiceBtn.addEventListener('click', async function () {
      if (pRecorder && pRecorder.state === 'recording') {
        pRecorder.stop();
        photoVoiceBtn.innerText = '🎤 Ghi âm lồng tiếng trực tiếp (Micro)';
        photoVoiceBtn.style.background = '#e11d48';
        return;
      }
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        pChunks = [];
        const mime = getSupportedAudioType();
        pRecorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);
        pRecorder.ondataavailable = function (e) { if (e.data.size > 0) pChunks.push(e.data); };
        pRecorder.onstop = function () {
          const blob = new Blob(pChunks, { type: mime || 'audio/webm' });
          photoVoicePlayer.src = URL.createObjectURL(blob);
          document.getElementById('photoVoiceStatus').innerText = '✅ Đã lưu bản ghi âm lồng tiếng!';
          stream.getTracks().forEach(function (t) { t.stop(); });
        };
        pRecorder.start();
        photoVoiceBtn.innerText = '⏹️ Dừng ghi âm';
        photoVoiceBtn.style.background = '#16a34a';
        document.getElementById('photoVoiceStatus').innerText = '🔴 Đang thu âm...';
      } catch (err) {
        alert('Không thể truy cập Micro. Vui lòng cấp quyền Micro.');
      }
    });

    function updatePhotoCanvasSize() {
      const parts = document.getElementById('aspectRatio').value.split('x').map(Number);
      photoCanvas.width = parts.at(0);
      photoCanvas.height = parts.at(1);
      refreshPhotoPreview();
    }

    function getToneFilterString() {
      const tone = document.getElementById('colorTone').value;
      const contrast = document.getElementById('photoContrast').value;
      let f = 'contrast(' + contrast + '%) ';
      if (tone === 'vivid') f += 'saturate(150%) brightness(105%)';
      else if (tone === 'bw') f += 'grayscale(100%)';
      else if (tone === 'sepia') f += 'sepia(85%)';
      else if (tone === 'cool') f += 'hue-rotate(180deg) saturate(85%)';
      else if (tone === 'warm') f += 'sepia(30%) saturate(130%)';
      return f;
    }

    function drawPhotoFrame(img, scale) {
      if (scale === undefined) scale = 1.0;
      const cw = photoCanvas.width, ch = photoCanvas.height;
      photoCtx.fillStyle = '#000';
      photoCtx.fillRect(0, 0, cw, ch);

      if (img) {
        photoCtx.save();
        photoCtx.filter = getToneFilterString();
        const ratio = Math.max(cw / img.width, ch / img.height) * scale;
        const dw = img.width * ratio, dh = img.height * ratio;
        photoCtx.drawImage(img, (cw - dw) / 2, (ch - dh) / 2, dw, dh);
        photoCtx.restore();
      }

      if (overlayImg) {
        const pct = document.getElementById('overlayScale').value / 100;
        const pos = document.getElementById('overlayPos').value;
        const oh = ch * pct;
        const ow = overlayImg.width * (oh / overlayImg.height);
        let ox = (cw - ow) / 2;
        if (pos === 'left') ox = cw * 0.05;
        if (pos === 'right') ox = cw - ow - cw * 0.05;
        const oy = ch - oh;
        photoCtx.drawImage(overlayImg, ox, oy, ow, oh);
      }
    }

    function refreshPhotoPreview() {
      drawPhotoFrame(loadedImages.at(0) || null, 1.0);
    }

    // Xuất video Chế độ 2
    document.getElementById('exportPhotoBtn').addEventListener('click', async function () {
      if (!loadedImages.length) return alert('Vui lòng chọn ít nhất 1 ảnh cảnh nền!');
      const btn = document.getElementById('exportPhotoBtn');
      const pStatus = document.getElementById('photoStatus');
      btn.disabled = true;

      const secPerImg = parseInt(document.getElementById('secPerImg').value, 10);
      const motion = document.getElementById('motionEffect').value;
      const totalDuration = loadedImages.length * secPerImg;

      const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const dest = audioCtx.createMediaStreamDestination();
      const bgMusic = document.getElementById('bgMusicPlayer');

      if (bgMusic.src) {
        const mSrc = audioCtx.createMediaElementSource(bgMusic);
        mSrc.connect(dest); mSrc.connect(audioCtx.destination);
        bgMusic.currentTime = 0; bgMusic.loop = true; bgMusic.play();
      }
      if (photoVoicePlayer.src) {
        const vSrc = audioCtx.createMediaElementSource(photoVoicePlayer);
        vSrc.connect(dest); vSrc.connect(audioCtx.destination);
        photoVoicePlayer.currentTime = 0; photoVoicePlayer.play();
      }

      const stream = new MediaStream([...photoCanvas.captureStream(30).getVideoTracks(), ...dest.stream.getAudioTracks()]);
      const mime = getSupportedVideoType();
      const recorder = mime ? new MediaRecorder(stream, { mimeType: mime }) : new MediaRecorder(stream);
      const chunks = [];

      recorder.ondataavailable = function (e) { if (e.data.size > 0) chunks.push(e.data); };
      recorder.onstop = function () {
        if (bgMusic.src) bgMusic.pause();
        if (photoVoicePlayer.src) photoVoicePlayer.pause();
        const blob = new Blob(chunks, { type: mime || 'video/webm' });
        const a = document.createElement('a');
        a.href = URL.createObjectURL(blob);
        a.download = 'CutZen_Slide_' + Date.now() + '.' + (mime.includes('mp4') ? 'mp4' : 'webm');
        a.click();
        pStatus.innerText = '🎉 Đã tạo & tải video xuống thành công!';
        btn.disabled = false;
      };

      recorder.start();
      const startTime = performance.now();

      function animateSlides(now) {
        const elapsed = (now - startTime) / 1000;
        if (elapsed >= totalDuration) {
          if (recorder.state === 'recording') recorder.stop();
          return;
        }
        const idx = Math.min(loadedImages.length - 1, Math.floor(elapsed / secPerImg));
        const progress = (elapsed % secPerImg) / secPerImg;
        let scale = 1.0;
        if (motion === 'zoomIn') scale = 1.0 + progress * 0.15;
        if (motion === 'zoomOut') scale = 1.15 - progress * 0.15;

        drawPhotoFrame(loadedImages.at(idx), scale);
        pStatus.innerText = '⏳ Đang tạo video: ' + Math.round((elapsed / totalDuration) * 100) + '%';
        requestAnimationFrame(animateSlides);
      }
      requestAnimationFrame(animateSlides);
    });
  </script>
</body>
</html>
