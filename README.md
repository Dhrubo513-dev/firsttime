<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arduino</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <style>
        /* Apply Inter font globally and ensure smooth transitions */
        body {
            font-family: 'Inter', sans-serif;
            transition: background-color 0.3s, color 0.3s;
        }

        /* Dark Mode styles (Default) */
        .dark body {
            background-color: #1a1a2e; /* Deep dark blue */
            color: #e4e4f7; /* Off-white text */
        }
        .dark .card {
            background-color: #272744; /* Slightly lighter card background */
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        .dark .btn-primary {
            background-color: #e94560; /* Pinkish-red accent */
            color: #ffffff;
        }

        /* Light Mode styles */
        body {
            background-color: #f7f7f7; /* Very light gray */
            color: #1a1a2e; /* Dark text */
        }
        .card {
            background-color: #ffffff;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.06);
        }
        .btn-primary {
            background-color: #272744; /* Dark accent */
            color: #ffffff;
        }
    </style>
</head>
<body>

    <!-- Header and Theme Toggle -->
    <header class="py-6 px-4 sm:px-8 shadow-lg sticky top-0 z-10 transition-colors duration-300 dark:bg-272744 bg-black">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <h1 class="text-3xl font-extrabold text-e94560 dark:text-e94560 transition-colors duration-300">Arduino</h1>
            <button id="themeToggle" class="btn-primary py-2 px-4 rounded-full text-sm font-semibold hover:opacity-90 transition duration-300 flex items-center">
                <span id="themeText">Switch to Light</span>
                <svg id="themeIcon" class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <!-- Default: Sun icon for dark theme to switch to light -->
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707"></path>
                </svg>
            </button>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="max-w-7xl mx-auto py-12 px-4 sm:px-8">

        <!-- Introduction Section -->
        <section class="mb-16 text-center">
            <h2 class="text-5xl sm:text-6xl font-black mb-6 dark:text-e4e4f7 text-1a1a2e transition-colors duration-300">
                Dive Into the World of <span class="text-e94560">Arduino</span>
            </h2>
            <p class="text-lg max-w-3xl mx-auto dark:text-gray-300 text-gray-700 transition-colors duration-300">
                Arduino is an open-source electronics platform based on easy-to-use hardware and software. It's designed for anyone making interactive projects, from students to professional engineers.
            </p>
        </section>

        <!-- What is Arduino Section -->
        <section class="grid md:grid-cols-2 gap-10 items-center mb-20">
            <div class="order-2 md:order-1">
                <h3 class="text-4xl font-bold mb-4 text-e94560">What is an Arduino Board?</h3>
                <p class="mb-4 dark:text-gray-300 text-gray-700">
                    At its core, an Arduino board is a microcontroller board. It takes in input from sensors, switches, or the internet, and turns it into  output in activating motors, turning on LEDs, or publishing content online. The magic happens when you upload a simple C++ program (called a "Sketch") to the board.
                </p>
                <ul class="list-none space-y-2 dark:text-gray-300 text-gray-700">
                    <li class="flex items-start"><span class="text-e94560 text-xl mr-2">&bull;</span> Simple Programming:Uses the Arduino IDE, The Arduino Cloud editor which is easy for beginners.</li>
                    <li class="flex items-start"><span class="text-e94560 text-xl mr-2">&bull;</span> Open Source: Both the hardware design and software are free and available to everyone.</li>
                    <li class="flex items-start"><span class="text-e94560 text-xl mr-2">&bull;</span> Versatile: Can be used to build anything from robots and smart home devices to art installations.</li>
                </ul>
            </div>
            <!-- Placeholder for a general Arduino Board image -->
            <div class="order-1 md:order-2">
                <img src="https://www.shutterstock.com/image-photo/malang-east-java-indonesia-04-600nw-2650003097.jpg"
                     alt="A placeholder image of a generic Arduino board." 
                     class="w-full rounded-xl shadow-2xl transition-all duration-300">
            </div>
        </section>

        <!-- Popular Boards Section -->
        <section class="mb-20">
            <h3 class="text-4xl font-bold mb-8 text-center text-e94560">Popular Arduino Boards</h3>
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">

                <!-- Card 1: Arduino Uno -->
                <div class="card p-6 rounded-xl transition-all duration-300 hover:scale-[1.02]">
                    <h4 class="text-2xl font-semibold mb-3">Arduino Uno</h4>
                    <img src="https://media.istockphoto.com/id/458960107/photo/arduino-uno-microcontroller.jpg?s=612x612&w=0&k=20&c=vneicYBQTvJdu2pOAUFbMdgkOGLRvUMypkTSZ2fRR5o="
                         alt="A placeholder image of the Arduino Uno R3 board." 
                         class="w-full rounded-lg mb-4">
                    <p class="dark:text-gray-400 text-gray-600 mb-4 text-sm">
                        The gold standard for beginners. It's robust, widely documented, and features the ATmega328P microcontroller. Perfect for starting small projects.
                    </p>
                    <div class="text-sm dark:text-gray-300 text-gray-700">
                        <p>&#x2022; Microcontroller: ATmega328P</p>
                        <p>&#x2022; Digital Pins: 14 (6 PWM)</p>
                        <p>&#x2022; Analog Pins: 6</p>
                    </div>
                </div>

                <!-- Card 2: Arduino Mega -->
                <div class="card p-6 rounded-xl transition-all duration-300 hover:scale-[1.02]">
                    <h4 class="text-2xl font-semibold mb-3">Arduino Mega 2560</h4>
                    <img src="https://store.arduino.cc/cdn/shop/files/A000067_00.front_934x700.jpg?v=1727098253"f the Arduino Mega 2560 board." 
                         class="w-full rounded-lg mb-4">
                    <p class="dark:text-gray-400 text-gray-600 mb-4 text-sm">
                        For complex projects requiring more I/O pins and memory. Ideal for 3D printers, complex robotics, and large sensor networks.
                    </p>
                    <div class="text-sm dark:text-gray-300 text-gray-700">
                        <p>&#x2022; Microcontroller: ATmega2560</p>
                        <p>&#x2022; Digital Pins: 54 (15 PWM)</p>
                        <p>&#x2022; Analog Pins: 16</p>
                    </div>
                </div>

                <!-- Card 3: Arduino Nano -->
                <div class="card p-6 rounded-xl transition-all duration-300 hover:scale-[1.02]">
                    <h4 class="text-2xl font-semibold mb-3">Arduino Nano</h4>
                    <img src="https://store.arduino.cc/cdn/shop/files/A000005_01.iso_934x700.jpg?v=1753434497" 
                         alt="A placeholder image of the Arduino Nano board." 
                         class="w-full rounded-lg mb-4">
                    <p class="dark:text-gray-400 text-gray-600 mb-4 text-sm">
                        A smaller, breadboard-friendly version of the Uno. Perfect for embedded systems or projects where space is a critical constraint.
                    </p>
                    <div class="text-sm dark:text-gray-300 text-gray-700">
                        <p>&#x2022; Microcontroller: ATmega328P (SMD)</p>
                        <p>&#x2022; Digital Pins: 14 (6 PWM)</p>
                        <p>&#x2022; Form Factor: Compact/Small</p>
                    </div>
                </div>

            </div>
        </section>
        
        <!-- Getting Started Call to Action -->
        <section class="card p-8 text-center rounded-xl">
            <h3 class="text-3xl font-bold mb-4 text-e94560">Ready to Start Building?</h3>
            <p class="max-w-xl mx-auto dark:text-gray-300 text-gray-700 mb-6">
                All you need is an Arduino board, a USB cable, and the free Arduino IDE software. The possibilities are endless!
            </p>
            <a href="#" class="btn-primary py-3 px-8 text-lg font-semibold rounded-full inline-block transition duration-300 hover:shadow-lg">
                Explore Official Tutorials
            </a>
        </section>

    </main>

    <!-- Footer -->
    <footer class="py-6 mt-12 border-t dark:border-gray-700 border-gray-200 text-center dark:bg-272744 bg-white transition-colors duration-300">
        <p class="text-sm dark:text-gray-400 text-gray-600">
            &copy; 2025 Arduino Explorer | Created with Tailwind CSS & JavaScript.
        </p>
    </footer>

    <!-- JavaScript for Theme Toggle -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const htmlElement = document.documentElement;
            const themeToggle = document.getElementById('themeToggle');
            const themeText = document.getElementById('themeText');
            const themeIcon = document.getElementById('themeIcon');

            // Function to update the UI based on the current theme
            const updateThemeUI = (isDark) => {
                if (isDark) {
                    themeText.textContent = 'Switch to Light';
                    // Sun icon (to switch to light)
                    themeIcon.innerHTML = `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707"></path>`;
                } else {
                    themeText.textContent = 'Switch to Dark';
                    // Moon icon (to switch to dark)
                    themeIcon.innerHTML = `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>`;
                }
            };

            // 1. Check local storage for theme preference
            const savedTheme = localStorage.getItem('theme');

            // 2. Apply initial theme
            if (savedTheme === 'light') {
                htmlElement.classList.remove('dark');
                updateThemeUI(false);
            } else {
                // Default to dark if no preference or saved as dark
                htmlElement.classList.add('dark');
                updateThemeUI(true);
            }

            // 3. Handle click event on the toggle button
            themeToggle.addEventListener('click', () => {
                const isDark = htmlElement.classList.contains('dark');
                
                if (isDark) {
                    // Switch to light
                    htmlElement.classList.remove('dark');
                    localStorage.setItem('theme', 'light');
                    updateThemeUI(false);
                } else {
                    // Switch to dark
                    htmlElement.classList.add('dark');
                    localStorage.setItem('theme', 'dark');
                    updateThemeUI(true);
                }
            });
        });
    </script>
</body>
</html>
