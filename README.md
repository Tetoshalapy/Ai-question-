<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI in Nursing - Comprehensive Question Bank</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #0284c7;
            --primary-hover: #0369a1;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #1e293b;
            --text-muted: #64748b;
            --border-color: #e2e8f0;
            --success: #22c55e;
            --error: #ef4444;
            --hint-bg: #f0fdf4;
            --hint-border: #bbf7d0;
            --hint-text: #166534;
            --sidebar-width: 280px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            min-height: 100vh;
        }

        /* Sidebar Styling */
        .sidebar {
            width: var(--sidebar-width);
            background-color: #0f172a;
            color: #ffffff;
            position: fixed;
            top: 0;
            bottom: 0;
            left: 0;
            padding: 2rem 1rem;
            overflow-y: auto;
            z-index: 100;
        }

        .sidebar h2 {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            color: #38bdf8;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-group {
            margin-bottom: 1.5rem;
        }

        .nav-group-title {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #94a3b8;
            margin-bottom: 0.5rem;
            padding-left: 0.5rem;
        }

        .sidebar ul {
            list-style: none;
        }

        .sidebar ul li a {
            display: flex;
            align-items: center;
            padding: 0.75rem 1rem;
            color: #cbd5e1;
            text-decoration: none;
            border-radius: 0.375rem;
            font-size: 0.9rem;
            transition: all 0.2s ease;
            margin-bottom: 0.25rem;
        }

        .sidebar ul li a:hover, .sidebar ul li a.active {
            background-color: #1e293b;
            color: #38bdf8;
        }

        /* Main Content Container */
        .main-content {
            margin-left: var(--sidebar-width);
            flex-grow: 1;
            padding: 2rem 3rem;
            max-width: 1200px;
        }

        header {
            margin-bottom: 3rem;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 1.5rem;
        }

        header h1 {
            font-size: 2.25rem;
            font-weight: 700;
            color: #0f172a;
            margin-bottom: 0.5rem;
        }

        header p {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        .section-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #0f172a;
            margin: 3rem 0 1.5rem 0;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--primary-color);
            scroll-margin-top: 2rem;
        }

        /* Question Cards Layout */
        .question-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 0.75rem;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            transition: transform 0.2s, box-shadow 0.2s;
            scroll-margin-top: 2rem;
        }

        .question-card:hover {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        .question-num {
            font-size: 0.85rem;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--primary-color);
            margin-bottom: 0.5rem;
            display: inline-block;
        }

        .question-text {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            line-height: 1.5;
        }

        /* Options Form Elements */
        .options-list {
            list-style: none;
            margin-bottom: 1.5rem;
        }

        .option-item {
            display: flex;
            align-items: flex-start;
            padding: 0.85rem 1rem;
            border: 1px solid var(--border-color);
            border-radius: 0.5rem;
            margin-bottom: 0.75rem;
            cursor: pointer;
            transition: background-color 0.2s, border-color 0.2s;
        }

        .option-item:hover {
            background-color: #f8fafc;
            border-color: #cbd5e1;
        }

        .option-item input[type="radio"] {
            margin-top: 0.25rem;
            margin-right: 1rem;
            accent-color: var(--primary-color);
            transform: scale(1.1);
        }

        /* Interactive Action Buttons */
        .actions {
            display: flex;
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .btn {
            font-family: inherit;
            font-size: 0.875rem;
            font-weight: 500;
            padding: 0.625rem 1.25rem;
            border-radius: 0.375rem;
            cursor: pointer;
            transition: all 0.2s;
            border: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-hint {
            background-color: #f1f5f9;
            color: #475569;
        }

        .btn-hint:hover {
            background-color: #e2e8f0;
        }

        .btn-answer {
            background-color: var(--primary-color);
            color: white;
        }

        .btn-answer:hover {
            background-color: var(--primary-hover);
        }

        /* Feedback Alerts Panels */
        .feedback-panel {
            padding: 1rem;
            border-radius: 0.5rem;
            margin-top: 1rem;
            display: none;
            font-size: 0.95rem;
            line-height: 1.5;
        }

        .hint-panel {
            background-color: var(--hint-bg);
            border-left: 4px solid var(--hint-border);
            color: var(--hint-text);
        }

        .answer-panel {
            background-color: #f0fdfa;
            border-left: 4px solid #99f6e4;
            color: #115e59;
        }

        .answer-panel.correct-flash {
            background-color: #f0fdf4;
            border-left: 4px solid #bbf7d0;
            color: #166534;
        }

        .answer-panel.incorrect-flash {
            background-color: #fef2f2;
            border-left: 4px solid #fecaca;
            color: #991b1b;
        }

        /* Score Tracker Utility Widget */
        .score-tracker {
            background-color: #e0f2fe;
            border: 1px solid #bae6fd;
            padding: 1rem;
            border-radius: 0.5rem;
            margin-bottom: 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            color: #0369a1;
        }

        .score-tracker button {
            background-color: #0284c7;
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 0.25rem;
            cursor: pointer;
            font-size: 0.85rem;
        }

        .score-tracker button:hover {
            background-color: #0369a1;
        }

        @media (max-width: 992px) {
            .sidebar {
                display: none;
            }
            .main-content {
                margin-left: 0;
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>

    <nav class="sidebar">
        <h2><i class="fa-solid fa-user-nurse"></i> AI in Nursing</h2>
        <div class="nav-group">
            <div class="nav-group-title">Question Bank Modules</div>
            <ul>
                <li><a href="#section-a" class="active"><i class="fa-solid fa-layer-group"></i> Section A (Q1-Q25)</a></li>
                <li><a href="#section-b"><i class="fa-solid fa-graduation-cap"></i> Section B (Q26-Q50)</a></li>
                <li><a href="#section-c"><i class="fa-solid fa-scale-balanced"></i> Section C (Q51-Q75)</a></li>
                <li><a href="#section-d"><i class="fa-solid fa-laptop-medical"></i> Section D (Q76-Q100)</a></li>
                <li><a href="#section-tf"><i class="fa-solid fa-circle-check"></i> True / False Section</a></li>
            </ul>
        </div>
    </nav>

    <main class="main-content">
        <header>
            <h1>Artificial Intelligence in Nursing</h1>
            <p>Comprehensive Interactive Question Bank for Clinical Practice, Informatics, & Education</p>
        </header>

        <section id="section-a">
            <h2 class="section-title">Section A: Foundational Concepts and Subfields (Questions 1-25)</h2>
            <div class="score-tracker" id="tracker-a">
                <span>Section A Progress Tracker</span>
                <button onclick="resetSection('section-a')">Reset Module Data</button>
            </div>
            
            <div class="question-card" id="card-q1">
                <span class="question-num">Question 1</span>
                <div class="question-text">What is the core definition of Artificial Intelligence (AI)?</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q1" value="A"> <span>A) Software designed solely for data storage.</span></label>
                    <label class="option-item"><input type="radio" name="q1" value="B"> <span>B) Simulation of human intelligence in machines, enabling complex tasks like perception, reasoning, and decision-making autonomously.</span></label>
                    <label class="option-item"><input type="radio" name="q1" value="C"> <span>C) A set of rules explicitly programmed by developers.</span></label>
                    <label class="option-item"><input type="radio" name="q1" value="D"> <span>D) Robotics specifically designed for surgical procedures.</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q1')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q1', 'B')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q1">Hint: Focus on autonomous simulation of cognitive human processes.</div>
                <div class="feedback-panel answer-panel" id="ans-q1"></div>
            </div>

            <div class="question-card" id="card-q2">
                <span class="question-num">Question 2</span>
                <div class="question-text">Which of the following is considered a key subfield of Artificial Intelligence in healthcare?</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q2" value="A"> <span>A) Financial Auditing</span></label>
                    <label class="option-item"><input type="radio" name="q2" value="B"> <span>B) Deep Learning neural networks</span></label>
                    <label class="option-item"><input type="radio" name="q2" value="C"> <span>C) Manual Data Transcription</span></label>
                    <label class="option-item"><input type="radio" name="q2" value="D"> <span>D) Patient Transport only</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q2')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q2', 'B')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q2">Hint: Look for the biological inspiration involving nested computation.</div>
                <div class="feedback-panel answer-panel" id="ans-q2"></div>
            </div>

            <div class="question-card" id="card-q3">
                <span class="question-num">Question 3</span>
                <div class="question-text">What specialized algorithms learn from data patterns without explicit programming, improving performance through experience?</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q3" value="A"> <span>A) Deep Learning</span></label>
                    <label class="option-item"><input type="radio" name="q3" value="B"> <span>B) Expert Systems</span></label>
                    <label class="option-item"><input type="radio" name="q3" value="C"> <span>C) Machine Learning</span></label>
                    <label class="option-item"><input type="radio" name="q3" value="D"> <span>D) Robotics</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q3')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q3', 'C')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q3">Hint: The umbrella mathematical concept describing computers altering operation based on experience logs.</div>
                <div class="feedback-panel answer-panel" id="ans-q3"></div>
            </div>

            <div class="question-card" id="card-q4">
                <span class="question-num">Question 4</span>
                <div class="question-text">Deep Learning is best characterized by:</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q4" value="A"> <span>A) Algorithms that rely only on explicit programming rules.</span></label>
                    <label class="option-item"><input type="radio" name="q4" value="B"> <span>B) Simple networks with a single computational layer.</span></label>
                    <label class="option-item"><input type="radio" name="q4" value="C"> <span>C) Advanced neural networks with multiple layers that model complex relationships in data.</span></label>
                    <label class="option-item"><input type="radio" name="q4" value="D"> <span>D) The broad concept encompassing human cognitive functions in machines.</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q4')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q4', 'C')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q4">Hint: The word "Deep" explicitly references the multi-layered depth of algorithmic nodes.</div>
                <div class="feedback-panel answer-panel" id="ans-q4"></div>
            </div>

            <div class="question-card" id="card-q5">
                <span class="question-num">Question 5</span>
                <div class="question-text">What AI subfield is primarily responsible for extracting meaningful information from clinical notes and electronic health records?</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q5" value="A"> <span>A) Predictive Analytics</span></label>
                    <label class="option-item"><input type="radio" name="q5" value="B"> <span>B) Medical Imaging Analysis</span></label>
                    <label class="option-item"><input type="radio" name="q5" value="C"> <span>C) Natural Language Processing (NLP)</span></label>
                    <label class="option-item"><input type="radio" name="q5" value="D"> <span>D) Healthcare Robotics</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q5')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q5', 'C')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q5">Hint: Clinical notes consist of human spoken/written speech patterns.</div>
                <div class="feedback-panel answer-panel" id="ans-q5"></div>
            </div>

            <div class="question-card" id="card-q6">
                <span class="question-num">Question 6</span>
                <div class="question-text">Which era of AI evolution in healthcare was defined by the emergence of rule-based expert systems for medical diagnosis?</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q6" value="A"> <span>A) 2000s-10s: Digital Integration</span></label>
                    <label class="option-item"><input type="radio" name="q6" value="B"> <span>B) 2020s: Generative AI Era</span></label>
                    <label class="option-item"><input type="radio" name="q6" value="C"> <span>C) 1980s-90s: Data Revolution</span></label>
                    <label class="option-item"><input type="radio" name="q6" value="D"> <span>D) 1960s-70s: Early Foundations</span></label>
                </ul>
                <div class="actions">
                    <button class="btn btn-hint" onclick="toggleHint('q6')"><i class="fa-regular fa-lightbulb"></i> Show Hint</button>
                    <button class="btn btn-answer" onclick="checkAnswer('q6', 'D')"><i class="fa-regular fa-circle-check"></i> Check Answer</button>
                </div>
                <div class="feedback-panel hint-panel" id="hint-q6">Hint: Think back to the inception milestones of modern medical data architecture before computing exploded commercially.</div>
                <div class="feedback-panel answer-panel" id="ans-q6"></div>
            </div>

            <div class="question-card" id="card-q7">
                <span class="question-num">Question 7</span>
                <div class="question-text">The 2020s era of AI in healthcare is characterized by the transformation of modern healthcare delivery through:</div>
                <ul class="options-list">
                    <label class="option-item"><input type="radio" name="q7" value="A"> <span>A) Rule-based expert systems.</span></label>
                    <label class="option-item"><input type="radio" name="q7" value="B"> <span>B) Exclusive reliance on magnetic resonance imaging (MRI).</span></label>
                    <label class="option-item"><input type="radio" nam
