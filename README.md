<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Direct Size Image Resizer</title>
  <style>
    :root {
      --primary: #667eea;
      --primary-dark: #5a6fd8;
      --secondary: #764ba2;
      --success: #4cd964;
      --warning: #ff9500;
      --danger: #ff3b30;
      --dark: #1a1a1a;
      --light: #f8f9fa;
      --gray: #8e8e93;
      --border-radius: 16px;
      --shadow: 0 10px 30px rgba(0,0,0,0.15);
      --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }
    
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
    }
    
    body {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }
    
    .container {
      width: 100%;
      max-width: 1000px;
      background: white;
      border-radius: var(--border-radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      animation: slideUp 0.8s ease;
    }
    
    @keyframes slideUp {
      from { 
        opacity: 0; 
        transform: translateY(40px) scale(0.95); 
      }
      to { 
        opacity: 1; 
        transform: translateY(0) scale(1); 
      }
    }
    
    header {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: white;
      padding: 30px 40px;
      text-align: center;
    }
    
    header h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
      font-weight: 800;
      text-shadow: 0 2px 10px rgba(0,0,0,0.2);
    }
    
    header p {
      font-size: 1.2rem;
      opacity: 0.95;
      font-weight: 400;
    }
    
    .app-body {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 30px;
      padding: 40px;
    }
    
    .control-panel {
      background: var(--light);
      border-radius: var(--border-radius);
      padding: 30px;
      box-shadow: var(--shadow);
    }
    
    .preview-panel {
      background: var(--light);
      border-radius: var(--border-radius);
      padding: 30px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
    }
    
    .upload-area {
      border: 3px dashed var(--primary);
      border-radius: var(--border-radius);
      padding: 50px 30px;
      text-align: center;
      cursor: pointer;
      transition: var(--transition);
      background: rgba(102, 126, 234, 0.05);
      margin-bottom: 30px;
      position: relative;
    }
    
    .upload-area:hover {
      border-color: var(--secondary);
      background: rgba(102, 126, 234, 0.1);
      transform: translateY(-2px);
    }
    
    .upload-area.active {
      border-color: var(--success);
      background: rgba(76, 217, 100, 0.1);
    }
    
    .upload-icon {
      font-size: 64px;
      margin-bottom: 20px;
      display: block;
    }
    
    .upload-area h3 {
      color: var(--dark);
      margin-bottom: 10px;
      font-size: 1.4rem;
    }
    
    .upload-area p {
      color: var(--gray);
      font-size: 1rem;
    }
    
    .file-input {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      cursor: pointer;
    }
    
    .control-section {
      margin-bottom: 30px;
    }
    
    .section-title {
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--dark);
      margin-bottom: 20px;
      padding-bottom: 10px;
      border-bottom: 2px solid rgba(0,0,0,0.1);
    }
    
    .size-input-container {
      background: white;
      border-radius: 12px;
      padding: 25px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      margin-bottom: 20px;
    }
    
    .size-input-group {
      display: flex;
      align-items: center;
      gap: 15px;
    }
    
    .size-input {
      flex: 1;
      padding: 18px 20px;
      border: 3px solid #e0e0e0;
      border-radius: 12px;
      font-size: 1.3rem;
      font-weight: 700;
      text-align: center;
      transition: var(--transition);
      background: white;
    }
    
    .size-input:focus {
      border-color: var(--primary);
      outline: none;
      box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
    }
    
    .size-unit {
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--primary);
      min-width: 60px;
    }
    
    .size-examples {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 15px;
    }
    
    .size-example {
      padding: 8px 16px;
      background: rgba(102, 126, 234, 0.1);
      border-radius: 20px;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--primary);
      cursor: pointer;
      transition: var(--transition);
    }
    
    .size-example:hover {
      background: var(--primary);
      color: white;
      transform: translateY(-2px);
    }
    
    .dimension-controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      margin-bottom: 20px;
    }
    
    .dimension-input {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    
    .dimension-input label {
      font-weight: 600;
      color: var(--dark);
      font-size: 0.9rem;
    }
    
    .dimension-input input {
      padding: 15px;
      border: 2px solid #e0e0e0;
      border-radius: 12px;
      font-size: 1.1rem;
      font-weight: 600;
      transition: var(--transition);
      background: white;
    }
    
    .dimension-input input:focus {
      border-color: var(--primary);
      outline: none;
      box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
    }
    
    .checkbox-group {
      display: flex;
      align-items: center;
      gap: 12px;
      margin: 20px 0;
      padding: 15px;
      background: white;
      border-radius: 12px;
      border: 2px solid #e0e0e0;
    }
    
    .checkbox-group input {
      width: 20px;
      height: 20px;
      accent-color: var(--primary);
    }
    
    .checkbox-group label {
      font-weight: 600;
      color: var(--dark);
      font-size: 1rem;
    }
    
    .format-options {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin: 20px 0;
    }
    
    .format-option {
      padding: 15px;
      text-align: center;
      border: 2px solid #e0e0e0;
      border-radius: 12px;
      cursor: pointer;
      transition: var(--transition);
      background: white;
      font-weight: 600;
    }
    
    .format-option:hover {
      border-color: var(--primary);
      transform: translateY(-2px);
    }
    
    .format-option.active {
      border-color: var(--primary);
      background: var(--primary);
      color: white;
    }
    
    .action-buttons {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
      margin-top: 30px;
    }
    
    .btn {
      padding: 18px 25px;
      border: none;
      border-radius: 12px;
      font-size: 1.1rem;
      font-weight: 700;
      cursor: pointer;
      transition: var(--transition);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }
    
    .btn-primary {
      background: var(--primary);
      color: white;
    }
    
    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
    }
    
    .btn-success {
      background: var(--success);
      color: white;
    }
    
    .btn-success:hover {
      background: #3ac453;
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(76, 217, 100, 0.4);
    }
    
    .preview-container {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 25px;
    }
    
    .image-comparison {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      margin-bottom: 25px;
    }
    
    .preview-box {
      background: white;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
      text-align: center;
    }
    
    .preview-box h4 {
      margin-bottom: 15px;
      color: var(--dark);
      font-weight: 700;
    }
    
    .preview-image {
      width: 100%;
      height: 200px;
      border-radius: 8px;
      background: var(--light);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      border: 2px dashed #e0e0e0;
    }
    
    .preview-image img {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
    }
    
    .file-info {
      background: white;
      border-radius: 12px;
      padding: 25px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.08);
    }
    
    .info-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
    }
    
    .info-item {
      display: flex;
      justify-content: space-between;
      padding: 12px 0;
      border-bottom: 1px solid #f0f0f0;
    }
    
    .info-label {
      font-weight: 600;
      color: var(--gray);
    }
    
    .info-value {
      font-weight: 700;
      color: var(--dark);
    }
    
    .size-result {
      margin-top: 20px;
      padding: 20px;
      background: linear-gradient(135deg, #667eea, #764ba2);
      border-radius: 12px;
      color: white;
      text-align: center;
    }
    
    .size-result .current {
      font-size: 1.8rem;
      font-weight: 800;
      margin-bottom: 5px;
    }
    
    .size-result .target {
      font-size: 1.1rem;
      opacity: 0.9;
    }
    
    .accuracy-indicator {
      margin-top: 10px;
      font-size: 0.9rem;
      padding: 8px 15px;
      border-radius: 20px;
      background: rgba(255,255,255,0.2);
      display: inline-block;
    }
    
    .hidden {
      display: none;
    }
    
    .pulse {
      animation: pulse 2s infinite;
    }
    
    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }
    
    .fade-in {
      animation: fadeIn 0.5s ease;
    }
    
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    
    .loading {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 15px;
      padding: 30px;
    }
    
    .spinner {
      width: 50px;
      height: 50px;
      border: 5px solid rgba(102, 126, 234, 0.3);
      border-top: 5px solid var(--primary);
      border-radius: 50%;
      animation: spin 1s linear infinite;
    }
    
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    
    @media (max-width: 968px) {
      .app-body {
        grid-template-columns: 1fr;
        gap: 20px;
        padding: 25px;
      }
      
      .dimension-controls {
        grid-template-columns: 1fr;
      }
      
      .image-comparison {
        grid-template-columns: 1fr;
      }
    }
    
    @media (max-width: 768px) {
      header {
        padding: 25px 20px;
      }
      
      header h1 {
        font-size: 2rem;
      }
      
      .control-panel, .preview-panel {
        padding: 20px;
      }
      
      .format-options {
        grid-template-columns: 1fr 1fr;
      }
      
      .action-buttons {
        grid-template-columns: 1fr;
      }
      
      .size-input-group {
        flex-direction: column;
      }
      
      .size-unit {
        margin-top: 10px;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Direct Size Image Resizer</h1>
      <p>Enter any file size you want - we'll resize your image to match exactly!</p>
    </header>
    
    <div class="app-body">
      <div class="control-panel">
        <div class="upload-area" id="uploadArea">
          <span class="upload-icon">📁</span>
          <h3>Drop Your Image Here</h3>
          <p>Supports JPG, PNG, WebP, GIF • Max 50MB</p>
          <input type="file" id="fileInput" class="file-input" accept="image/*">
        </div>
        
        <div class="control-section">
          <h3 class="section-title">Target File Size</h3>
          <div class="size-input-container">
            <div class="size-input-group">
              <input type="number" id="sizeInput" class="size-input" placeholder="500" min="1" step="1">
              <div class="size-unit">KB</div>
            </div>
            <div class="size-examples">
              <div class="size-example" data-size="100">100 KB</div>
              <div class="size-example" data-size="500">500 KB</div>
              <div class="size-example" data-size="1000">1 MB</div>
              <div class="size-example" data-size="2000">2 MB</div>
              <div class="size-example" data-size="5000">5 MB</div>
            </div>
          </div>
          
          <div class="checkbox-group">
            <input type="checkbox" id="autoResize" checked>
            <label for="autoResize">Resize automatically when size changes</label>
          </div>
        </div>
        
        <div class="control-section">
          <h3 class="section-title">Dimensions (Optional)</h3>
          <div class="dimension-controls">
            <div class="dimension-input">
              <label for="widthInput">Width (pixels)</label>
              <input type="number" id="widthInput" placeholder="Auto" min="1">
            </div>
            <div class="dimension-input">
              <label for="heightInput">Height (pixels)</label>
              <input type="number" id="heightInput" placeholder="Auto" min="1">
            </div>
          </div>
          
          <div class="checkbox-group">
            <input type="checkbox" id="maintainRatio" checked>
            <label for="maintainRatio">Maintain Aspect Ratio</label>
          </div>
        </div>
        
        <div class="control-section">
          <h3 class="section-title">Output Format</h3>
          <div class="format-options">
            <div class="format-option active" data-format="image/jpeg">JPEG</div>
            <div class="format-option" data-format="image/png">PNG</div>
            <div class="format-option" data-format="image/webp">WebP</div>
          </div>
        </div>
        
        <div class="action-buttons">
          <button class="btn btn-primary" id="resizeBtn">
            <span>🔄</span> Resize Image
          </button>
          <button class="btn btn-success" id="downloadBtn" disabled>
            <span>💾</span> Download
          </button>
        </div>
      </div>
      
      <div class="preview-panel">
        <div class="preview-container">
          <div class="image-comparison">
            <div class="preview-box">
              <h4>Original Image</h4>
              <div class="preview-image" id="originalPreview">
                <div>No image selected</div>
              </div>
            </div>
            <div class="preview-box">
              <h4>Resized Image</h4>
              <div class="preview-image" id="resizedPreview">
                <div>Resized preview will appear here</div>
              </div>
            </div>
          </div>
          
          <div class="file-info">
            <h3 class="section-title">File Information</h3>
            <div class="info-grid">
              <div class="info-item">
                <span class="info-label">Original Size:</span>
                <span class="info-value" id="originalSize">-</span>
              </div>
              <div class="info-item">
                <span class="info-label">New Size:</span>
                <span class="info-value" id="newSize">-</span>
              </div>
              <div class="info-item">
                <span class="info-label">Original Dimensions:</span>
                <span class="info-value" id="originalDimensions">-</span>
              </div>
              <div class="info-item">
                <span class="info-label">New Dimensions:</span>
                <span class="info-value" id="newDimensions">-</span>
              </div>
              <div class="info-item">
                <span class="info-label">Format:</span>
                <span class="info-value" id="format">-</span>
              </div>
              <div class="info-item">
                <span class="info-label">Reduction:</span>
                <span class="info-value" id="reduction">-</span>
              </div>
            </div>
            
            <div class="size-result">
              <div class="current" id="sizeComparison">-</div>
              <div class="target" id="targetInfo">Enter target size to begin</div>
              <div class="accuracy-indicator" id="accuracyIndicator">-</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', function() {
      // DOM Elements
      const fileInput = document.getElementById('fileInput');
      const uploadArea = document.getElementById('uploadArea');
      const sizeInput = document.getElementById('sizeInput');
      const sizeExamples = document.querySelectorAll('.size-example');
      const widthInput = document.getElementById('widthInput');
      const heightInput = document.getElementById('heightInput');
      const maintainRatio = document.getElementById('maintainRatio');
      const autoResize = document.getElementById('autoResize');
      const formatOptions = document.querySelectorAll('.format-option');
      const resizeBtn = document.getElementById('resizeBtn');
      const downloadBtn = document.getElementById('downloadBtn');
      const originalPreview = document.getElementById('originalPreview');
      const resizedPreview = document.getElementById('resizedPreview');
      const originalSize = document.getElementById('originalSize');
      const newSize = document.getElementById('newSize');
      const originalDimensions = document.getElementById('originalDimensions');
      const newDimensions = document.getElementById('newDimensions');
      const formatDisplay = document.getElementById('format');
      const reduction = document.getElementById('reduction');
      const sizeComparison = document.getElementById('sizeComparison');
      const targetInfo = document.getElementById('targetInfo');
      const accuracyIndicator = document.getElementById('accuracyIndicator');
      
      // State variables
      let originalImage = null;
      let resizedImageUrl = null;
      let originalFileSize = 0;
      let originalWidth = 0;
      let originalHeight = 0;
      let currentFormat = 'image/jpeg';
      let targetFileSizeKB = 500;
      
      // Event Listeners
      uploadArea.addEventListener('click', () => fileInput.click());
      uploadArea.addEventListener('dragover', handleDragOver);
      uploadArea.addEventListener('dragleave', handleDragLeave);
      uploadArea.addEventListener('drop', handleDrop);
      
      fileInput.addEventListener('change', handleFileSelect);
      
      sizeInput.addEventListener('input', function() {
        targetFileSizeKB = parseInt(this.value) || 500;
        if (autoResize.checked && originalImage) {
          resizeByFileSize();
        }
        updateTargetInfo();
      });
      
      sizeExamples.forEach(example => {
        example.addEventListener('click', function() {
          const size = parseInt(this.dataset.size);
          sizeInput.value = size;
          targetFileSizeKB = size;
          if (autoResize.checked && originalImage) {
            resizeByFileSize();
          }
          updateTargetInfo();
        });
      });
      
      widthInput.addEventListener('input', handleDimensionChange);
      heightInput.addEventListener('input', handleDimensionChange);
      
      maintainRatio.addEventListener('change', function() {
        if (this.checked && originalImage) {
          updateDimensionsWithRatio();
        }
      });
      
      autoResize.addEventListener('change', function() {
        if (this.checked && originalImage && sizeInput.value) {
          resizeByFileSize();
        }
      });
      
      formatOptions.forEach(option => {
        option.addEventListener('click', function() {
          formatOptions.forEach(opt => opt.classList.remove('active'));
          this.classList.add('active');
          currentFormat = this.dataset.format;
          if (originalImage) {
            resizeByFileSize();
          }
        });
      });
      
      resizeBtn.addEventListener('click', function() {
        if (originalImage) {
          resizeByFileSize();
        }
      });
      
      downloadBtn.addEventListener('click', function() {
        if (resizedImageUrl) {
          const format = currentFormat.split('/')[1];
          const extension = format === 'jpeg' ? 'jpg' : format;
          const a = document.createElement('a');
          a.href = resizedImageUrl;
          a.download = `resized-image-${targetFileSizeKB}kb.${extension}`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
        }
      });
      
      // Functions
      function handleDragOver(e) {
        e.preventDefault();
        uploadArea.classList.add('active');
      }
      
      function handleDragLeave(e) {
        e.preventDefault();
        uploadArea.classList.remove('active');
      }
      
      function handleDrop(e) {
        e.preventDefault();
        uploadArea.classList.remove('active');
        
        if (e.dataTransfer.files.length) {
          fileInput.files = e.dataTransfer.files;
          handleFileSelect();
        }
      }
      
      function handleFileSelect() {
        const file = fileInput.files[0];
        if (!file || !file.type.match('image.*')) {
          alert('Please select a valid image file (JPG, PNG, WebP, GIF).');
          return;
        }
        
        // Check file size (50MB limit)
        if (file.size > 50 * 1024 * 1024) {
          alert('File size must be less than 50MB.');
          return;
        }
        
        originalFileSize = file.size;
        const fileSizeKB = (file.size / 1024).toFixed(1);
        const fileSizeMB = (file.size / (1024 * 1024)).toFixed(2);
        
        originalSize.textContent = fileSizeKB > 1024 ? 
          `${fileSizeMB} MB` : `${fileSizeKB} KB`;
        
        const reader = new FileReader();
        reader.onload = function(e) {
          originalImage = new Image();
          originalImage.onload = function() {
            originalWidth = originalImage.width;
            originalHeight = originalImage.height;
            
            // Set initial dimensions
            widthInput.value = originalWidth;
            heightInput.value = originalHeight;
            
            originalDimensions.textContent = `${originalWidth} × ${originalHeight}`;
            newDimensions.textContent = `${originalWidth} × ${originalHeight}`;
            formatDisplay.textContent = file.type.split('/')[1].toUpperCase();
            
            // Display original image
            displayImage(originalImage.src, originalPreview);
            
            // Auto-resize if size is set
            if (sizeInput.value) {
              resizeByFileSize();
            }
            
            updateTargetInfo();
          };
          originalImage.src = e.target.result;
        };
        reader.readAsDataURL(file);
      }
      
      function handleDimensionChange() {
        if (!originalImage) return;
        
        if (maintainRatio.checked) {
          updateDimensionsWithRatio();
        }
      }
      
      function updateDimensionsWithRatio() {
        const width = parseInt(widthInput.value) || originalWidth;
        const height = parseInt(heightInput.value) || originalHeight;
        
        if (widthInput === document.activeElement) {
          const ratio = originalHeight / originalWidth;
          heightInput.value = Math.round(width * ratio);
        } else if (heightInput === document.activeElement) {
          const ratio = originalWidth / originalHeight;
          widthInput.value = Math.round(height * ratio);
        }
      }
      
      function resizeByFileSize() {
        if (!originalImage) return;
        
        const targetSizeBytes = targetFileSizeKB * 1024;
        
        // Calculate initial dimensions based on file size ratio
        const sizeRatio = targetSizeBytes / originalFileSize;
        let width = Math.round(originalWidth * Math.sqrt(sizeRatio));
        let height = Math.round(originalHeight * Math.sqrt(sizeRatio));
        
        // Ensure minimum dimensions
        width = Math.max(10, width);
        height = Math.max(10, height);
        
        // Update dimension inputs
        widthInput.value = width;
        heightInput.value = height;
        
        performResize(width, height, targetSizeBytes);
      }
      
      function performResize(width, height, targetSizeBytes) {
        if (!originalImage) return;
        
        const canvas = document.createElement('canvas');
        canvas.width = width;
        canvas.height = height;
        
        const ctx = canvas.getContext('2d');
        
        // Use high-quality image scaling
        ctx.imageSmoothingEnabled = true;
        ctx.imageSmoothingQuality = 'high';
        
        ctx.drawImage(originalImage, 0, 0, width, height);
        
        // Optimize for target file size with binary search
        const optimizedDataUrl = optimizeImageQuality(canvas, targetSizeBytes);
        
        resizedImageUrl = optimizedDataUrl;
        
        // Update preview and info
        displayImage(resizedImageUrl, resizedPreview);
        updateFileInfo(width, height);
        
        // Enable download button
        downloadBtn.disabled = false;
        downloadBtn.classList.add('pulse');
      }
      
      function optimizeImageQuality(canvas, targetSizeBytes) {
        let low = 0.1;
        let high = 0.95;
        let bestQuality = 0.9;
        let bestDataUrl = canvas.toDataURL(currentFormat, bestQuality);
        let bestSize = getDataUrlSize(bestDataUrl);
        let bestDifference = Math.abs(bestSize - targetSizeBytes);
        
        // Binary search for optimal quality
        for (let i = 0; i < 12; i++) {
          const quality = (low + high) / 2;
          const dataUrl = canvas.toDataURL(currentFormat, quality);
          const size = getDataUrlSize(dataUrl);
          const difference = Math.abs(size - targetSizeBytes);
          
          if (difference < bestDifference) {
            bestQuality = quality;
            bestDataUrl = dataUrl;
            bestSize = size;
            bestDifference = difference;
          }
          
          if (size > targetSizeBytes) {
            high = quality;
          } else {
            low = quality;
          }
          
          if (high - low < 0.02) break;
        }
        
        // Calculate accuracy
        const accuracy = ((1 - (bestDifference / targetSizeBytes)) * 100).toFixed(1);
        updateAccuracyIndicator(accuracy, bestDifference);
        
        return bestDataUrl;
      }
      
      function updateAccuracyIndicator(accuracy, difference) {
        const differenceKB = (difference / 1024).toFixed(1);
        
        if (accuracy >= 98) {
          accuracyIndicator.textContent = `🎯 Perfect match! (${differenceKB} KB off)`;
          accuracyIndicator.style.background = 'rgba(76, 217, 100, 0.3)';
        } else if (accuracy >= 95) {
          accuracyIndicator.textContent = `✅ Very close! (${differenceKB} KB off)`;
          accuracyIndicator.style.background = 'rgba(76, 217, 100, 0.3)';
        } else if (accuracy >= 90) {
          accuracyIndicator.textContent = `⚠️ Close enough (${differenceKB} KB off)`;
          accuracyIndicator.style.background = 'rgba(255, 149, 0, 0.3)';
        } else {
          accuracyIndicator.textContent = `📏 Some variance (${differenceKB} KB off)`;
          accuracyIndicator.style.background = 'rgba(255, 59, 48, 0.3)';
        }
      }
      
      function displayImage(src, container) {
        container.innerHTML = '';
        const img = document.createElement('img');
        img.src = src;
        img.alt = 'Preview';
        img.classList.add('fade-in');
        container.appendChild(img);
      }
      
      function updateFileInfo(width, height) {
        if (!resizedImageUrl) return;
        
        const newFileSize = getDataUrlSize(resizedImageUrl);
        const newSizeKB = (newFileSize / 1024).toFixed(1);
        const newSizeMB = (newFileSize / (1024 * 1024)).toFixed(2);
        
        newSize.textContent = newSizeKB > 1024 ? 
          `${newSizeMB} MB` : `${newSizeKB} KB`;
        
        newDimensions.textContent = `${width} × ${height}`;
        
        // Calculate reduction percentage
        const reductionPercent = ((originalFileSize - newFileSize) / originalFileSize * 100).toFixed(1);
        reduction.textContent = reductionPercent > 0 ? 
          `${reductionPercent}% smaller` : 'No reduction';
        reduction.style.color = reductionPercent > 0 ? 'var(--success)' : 'var(--gray)';
        
        // Update size comparison
        const originalSizeKB = (originalFileSize / 1024).toFixed(1);
        sizeComparison.textContent = `${newSizeKB} KB / ${originalSizeKB} KB`;
        
        updateTargetInfo();
      }
      
      function updateTargetInfo() {
        if (targetFileSizeKB) {
          targetInfo.textContent = `Target: ${targetFileSizeKB} KB`;
        } else {
          targetInfo.textContent = 'Enter target size to begin';
        }
      }
      
      function getDataUrlSize(dataUrl) {
        // Calculate size of data URL in bytes
        const head = `data:${currentFormat};base64,`;
        const base64 = dataUrl.slice(head.length);
        const bytes = atob(base64).length;
        return bytes;
      }
      
      // Initialize
      sizeInput.value = targetFileSizeKB;
      updateTargetInfo();
    });
  </script>
</body>
</html>
