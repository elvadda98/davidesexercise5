<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Business & Everyday Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 150px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Business & Everyday Terms</h1>
            <p>Test your knowledge of these English terms!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>rip off</h3>
                    <p><strong>Definition:</strong> To charge too much money; to cheat someone financially.</p>
                    <p><strong>Usage:</strong> Informal term for overcharging or unfair pricing.</p>
                    <p class="example"><strong>Example:</strong> "They tried to rip me off by charging $50 for a simple repair."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>rare</h3>
                    <p><strong>Definition:</strong> Not common or frequent; very unusual.</p>
                    <p><strong>Usage:</strong> Describes something that doesn't happen often or is scarce.</p>
                    <p class="example"><strong>Example:</strong> "It's rare to see snow in this part of the country."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>elderly</h3>
                    <p><strong>Definition:</strong> Old or aging; used to describe older people.</p>
                    <p><strong>Usage:</strong> Polite term for senior citizens or older adults.</p>
                    <p class="example"><strong>Example:</strong> "The elderly couple walked slowly through the park."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>improve</h3>
                    <p><strong>Definition:</strong> To make or become better.</p>
                    <p><strong>Usage:</strong> Used for making enhancements in quality, skill, or condition.</p>
                    <p class="example"><strong>Example:</strong> "I need to improve my Spanish before traveling to Mexico."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>furthermore</h3>
                    <p><strong>Definition:</strong> In addition; besides; used to add more information.</p>
                    <p><strong>Usage:</strong> Formal transition word in writing and speaking.</p>
                    <p class="example"><strong>Example:</strong> "The project is behind schedule. Furthermore, we're over budget."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>suburb</h3>
                    <p><strong>Definition:</strong> A residential area on the outskirts of a city.</p>
                    <p><strong>Usage:</strong> Describes neighborhoods outside urban centers.</p>
                    <p class="example"><strong>Example:</strong> "They moved to the suburbs to have more space for their family."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>thought</h3>
                    <p><strong>Definition:</strong> An idea or opinion produced by thinking.</p>
                    <p><strong>Usage:</strong> Can refer to the process of thinking or specific ideas.</p>
                    <p class="example"><strong>Example:</strong> "I just had a thought about how to solve this problem."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>moan</h3>
                    <p><strong>Definition:</strong> To complain or grumble; to make a low sound of pain.</p>
                    <p><strong>Usage:</strong> Expressing dissatisfaction or physical discomfort.</p>
                    <p class="example"><strong>Example:</strong> "He always moans about having to work on weekends."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>revenue</h3>
                    <p><strong>Definition:</strong> Income generated from business activities.</p>
                    <p><strong>Usage:</strong> Business term for money coming into a company.</p>
                    <p class="example"><strong>Example:</strong> "The company's revenue increased by 15% this quarter."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>driver</h3>
                    <p><strong>Definition:</strong> A person who operates a vehicle; a factor that causes something.</p>
                    <p><strong>Usage:</strong> Can refer to literal driving or metaphorical causes.</p>
                    <p class="example"><strong>Example:</strong> "Technology is a key driver of economic growth."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>supply and demand</h3>
                    <p><strong>Definition:</strong> Economic principle describing how prices are determined.</p>
                    <p><strong>Usage:</strong> Fundamental concept in economics and business.</p>
                    <p class="example"><strong>Example:</strong> "The price of oil fluctuates based on supply and demand."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">rip off</span>
                    <span class="word-option">rare</span>
                    <span class="word-option">elderly</span>
                    <span class="word-option">improve</span>
                    <span class="word-option">furthermore</span>
                    <span class="word-option">suburb</span>
                    <span class="word-option">thought</span>
                    <span class="word-option">moan</span>
                    <span class="word-option">revenue</span>
                    <span class="word-option">driver</span>
                    <span class="word-option">supply and demand</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="rip off" onclick="selectMatch(this)">rip off</div>
                    <div class="match-item" data-word="rare" onclick="selectMatch(this)">rare</div>
                    <div class="match-item" data-word="elderly" onclick="selectMatch(this)">elderly</div>
                    <div class="match-item" data-word="improve" onclick="selectMatch(this)">improve</div>
                    <div class="match-item" data-word="furthermore" onclick="selectMatch(this)">furthermore</div>
                    <div class="match-item" data-word="suburb" onclick="selectMatch(this)">suburb</div>
                    <div class="match-item" data-word="thought" onclick="selectMatch(this)">thought</div>
                    <div class="match-item" data-word="moan" onclick="selectMatch(this)">moan</div>
                    <div class="match-item" data-word="revenue" onclick="selectMatch(this)">revenue</div>
                    <div class="match-item" data-word="driver" onclick="selectMatch(this)">driver</div>
                    <div class="match-item" data-word="supply and demand" onclick="selectMatch(this)">supply and demand</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "rip off" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To help someone financially</div>
                    <div class="option" onclick="selectOption(this, true)">To charge too much money; to cheat</div>
                    <div class="option" onclick="selectOption(this, false)">To tear paper</div>
                    <div class="option" onclick="selectOption(this, false)">To drive quickly</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: What does "rare" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Very common</div>
                    <div class="option" onclick="selectOption(this, true)">Not common; very unusual</div>
                    <div class="option" onclick="selectOption(this, false)">Completely normal</div>
                    <div class="option" onclick="selectOption(this, false)">Always available</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: Who are the "elderly"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Young children</div>
                    <div class="option" onclick="selectOption(this, true)">Older people; senior citizens</div>
                    <div class="option" onclick="selectOption(this, false)">Teenagers</div>
                    <div class="option" onclick="selectOption(this, false)">Middle-aged adults</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: What does "improve" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To make worse</div>
                    <div class="option" onclick="selectOption(this, true)">To make or become better</div>
                    <div class="option" onclick="selectOption(this, false)">To stay the same</div>
                    <div class="option" onclick="selectOption(this, false)">To destroy completely</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What does "furthermore" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">However</div>
                    <div class="option" onclick="selectOption(this, true)">In addition; besides</div>
                    <div class="option" onclick="selectOption(this, false)">Therefore</div>
                    <div class="option" onclick="selectOption(this, false)">Nevertheless</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: What is a "suburb"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">The center of a city</div>
                    <div class="option" onclick="selectOption(this, true)">A residential area on city outskirts</div>
                    <div class="option" onclick="selectOption(this, false)">A rural village</div>
                    <div class="option" onclick="selectOption(this, false)">A shopping district</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: What is a "thought"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A physical object</div>
                    <div class="option" onclick="selectOption(this, true)">An idea produced by thinking</div>
                    <div class="option" onclick="selectOption(this, false)">A type of food</div>
                    <div class="option" onclick="selectOption(this, false)">A mathematical formula</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: What does "moan" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To praise enthusiastically</div>
                    <div class="option" onclick="selectOption(this, true)">To complain or grumble</div>
                    <div class="option" onclick="selectOption(this, false)">To sing happily</div>
                    <div class="option" onclick="selectOption(this, false)">To work efficiently</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: What is "revenue"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Business expenses</div>
                    <div class="option" onclick="selectOption(this, true)">Income generated from business</div>
                    <div class="option" onclick="selectOption(this, false)">Employee salaries</div>
                    <div class="option" onclick="selectOption(this, false)">Tax payments</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: What is a "driver"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Only a person operating a vehicle</div>
                    <div class="option" onclick="selectOption(this, true)">A vehicle operator or a causal factor</div>
                    <div class="option" onclick="selectOption(this, false)">A type of computer program</div>
                    <div class="option" onclick="selectOption(this, false)">A cooking utensil</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 11: What is "supply and demand"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A cooking technique</div>
                    <div class="option" onclick="selectOption(this, true)">Economic principle for price determination</div>
                    <div class="option" onclick="selectOption(this, false)">A transportation system</div>
                    <div class="option" onclick="selectOption(this, false)">A type of contract</div>
                </div>
                <div class="feedback" id="mc-feedback-11" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "rip off", text: "To charge too much money; to cheat" },
            { meaning: "rare", text: "Not common; very unusual" },
            { meaning: "elderly", text: "Older people; senior citizens" },
            { meaning: "improve", text: "To make or become better" },
            { meaning: "furthermore", text: "In addition; besides" },
            { meaning: "suburb", text: "A residential area on city outskirts" },
            { meaning: "thought", text: "An idea produced by thinking" },
            { meaning: "moan", text: "To complain or grumble" },
            { meaning: "revenue", text: "Income generated from business" },
            { meaning: "driver", text: "A vehicle operator or causal factor" },
            { meaning: "supply and demand", text: "Economic principle for price determination" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "They tried to <input type='text' class='fill-blank' data-answer='rip off' placeholder='answer'> me by charging $50 for a simple repair.", answer: "rip off" },
            { text: "It's <input type='text' class='fill-blank' data-answer='rare' placeholder='answer'> to see snow in this part of the country.", answer: "rare" },
            { text: "The <input type='text' class='fill-blank' data-answer='elderly' placeholder='answer'> couple walked slowly through the park.", answer: "elderly" },
            { text: "I need to <input type='text' class='fill-blank' data-answer='improve' placeholder='answer'> my Spanish before traveling to Mexico.", answer: "improve" },
            { text: "The project is behind schedule. <input type='text' class='fill-blank' data-answer='furthermore' placeholder='answer'>, we're over budget.", answer: "furthermore" },
            { text: "They moved to the <input type='text' class='fill-blank' data-answer='suburb' placeholder='answer'> to have more space for their family.", answer: "suburb" },
            { text: "I just had a <input type='text' class='fill-blank' data-answer='thought' placeholder='answer'> about how to solve this problem.", answer: "thought" },
            { text: "He always <input type='text' class='fill-blank' data-answer='moans' placeholder='answer'> about having to work on weekends.", answer: "moans" },
            { text: "The company's <input type='text' class='fill-blank' data-answer='revenue' placeholder='answer'> increased by 15% this quarter.", answer: "revenue" },
            { text: "Technology is a key <input type='text' class='fill-blank' data-answer='driver' placeholder='answer'> of economic growth.", answer: "driver" },
            { text: "The price of oil fluctuates based on <input type='text' class='fill-blank' data-answer='supply and demand' placeholder='answer'>.", answer: "supply and demand" },
            { text: "That restaurant is a complete <input type='text' class='fill-blank' data-answer='rip off' placeholder='answer'> - the food was terrible and expensive.", answer: "rip off" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
