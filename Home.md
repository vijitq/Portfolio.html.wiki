Welcome to the Portfolio.html wiki!
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Creative Portfolio | Parallax Experience</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0a0a0a;
            color: #ffffff;
            overflow-x: hidden;
        }

        /* Parallax Container */
        .parallax-wrapper {
            perspective: 10px;
            height: 100vh;
            overflow-x: hidden;
            overflow-y: auto;
            scroll-behavior: smooth;
        }

        .hero-section {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100vh;
            transform-style: preserve-3d;
            z-index: -1;
        }

        .parallax-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 120%;
            object-fit: cover;
            transform: translateZ(-10px) scale(2.1);
            filter: brightness(0.4);
        }

        .hero-content {
            transform: translateZ(0);
            text-align: center;
            padding: 0 20px;
        }

        /* Smooth Project Hover Effects */
        .project-card {
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
        }

        .project-image {
            transition: transform 0.7s ease;
        }

        .project-card:hover .project-image {
            transform: scale(1.1);
        }

        .project-overlay {
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        .project-card:hover .project-overlay {
            opacity: 1;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #333;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #555;
        }

        /* Glassmorphism Navigation */
        nav {
            backdrop-filter: blur(10px);
            background: rgba(10, 10, 10, 0.8);
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 border-b border-white/10">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <div class="text-2xl font-bold tracking-tighter">STUDIO<span class="text-indigo-500">.</span></div>
            <div class="hidden md:flex space-x-8 text-sm font-medium uppercase tracking-widest text-gray-400">
                <a href="#work" class="hover:text-white transition-colors">Work</a>
                <a href="#about" class="hover:text-white transition-colors">About</a>
                <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            </div>
            <div class="md:hidden">
                <button id="menu-btn" class="text-white">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
                    </svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Main Parallax Container -->
    <div class="parallax-wrapper" id="main-scroll">
        
        <!-- Hero Section -->
        <header class="hero-section">
            <img src="https://images.unsplash.com/photo-1497215728101-856f4ea42174?auto=format&fit=crop&q=80&w=2070" alt="Background" class="parallax-bg">
            <div class="hero-content">
                <h1 class="text-5xl md:text-8xl font-extrabold mb-4 tracking-tight">
                    DESIGNING <br> <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 to-cyan-400">THE FUTURE</span>
                </h1>
                <p class="text-gray-400 text-lg md:text-xl max-w-xl mx-auto font-light leading-relaxed">
                    A multi-disciplinary designer & developer focusing on high-end digital experiences.
                </p>
                <div class="mt-10 animate-bounce">
                    <a href="#work" class="p-3 border border-white/20 rounded-full inline-block">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
                        </svg>
                    </a>
                </div>
            </div>
        </header>

        <!-- Content Section -->
        <main class="relative z-10 bg-[#0a0a0a]">
            
            <!-- Work Grid -->
            <section id="work" class="py-24 px-6 max-w-7xl mx-auto">
                <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-4">
                    <div>
                        <h2 class="text-sm uppercase tracking-widest text-indigo-500 font-bold mb-2">Portfolio</h2>
                        <h3 class="text-4xl md:text-5xl font-bold">Selected Works</h3>
                    </div>
                    <p class="text-gray-500 max-w-xs">Exploring the intersection of aesthetics and functional code.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <!-- Project 1 -->
                    <div class="project-card rounded-2xl bg-zinc-900 aspect-square md:aspect-video group cursor-pointer">
                        <img src="https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&q=80&w=1000" alt="Project 1" class="project-image w-full h-full object-cover rounded-2xl opacity-80 group-hover:opacity-100">
                        <div class="project-overlay absolute inset-0 flex flex-col justify-end p-8 rounded-2xl">
                            <span class="text-indigo-400 text-sm font-bold mb-2">Branding / 2024</span>
                            <h4 class="text-2xl font-bold">Lumina Digital Identity</h4>
                            <p class="text-gray-300 mt-2 text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-500">A complete visual overhaul for a tech startup.</p>
                        </div>
                    </div>

                    <!-- Project 2 -->
                    <div class="project-card rounded-2xl bg-zinc-900 aspect-square md:aspect-video group cursor-pointer">
                        <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=1000" alt="Project 2" class="project-image w-full h-full object-cover rounded-2xl opacity-80 group-hover:opacity-100">
                        <div class="project-overlay absolute inset-0 flex flex-col justify-end p-8 rounded-2xl">
                            <span class="text-indigo-400 text-sm font-bold mb-2">Web Design / 2023</span>
                            <h4 class="text-2xl font-bold">Ethereal E-Commerce</h4>
                            <p class="text-gray-300 mt-2 text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-500">Minimalist shopping experience for luxury goods.</p>
                        </div>
                    </div>

                    <!-- Project 3 -->
                    <div class="project-card rounded-2xl bg-zinc-900 aspect-square md:aspect-video group cursor-pointer">
                        <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&q=80&w=1000" alt="Project 3" class="project-image w-full h-full object-cover rounded-2xl opacity-80 group-hover:opacity-100">
                        <div class="project-overlay absolute inset-0 flex flex-col justify-end p-8 rounded-2xl">
                            <span class="text-indigo-400 text-sm font-bold mb-2">Interaction / 2024</span>
                            <h4 class="text-2xl font-bold">Nexus Motion Lab</h4>
                            <p class="text-gray-300 mt-2 text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-500">Interactive data visualization dashboard.</p>
                        </div>
                    </div>

                    <!-- Project 4 -->
                    <div class="project-card rounded-2xl bg-zinc-900 aspect-square md:aspect-video group cursor-pointer">
                        <img src="https://images.unsplash.com/photo-1522542550221-31fd19575a2d?auto=format&fit=crop&q=80&w=1000" alt="Project 4" class="project-image w-full h-full object-cover rounded-2xl opacity-80 group-hover:opacity-100">
                        <div class="project-overlay absolute inset-0 flex flex-col justify-end p-8 rounded-2xl">
                            <span class="text-indigo-400 text-sm font-bold mb-2">App / 2023</span>
                            <h4 class="text-2xl font-bold">Zenith Mobile App</h4>
                            <p class="text-gray-300 mt-2 text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-500">Productivity tracking with AI assistance.</p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- About Section -->
            <section id="about" class="py-24 bg-zinc-950 border-y border-white/5">
                <div class="max-w-7xl mx-auto px-6 grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
                    <div class="relative">
                        <div class="w-full h-[500px] bg-indigo-600 rounded-3xl overflow-hidden">
                            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&q=80&w=800" alt="Portrait" class="w-full h-full object-cover grayscale hover:grayscale-0 transition duration-700">
                        </div>
                        <div class="absolute -bottom-6 -right-6 bg-indigo-500 p-8 rounded-2xl hidden md:block">
                            <p class="text-4xl font-bold">10+</p>
                            <p class="text-xs uppercase tracking-widest opacity-80">Years Experience</p>
                        </div>
                    </div>
                    <div>
                        <h2 class="text-4xl font-bold mb-6">Obsessed with the details.</h2>
                        <p class="text-gray-400 text-lg mb-8 leading-relaxed">
                            I believe that great design isn't just about how things look, but how they feel and function. My process starts with deep research and ends with pixel-perfect execution.
                        </p>
                        <div class="grid grid-cols-2 gap-8 mb-8">
                            <div>
                                <h4 class="font-bold text-white mb-2">Strategy</h4>
                                <p class="text-sm text-gray-500">Product discovery, UX audits, and competitive analysis.</p>
                            </div>
                            <div>
                                <h4 class="font-bold text-white mb-2">Development</h4>
                                <p class="text-sm text-gray-500">Clean code using React, Tailwind, and Framer Motion.</p>
                            </div>
                        </div>
                        <a href="#" class="inline-block px-8 py-4 bg-white text-black font-bold rounded-full hover:bg-indigo-500 hover:text-white transition-all duration-300">Download CV</a>
                    </div>
                </div>
            </section>

            <!-- Contact Section -->
            <section id="contact" class="py-24 px-6 text-center max-w-4xl mx-auto">
                <h2 class="text-5xl md:text-7xl font-bold mb-12 tracking-tighter">LET'S CREATE <br> <span class="text-gray-600 italic">SOMETHING NEW</span></h2>
                <p class="text-xl text-gray-400 mb-12">Available for freelance projects and full-time opportunities.</p>
                <a href="mailto:hello@studio.com" class="text-3xl md:text-5xl font-light underline underline-offset-8 decoration-1 hover:text-indigo-400 transition-colors">hello@studio.com</a>
                
                <div class="mt-24 flex justify-center space-x-12 text-sm uppercase tracking-widest text-gray-500">
                    <a href="#" class="hover:text-white transition-colors">Twitter</a>
                    <a href="#" class="hover:text-white transition-colors">LinkedIn</a>
                    <a href="#" class="hover:text-white transition-colors">Dribbble</a>
                </div>
            </section>

            <!-- Footer -->
            <footer class="py-12 border-t border-white/5 text-center text-gray-600 text-xs">
                <p>&copy; 2024 STUDIO DESIGN. ALL RIGHTS RESERVED.</p>
            </footer>

        </main>
    </div>

    <!-- Simple Mobile Menu Logic -->
    <script>
        const menuBtn = document.getElementById('menu-btn');
        menuBtn.addEventListener('click', () => {
            // In a real app, you'd toggle a full-screen overlay here
            alert("Mobile menu opened! This would typically show a list of links on small screens.");
        });

        // Parallax scroll listener for extra smoothness if needed
        const scrollContainer = document.getElementById('main-scroll');
        scrollContainer.addEventListener('scroll', () => {
            const scrolled = scrollContainer.scrollTop;
            // You can add JS-based parallax here if the CSS perspective isn't enough
            // But CSS perspective is generally more performant for basic depth
        });
    </script>
</body>
</html>