# My-Website-
<!DOCTYPE html>
<html lang="en" >
<head>
  <meta charset="UTF-8">
  <title>Untitled</title>
  

</head>
<body>
<!-- partial:index.partial.html -->
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Self-Management Skills - Essential Employability Skills</title>

    <script src="https://cdn.tailwindcss.com"></script>

    <style>

        .gradient-bg {

            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

        }

        .card-hover {

            transition: transform 0.3s ease, box-shadow 0.3s ease;

        }

        .card-hover:hover {

            transform: translateY(-5px);

            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);

        }

        .skill-progress {

            transition: width 1s ease-in-out;

        }

    </style>

</head>

<body class="bg-gray-50 font-sans">

    <!-- Navigation -->

    <nav class="gradient-bg text-white shadow-lg sticky top-0 z-50">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

            <div class="flex justify-between items-center py-4">

                <div class="flex items-center">

                    <h1 class="text-2xl font-bold">Self-Management Skills</h1>

                </div>

                <div class="hidden md:flex space-x-8">

                    <a href="#overview" class="hover:text-blue-200 transition duration-300">Overview</a>

                    <a href="#skills" class="hover:text-blue-200 transition duration-300">Core Skills</a>

                    <a href="#assessment" class="hover:text-blue-200 transition duration-300">Assessment</a>

                    <a href="#development" class="hover:text-blue-200 transition duration-300">Development</a>

                </div>

                <button id="mobile-menu-btn" class="md:hidden">

                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">

                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>

                    </svg>

                </button>

            </div>

        </div>

    </nav>

    <!-- Hero Section -->

    <section class="gradient-bg text-white py-20">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">

            <h2 class="text-5xl font-bold mb-6">Master Your Self-Management Skills</h2>

            <p class="text-xl mb-8 max-w-3xl mx-auto">Develop essential employability skills that help you take control of your personal and professional growth, manage time effectively, and achieve your goals.</p>

            <button onclick="scrollToSection('overview')" class="bg-white text-blue-600 px-8 py-3 rounded-full font-semibold hover:bg-blue-50 transition duration-300 shadow-lg">

                Start Learning

            </button>

        </div>

    </section>

    <!-- Overview Section -->

    <section id="overview" class="py-16 bg-white">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

            <div class="text-center mb-12">

                <h3 class="text-4xl font-bold text-gray-800 mb-4">What Are Self-Management Skills?</h3>

                <p class="text-lg text-gray-600 max-w-3xl mx-auto">Self-management skills are the abilities that allow you to control and regulate your emotions, thoughts, and behaviors effectively in different situations.</p>

            </div>

            

            <div class="grid md:grid-cols-2 gap-12 items-center">

                <div>

                    <h4 class="text-2xl font-semibold text-gray-800 mb-6">Key Components</h4>

                    <ul class="space-y-4">

                        <li class="flex items-start">

                            <div class="bg-blue-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-sm font-bold mr-3 mt-1">1</div>

                            <div>

                                <h5 class="font-semibold text-gray-800">Self-Awareness</h5>

                                <p class="text-gray-600">Understanding your strengths, weaknesses, emotions, and motivations</p>

                            </div>

                        </li>

                        <li class="flex items-start">

                            <div class="bg-blue-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-sm font-bold mr-3 mt-1">2</div>

                            <div>

                                <h5 class="font-semibold text-gray-800">Self-Regulation</h5>

                                <p class="text-gray-600">Managing your emotions, impulses, and reactions appropriately</p>

                            </div>

                        </li>

                        <li class="flex items-start">

                            <div class="bg-blue-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-sm font-bold mr-3 mt-1">3</div>

                            <div>

                                <h5 class="font-semibold text-gray-800">Goal Setting</h5>

                                <p class="text-gray-600">Establishing clear, achievable objectives and working towards them</p>

                            </div>

                        </li>

                        <li class="flex items-start">

                            <div class="bg-blue-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-sm font-bold mr-3 mt-1">4</div>

                            <div>

                                <h5 class="font-semibold text-gray-800">Time Management</h5>

                                <p class="text-gray-600">Organizing and planning how to divide time between activities</p>

                            </div>

                        </li>

                    </ul>

                </div>

                <div class="bg-gradient-to-br from-blue-50 to-purple-50 p-8 rounded-2xl">

                    <h4 class="text-2xl font-semibold text-gray-800 mb-4">Why Self-Management Matters</h4>

                    <div class="space-y-4">

                        <div class="flex items-center">

                            <span class="text-2xl mr-3">🎯</span>

                            <span class="text-gray-700">Increases productivity and efficiency</span>

                        </div>

                        <div class="flex items-center">

                            <span class="text-2xl mr-3">💼</span>

                            <span class="text-gray-700">Enhances professional reputation</span>

                        </div>

                        <div class="flex items-center">

                            <span class="text-2xl mr-3">🌱</span>

                            <span class="text-gray-700">Promotes personal growth</span>

                        </div>

                        <div class="flex items-center">

                            <span class="text-2xl mr-3">⚖️</span>

                            <span class="text-gray-700">Improves work-life balance</span>

                        </div>

                        <div class="flex items-center">

                            <span class="text-2xl mr-3">🤝</span>

                            <span class="text-gray-700">Strengthens relationships</span>

                        </div>

                    </div>

                </div>

            </div>

        </div>

    </section>

    <!-- Core Skills Section -->

    <section id="skills" class="py-16 bg-gray-50">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

            <div class="text-center mb-12">

                <h3 class="text-4xl font-bold text-gray-800 mb-4">Core Self-Management Skills</h3>

                <p class="text-lg text-gray-600">Master these essential skills to excel in your personal and professional life</p>

            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">

                <!-- Time Management -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">⏰</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Time Management</h4>

                    <p class="text-gray-600 mb-4">Effectively organize and prioritize tasks to maximize productivity.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• Prioritization techniques</li>

                        <li>• Task scheduling</li>

                        <li>• Deadline management</li>

                        <li>• Avoiding procrastination</li>

                    </ul>

                </div>

                <!-- Stress Management -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">🧘</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Stress Management</h4>

                    <p class="text-gray-600 mb-4">Develop healthy coping mechanisms for workplace and personal stress.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• Stress identification</li>

                        <li>• Relaxation techniques</li>

                        <li>• Work-life balance</li>

                        <li>• Mindfulness practices</li>

                    </ul>

                </div>

                <!-- Goal Setting -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">🎯</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Goal Setting</h4>

                    <p class="text-gray-600 mb-4">Create SMART goals and develop action plans to achieve them.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• SMART goal framework</li>

                        <li>• Action planning</li>

                        <li>• Progress tracking</li>

                        <li>• Goal adjustment</li>

                    </ul>

                </div>

                <!-- Emotional Intelligence -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">💭</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Emotional Intelligence</h4>

                    <p class="text-gray-600 mb-4">Understand and manage emotions effectively in various situations.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• Self-awareness</li>

                        <li>• Emotion regulation</li>

                        <li>• Empathy development</li>

                        <li>• Social skills</li>

                    </ul>

                </div>

                <!-- Decision Making -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">🤔</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Decision Making</h4>

                    <p class="text-gray-600 mb-4">Make informed, rational decisions using structured approaches.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• Problem analysis</li>

                        <li>• Option evaluation</li>

                        <li>• Risk assessment</li>

                        <li>• Decision implementation</li>

                    </ul>

                </div>

                <!-- Adaptability -->

                <div class="bg-white rounded-xl shadow-lg p-6 card-hover">

                    <div class="text-4xl mb-4">🔄</div>

                    <h4 class="text-xl font-semibold text-gray-800 mb-3">Adaptability</h4>

                    <p class="text-gray-600 mb-4">Embrace change and adjust strategies when circumstances evolve.</p>

                    <ul class="text-sm text-gray-600 space-y-2">

                        <li>• Change acceptance</li>

                        <li>• Flexibility in approach</li>

                        <li>• Learning agility</li>

                        <li>• Resilience building</li>

                    </ul>

                </div>

            </div>

        </div>

    </section>

    <!-- Self-Assessment Section -->

    <section id="assessment" class="py-16 bg-white">

        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">

            <div class="text-center mb-12">

                <h3 class="text-4xl font-bold text-gray-800 mb-4">Self-Assessment Tool</h3>

                <p class="text-lg text-gray-600">Evaluate your current self-management skills and identify areas for improvement</p>

            </div>

            <div class="bg-gradient-to-br from-blue-50 to-purple-50 rounded-2xl p-8">

                <div id="assessment-questions" class="space-y-6">

                    <div class="question-item">

                        <h4 class="text-lg font-semibold text-gray-800 mb-3">1. How well do you manage your time and meet deadlines?</h4>

                        <div class="flex flex-wrap gap-2">

                            <button onclick="selectAnswer(this, 1)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Poor (1)</button>

                            <button onclick="selectAnswer(this, 2)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Fair (2)</button>

                            <button onclick="selectAnswer(this, 3)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Good (3)</button>

                            <button onclick="selectAnswer(this, 4)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Very Good (4)</button>

                            <button onclick="selectAnswer(this, 5)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Excellent (5)</button>

                        </div>

                    </div>

                    <div class="question-item">

                        <h4 class="text-lg font-semibold text-gray-800 mb-3">2. How effectively do you handle stress and pressure?</h4>

                        <div class="flex flex-wrap gap-2">

                            <button onclick="selectAnswer(this, 1)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Poor (1)</button>

                            <button onclick="selectAnswer(this, 2)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Fair (2)</button>

                            <button onclick="selectAnswer(this, 3)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Good (3)</button>

                            <button onclick="selectAnswer(this, 4)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Very Good (4)</button>

                            <button onclick="selectAnswer(this, 5)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Excellent (5)</button>

                        </div>

                    </div>

                    <div class="question-item">

                        <h4 class="text-lg font-semibold text-gray-800 mb-3">3. How well do you set and achieve your goals?</h4>

                        <div class="flex flex-wrap gap-2">

                            <button onclick="selectAnswer(this, 1)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Poor (1)</button>

                            <button onclick="selectAnswer(this, 2)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Fair (2)</button>

                            <button onclick="selectAnswer(this, 3)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Good (3)</button>

                            <button onclick="selectAnswer(this, 4)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Very Good (4)</button>

                            <button onclick="selectAnswer(this, 5)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Excellent (5)</button>

                        </div>

                    </div>

                    <div class="question-item">

                        <h4 class="text-lg font-semibold text-gray-800 mb-3">4. How well do you adapt to changes and new situations?</h4>

                        <div class="flex flex-wrap gap-2">

                            <button onclick="selectAnswer(this, 1)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Poor (1)</button>

                            <button onclick="selectAnswer(this, 2)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Fair (2)</button>

                            <button onclick="selectAnswer(this, 3)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Good (3)</button>

                            <button onclick="selectAnswer(this, 4)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Very Good (4)</button>

                            <button onclick="selectAnswer(this, 5)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Excellent (5)</button>

                        </div>

                    </div>

                    <div class="question-item">

                        <h4 class="text-lg font-semibold text-gray-800 mb-3">5. How effectively do you manage your emotions in challenging situations?</h4>

                        <div class="flex flex-wrap gap-2">

                            <button onclick="selectAnswer(this, 1)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Poor (1)</button>

                            <button onclick="selectAnswer(this, 2)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Fair (2)</button>

                            <button onclick="selectAnswer(this, 3)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Good (3)</button>

                            <button onclick="selectAnswer(this, 4)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Very Good (4)</button>

                            <button onclick="selectAnswer(this, 5)" class="assessment-btn bg-white px-4 py-2 rounded-lg border hover:bg-blue-50 transition duration-300">Excellent (5)</button>

                        </div>

                    </div>

                </div>

                <div class="text-center mt-8">

                    <button onclick="calculateAssessment()" class="bg-blue-600 text-white px-8 py-3 rounded-lg font-semibold hover:bg-blue-700 transition duration-300">

                        Get My Results

                    </button>

                </div>

                <div id="assessment-results" class="mt-8 hidden">

                    <div class="bg-white rounded-lg p-6 shadow-lg">

                        <h4 class="text-xl font-semibold text-gray-800 mb-4">Your Self-Management Assessment Results</h4>

                        <div id="score-display" class="text-3xl font-bold text-blue-600 mb-4"></div>

                        <div id="score-interpretation" class="text-gray-700 mb-4"></div>

                        <div id="recommendations" class="bg-blue-50 p-4 rounded-lg"></div>

                    </div>

                </div>

            </div>

        </div>

    </section>

    <!-- Development Section -->

    <section id="development" class="py-16 b
<!-- partial -->
  
</body>
</html>
