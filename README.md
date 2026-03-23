# AUTO ASSIGNMENT GRADER
THIS IS AN APP FOR ASSISTANCE IN LANGUAGE LEARNING
import os
import google.generativeai as genai
from flask import Flask, request, jsonify, render_template
from werkzeug.utils import secure_filename

# --- CONFIGURATION ---
app = Flask(__name__)
# IMPORTANT: Replace with your actual Gemini API Key from Google AI Studio
API_KEY = "YOUR_GEMINI_API_KEY_HERE"
genai.configure(api_key=API_KEY)

# Settings for file uploads
UPLOAD_FOLDER = 'uploads'
MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # Max 16 MB upload size
ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'pdf'}

app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

# Set up the AI model (Gemini 1.5 Pro is great for complex reasoning and documents)
model = genai.GenerativeModel('gemini-1.5-pro')

def allowed_file(filename):
    """Check if the uploaded file has an allowed extension."""
    return '.' in filename and filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

def grade_assignment_with_ai(file_path, mime_type):
    """Uploads the file to Gemini and asks it to grade it."""
    try:
        # 1. Upload the file to Gemini's secure temporary storage
        uploaded_file = genai.upload_file(path=file_path, mime_type=mime_type)
        
        # 2. Define the prompt (the instructions for the AI)
        prompt = """
        You are an expert, strict, but fair teacher. Review the attached assignment.
        1. Identify the subject and the main questions being answered.
        2. Point out any errors, mistakes, or areas of improvement.
        3. Provide constructive feedback.
        4. Give an estimated score out of 100 based on accuracy and clarity.
        Format your response clearly using markdown with headings and bullet points.
        """
        
        # 3. Generate the response
        response = model.generate_content([uploaded_file, prompt])
        
        # 4. Clean up the file from Google's servers
        genai.delete_file(uploaded_file.name)
        
        return response.text
    except Exception as e:
        return f"An error occurred during AI processing: {str(e)}"

# --- ROUTES ---

@app.route('/')
def index():
    """Serves the main frontend webpage."""
    return render_template('index.html')

@app.route('/upload', methods=['POST'])
def upload_file():
    """Handles the file upload and triggers the AI grading."""
    # Check if the post request has the file part
    if 'assignment' not in request.files:
        return jsonify({"error": "No file part found in the request."}), 400
        
    file = request.files['assignment']
    
    # If user does not select file, browser submits an empty part without filename
    if file.filename == '':
        return jsonify({"error": "No selected file."}), 400
        
    if file and allowed_file(file.filename):
        filename = secure_filename(file.filename)
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
        
        # Save the file temporarily
        file.save(filepath)
        
        # Determine mime type
        ext = filename.rsplit('.', 1)[1].lower()
        mime_type = 'application/pdf' if ext == 'pdf' else f'image/{ext}'
        
        # Grade it!
        ai_feedback = grade_assignment_with_ai(filepath, mime_type)
        
        # Clean up local file to save space
        if os.path.exists(filepath):
            os.remove(filepath)
            
        return jsonify({"success": True, "feedback": ai_feedback})
        
    return jsonify({"error": "Invalid file type. Please upload a PDF, JPG, or PNG."}), 400

if __name__ == '__main__':
    # Run the server
    print("Starting AI Grader Server...")
    print("Ensure you have set your API key in app.py!")
    app.run(debug=True, port=5000)

    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Auto-Grader</title>
    <style>
        /* --- CSS STYLING --- */
        :root {
            --bg-color: #f0f4f8;
            --container-bg: #ffffff;
            --primary: #4A90E2;
            --primary-hover: #357ABD;
            --text-main: #333333;
            --text-muted: #666666;
            --border: #e1e8ed;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 40px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .container {
            background-color: var(--container-bg);
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            width: 100%;
            max-width: 700px;
        }

        h1 {
            text-align: center;
            color: var(--primary);
            margin-bottom: 10px;
        }

        p.subtitle {
            text-align: center;
            color: var(--text-muted);
            margin-bottom: 30px;
        }

        .upload-zone {
            border: 2px dashed var(--primary);
            border-radius: 12px;
            padding: 50px 20px;
            text-align: center;
            cursor: pointer;
            transition: background-color 0.3s ease;
            background-color: #f8fbff;
        }

        .upload-zone:hover, .upload-zone.dragover {
            background-color: #e6f0fa;
        }

        .upload-zone p {
            font-size: 1.1em;
            margin-bottom: 15px;
        }

        input[type="file"] {
            display: none;
        }

        .btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 1em;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .btn:hover {
            background-color: var(--primary-hover);
        }

        /* Loading Spinner */
        .loader-container {
            display: none;
            flex-direction: column;
            align-items: center;
            margin-top: 30px;
        }

        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid var(--primary);
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Results Area */
        #results-container {
            display: none;
            margin-top: 30px;
            padding-top: 30px;
            border-top: 1px solid var(--border);
        }

        .results-box {
            background-color: #f8f9fa;
            border-radius: 8px;
            padding: 20px;
            line-height: 1.6;
            white-space: pre-wrap; /* Keeps markdown formatting intact */
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>AI Assignment Evaluator</h1>
        <p class="subtitle">Upload your scanned homework, image, or PDF for instant AI feedback.</p>

        <div class="upload-zone" id="drop-zone">
            <p>Drag & Drop your assignment here</p>
            <p style="font-size: 0.9em; color: var(--text-muted);">or</p>
            <button class="btn" onclick="document.getElementById('file-input').click()">Browse Files</button>
            <input type="file" id="file-input" accept=".pdf, .png, .jpg, .jpeg">
            <p id="file-name" style="margin-top: 15px; font-weight: bold; color: var(--primary);"></p>
        </div>

        <div class="loader-container" id="loader">
            <div class="loader"></div>
            <p style="margin-top: 15px; font-weight: bold;">The AI is analyzing your work... please wait.</p>
        </div>

        <div id="results-container">
            <h2>Evaluation Results</h2>
            <div class="results-box" id="ai-feedback"></div>
        </div>
    </div>

    <script>
        const dropZone = document.getElementById('drop-zone');
        const fileInput = document.getElementById('file-input');
        const fileNameDisplay = document.getElementById('file-name');
        const loader = document.getElementById('loader');
        const resultsContainer = document.getElementById('results-container');
        const feedbackDisplay = document.getElementById('ai-feedback');

        // Handle Drag & Drop visually
        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            dropZone.addEventListener(eventName, preventDefaults, false);
        });

        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }

        ['dragenter', 'dragover'].forEach(eventName => {
            dropZone.addEventListener(eventName, () => dropZone.classList.add('dragover'), false);
        });

        ['dragleave', 'drop'].forEach(eventName => {
            dropZone.addEventListener(eventName, () => dropZone.classList.remove('dragover'), false);
        });

        // Handle file drop
        dropZone.addEventListener('drop', handleDrop, false);

        function handleDrop(e) {
            const dt = e.dataTransfer;
            const files = dt.files;
            handleFiles(files);
        }

        // Handle file browse
        fileInput.addEventListener('change', function() {
            handleFiles(this.files);
        });

        function handleFiles(files) {
            if (files.length > 0) {
                const file = files[0];
                fileNameDisplay.textContent = `Selected: ${file.name}`;
                uploadAndGrade(file);
            }
        }

        // Upload to Python Backend
        function uploadAndGrade(file) {
            // Hide previous results, show loader
            resultsContainer.style.display = 'none';
            loader.style.display = 'flex';
            feedbackDisplay.textContent = '';

            const formData = new FormData();
            formData.append('assignment', file);

            fetch('/upload', {
                method: 'POST',
                body: formData
            })
            .then(response => response.json())
            .then(data => {
                loader.style.display = 'none'; // Hide loader
                
                if (data.error) {
                    alert("Error: " + data.error);
                } else if (data.success) {
                    resultsContainer.style.display = 'block';
                    feedbackDisplay.textContent = data.feedback;
                }
            })
            .catch(error => {
                loader.style.display = 'none';
                alert('An error occurred while communicating with the server.');
                console.error(error);
            });
        }
    </script>
</body>
</html>
