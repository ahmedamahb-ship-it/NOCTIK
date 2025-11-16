[noctik_landing_page.html](https://github.com/user-attachments/files/23570869/noctik_landing_page.html)
<!DOCTYPE html>

<html lang="en" dir="ltr">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>NOCTIK - Store | Brand</title>

    <!-- Tailwind CSS Inclusion -->

    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Modern Fonts (Montserrat for branding, Inter for reading) -->

    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;900&family=Inter:wght@400;700;900&display=swap" rel="stylesheet">

    <style>

        /* Base Styles */

        :root {

            --primary-black: #1a1a1a;

            --primary-white: #ffffff;

            --light-gray: #f5f5f5;

        }

        

        body {

            font-family: 'Inter', sans-serif; /* Using Inter for English */

            direction: ltr;

            scroll-behavior: smooth; /* Ensure native smooth scrolling for general use */

        }



        /* Logo Styling */

        .noctik-logo {

            font-family: 'Montserrat', sans-serif;

            letter-spacing: 4px;

            font-weight: 900;

            transition: color 0.3s;

        }

        .noctik-logo:hover {

            color: #737373;

        }



        /* Gallery Image Styling (Tilt Effect) */

        .tilt-card {

            transform-style: preserve-3d;

            transition: transform 0.2s ease-out, box-shadow 0.3s ease-out;

            will-change: transform, box-shadow;

            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);

        }



        /* Hover Effect */

        .tilt-card:hover {

            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);

        }



        /* Placeholder styles: هذه الفئة تُستخدم لعرض مربعات بدلاً من الصور الفعلية حالياً */

        .image-placeholder {

            min-height: 400px;

            display: flex;

            align-items: center;

            justify-content: center;

            text-align: center;

            background-color: var(--primary-black);

            color: var(--primary-white);

            font-size: 20px;

            font-family: 'Montserrat', sans-serif;

            font-weight: 700;

            letter-spacing: 2px;

            border-radius: 0.5rem;

            /* للتأكد من أن النص الداخلي يظهر بشكل واضح */

            padding: 20px;

            line-height: 1.5;

            /* Hide the placeholder text if an actual image is used */

            position: relative;

        }



        .image-placeholder img {

            width: 100%;

            height: 100%;

            object-fit: cover;

            position: absolute;

            top: 0;

            left: 0;

            border-radius: 0.5rem;

        }

        

        .image-placeholder-text {

            z-index: 10;

        }



        /* Login Link Style */

        .login-link {

            transition: all 0.3s;

            border: 1px solid var(--primary-black);

        }

        .login-link:hover {

            background-color: var(--primary-black);

            color: var(--primary-white);

        }

        

        /* Utility for fade-in animations on load */

        @keyframes fadeInUp {

            from {

                opacity: 0;

                transform: translateY(20px);

            }

            to {

                opacity: 1;

                transform: translateY(0);

            }

        }

        .animate-fade-in-up {

            animation: fadeInUp 0.6s ease-out forwards;

        }

        .delay-200 {

            animation-delay: 0.2s;

        }



    </style>

</head>

<body class="bg-white text-gray-800">



    <!-- 1. Header and Navigation -->

    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm shadow-md">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex justify-between items-center py-4">

            

            <!-- Logo -->

            <a href="#" class="text-3xl noctik-logo text-black">NOCTIK</a>



            <!-- Navigation Links -->

            <nav class="hidden md:flex space-x-8 text-sm font-medium">

                <!-- Smooth Scroll Targets -->

                <a href="#featured" class="hover:text-black transition duration-200 text-gray-600">Collections</a>

                <a href="#lookbook" class="hover:text-black transition duration-200 text-gray-600">Art Gallery</a>

                <a href="#vision" class="hover:text-black transition duration-200 text-gray-600">Brand Vision</a>

                <a href="#footer" class="hover:text-black transition duration-200 text-gray-600">Contact Us</a>

            </nav>



            <!-- Login/Sign In Link -->

            <a href="https://elegant-begonia-a9b129.netlify.app/" class="login-link py-2 px-4 text-sm rounded-full text-black hover:text-white transition duration-300">

                Sign In

            </a>

        </div>

    </header>



    <main>

        

        <!-- 2. Hero Section (قسم الصورة الخلفية الكبيرة) -->

        <section id="hero" class="relative h-[80vh] flex items-center justify-center overflow-hidden rounded-b-xl shadow-2xl">

            

            <!-- Background Image -->

            <img

                src="https://pleasant-beige-d4ip4vcogb.edgeone.app/1761626526496.jpg"

                alt="NOCTIK Hero Image - Dark and Elegant"

                class="absolute inset-0 w-full h-full object-cover"

                onerror="this.style.display='none'; this.closest('section').querySelector('.image-placeholder-text').textContent='Hero Image Placeholder'"

            />

            

            <!-- Dark Overlay -->

            <div class="absolute inset-0 bg-black opacity-60"></div>

            

            <div class="z-10 text-center text-white p-6 max-w-4xl">

                <!-- Brand Name -->

                <h1 class="text-5xl sm:text-7xl lg:text-8xl font-black noctik-logo mb-6 leading-tight animate-fade-in-up">

                    NOCTIK

                </h1>

                <!-- Shop All Button -->

                <a href="#featured" class="inline-block px-8 py-3 bg-white text-black text-lg font-bold rounded-full hover:bg-gray-200 transition duration-300 shadow-lg animate-fade-in-up delay-200">

                    Shop All

                </a>

            </div>

            <!-- Fallback text for when image fails to load -->

        </section>



        <!-- 3. Featured Collection (الأقسام المميزة) -->

        <section id="featured" class="py-16 md:py-24 bg-gray-50">

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

                <h2 class="text-4xl font-bold text-center mb-12 text-black border-b border-black inline-block pb-1">NOCTIK Selections</h2>

                

                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

                    

                    <!-- Featured Item 1: Jacket (تم استبدال زر الذكاء الاصطناعي بزر "اشتري الآن") -->

                    <div class="col-span-1 md:col-span-2 rounded-lg overflow-hidden shadow-xl hover:shadow-2xl transition duration-500">

                        <!-- مكان الصورة الأولى -->

                        <div class="image-placeholder h-72 bg-gray-700">

                            <img

                                src="https://retired-blush-qc1tqhsben.edgeone.app/IMG_20251116_170007.jpg"

                                alt="Hand-Embroidered Jacket"

                                class="absolute inset-0 w-full h-full object-cover"

                                onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Featured Image 1 Placeholder'"

                            />

                            <!-- Fallback text for when image fails to load -->

                        </div>

                        <div class="p-6 bg-white">

                            <h3 class="text-xl font-bold mb-1">The Hand-Embroidered Jacket</h3>

                            <p class="text-gray-500 text-sm mb-4">Intricate details that tell a story of shadow and light.</p>

                            

                            <!-- New Buy Now Button -->

                            <a href="https://amzn.eu/d/4M2iHdK" target="_blank" class="mt-4 block text-center px-4 py-2 text-base font-bold rounded-full bg-black text-white hover:bg-gray-800 transition shadow-lg">

                                اشتري الآن

                            </a>

                        </div>

                    </div>



                    <!-- Featured Item 2: Shirt (تم استبدال زر الذكاء الاصطناعي بزر "اشتري الآن") -->

                    <div class="col-span-1 rounded-lg overflow-hidden shadow-xl hover:shadow-2xl transition duration-500">

                        <!-- مكان الصورة الثانية -->

                        <div class="image-placeholder h-72 bg-gray-900">

                            <img

                                src="https://bored-pink-fsxjzlrorc.edgeone.app/1761553172396.jpg"

                                alt="Midnight Silk Shirt"

                                class="absolute inset-0 w-full h-full object-cover"

                                onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Featured Image 2 Placeholder'"

                            />

                            <!-- Fallback text for when image fails to load -->

                        </div>

                        <div class="p-6 bg-white">

                            <h3 class="text-xl font-bold mb-1">The Midnight Silk Shirt</h3>

                            <p class="text-gray-500 text-sm mb-4">The fluidity of silk meets the touch of darkness.</p>



                            <!-- New Buy Now Button -->

                            <a href="https://amzn.eu/d/fnbWr7e" target="_blank" class="mt-4 block text-center px-4 py-2 text-base font-bold rounded-full bg-black text-white hover:bg-gray-800 transition shadow-lg">

                                اشتري الآن

                            </a>

                        </div>

                    </div>

                </div>

            </div>

        </section>



        <!-- 4. Brand Vision (رؤية العلامة التجارية) -->

        <section id="vision" class="py-20 md:py-28 bg-white">

            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">

                

                <!-- Text Content -->

                <div class="lg:order-1">

                    <h3 class="text-sm font-semibold uppercase text-gray-500 tracking-widest mb-3">Our Philosophy</h3>

                    <h2 class="text-4xl lg:text-5xl font-extrabold mb-6 text-black">

                        NOCTIK is not just clothing, it is a <span class="border-b-4 border-gray-400">statement</span>.

                    </h2>

                    <p class="text-lg text-gray-600 leading-relaxed mb-6">

                        We believe true elegance lies in simplicity and meticulous detail. Our collections are expertly designed to combine the comfort needed for daily life with the bold silhouette fit for the night. Every piece is a celebration of the mystery and inherent power within each individual.

                    </p>

                    <!-- تم تحديث الرابط ليوجه إلى صفحة story.html الجديدة -->

                    <a href="story.html" class="text-black font-bold hover:text-gray-600 transition border-b border-black pb-1">Read Our Full Story</a>

                </div>



                <!-- Vision Image Placeholder -->

                <div class="lg:order-2 rounded-xl overflow-hidden shadow-2xl">

                    <!-- مكان صورة رؤية العلامة التجارية -->

                    <div class="image-placeholder h-80 bg-gray-300 text-black">

                        <img

                            src="https://exotic-amethyst-dy5aivr5t4.edgeone.app/IMG_20251116_175945[1].jpg"

                            alt="Brand Vision Image"

                            class="absolute inset-0 w-full h-full object-cover"

                            onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Brand Vision Placeholder'"

                        />

                        <!-- Fallback text for when image fails to load -->

                    </div>

                </div>



            </div>

        </section>



        <!-- 5. Lookbook Gallery (معرض الصور المتحركة) -->

        <section id="lookbook" class="py-16 md:py-24 bg-gray-50">

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

                <h2 class="text-4xl font-bold text-center mb-16 text-black">The Collection's Art Gallery</h2>

                

                <div class="grid grid-cols-2 md:grid-cols-4 gap-6">

                    

                    <!-- Image 1 - (الجاكيت الشتوي) -->

                    <div class="tilt-container">

                        <!-- تم تحديث الرابط ليوجه إلى المتجر وفتح في نافذة جديدة -->

                        <a href="https://sites.google.com/view/noctik-streetweat-store/home" target="_blank" class="tilt-card block rounded-lg overflow-hidden h-96">

                            <div class="image-placeholder h-full bg-gray-900">

                                <img

                                    src="https://m.media-amazon.com/images/I/714gRNePlvL._AC_SX466_.jpg"

                                    alt="Black Winter Jacket"

                                    class="absolute inset-0 w-full h-full object-cover"

                                    onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Jacket - Link to Store';"

                                />

                                <!-- Fallback text (hidden by default) -->

                                <span class="image-placeholder-text hidden">Jacket - Link to Store</span>

                            </div>

                        </a>

                    </div>

                    

                    <!-- Image 2 - (الطقم الرياضي) -->

                    <div class="tilt-container">

                        <!-- تم تحديث الرابط ليوجه إلى المتجر وفتح في نافذة جديدة -->

                        <a href="https://sites.google.com/view/noctik-streetweat-store/home" target="_blank" class="tilt-card block rounded-lg overflow-hidden h-96">

                            <div class="image-placeholder h-full bg-gray-800">

                                <img

                                    src="https://m.media-amazon.com/images/I/41yMoWKZiIL._AC_SY550_.jpg"

                                    alt="Sportswear Set"

                                    class="absolute inset-0 w-full h-full object-cover"

                                    onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Sportswear - Link to Store';"

                                />

                                <span class="image-placeholder-text hidden">Sportswear - Link to Store</span>

                            </div>

                        </a>

                    </div>



                    <!-- Image 3 - (قميص الجرافيك) -->

                    <div class="tilt-container">

                        <!-- تم تحديث الرابط ليوجه إلى المتجر وفتح في نافذة جديدة -->

                        <a href="https://sites.google.com/view/noctik-streetweat-store/home" target="_blank" class="tilt-card block rounded-lg overflow-hidden h-96">

                            <div class="image-placeholder h-full bg-gray-700">

                                <img

                                    src="https://muddy-gray-aaqgrsshfi.edgeone.app/IMG_20251113_221234.jpg"

                                    alt="Graphic T-Shirt"

                                    class="absolute inset-0 w-full h-full object-cover"

                                    onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='T-Shirt - Link to Store';"

                                />

                                <span class="image-placeholder-text hidden">T-Shirt - Link to Store</span>

                            </div>

                        </a>

                    </div>

                    

                    <!-- Image 4 - (الهودي العصري) -->

                    <div class="tilt-container hidden md:block">

                        <!-- تم تحديث الرابط ليوجه إلى المتجر وفتح في نافذة جديدة -->

                        <a href="https://sites.google.com/view/noctik-streetweat-store/home" target="_blank" class="tilt-card block rounded-lg overflow-hidden h-96">

                            <div class="image-placeholder h-full bg-gray-600">

                                <img

                                    src="https://petite-amaranth-rhm4gysmvy.edgeone.app/IMG_20251027_202358.jpg"

                                    alt="Trendy Hoodie"

                                    class="absolute inset-0 w-full h-full object-cover"

                                    onerror="this.style.display='none'; this.closest('.image-placeholder').textContent='Hoodie - Link to Store';"

                                />

                                <span class="image-placeholder-text hidden">Hoodie - Link to Store</span>

                            </div>

                        </a>

                    </div>



                </div>



                <div class="text-center mt-12">

                    <!-- تم تحديث الرابط ليوجه إلى المتجر وفتح في نافذة جديدة -->

                    <a href="https://sites.google.com/view/noctik-streetweat-store/home" target="_blank" class="inline-block px-10 py-3 text-black text-lg font-bold rounded-full transition duration-300 border border-black hover:bg-black hover:text-white">

                        View Full Catalogue

                    </a>

                </div>

            </div>

        </section>



    </main>



    <!-- 6. Footer -->

    <footer id="footer" class="bg-black text-white py-12">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">

                

                <!-- Column 1: Logo and Description -->

                <div>

                    <h4 class="text-2xl noctik-logo mb-4 text-white">NOCTIK</h4>

                    <p class="text-gray-400 text-sm">Luxury streetwear that endures.</p>

                </div>



                <!-- Column 2: Store Links -->

                <div>

                    <h5 class="font-bold mb-4 border-b border-gray-700 pb-1">Store</h5>

                    <ul class="space-y-2 text-sm text-gray-400">

                        <li><a href="#" class="hover:text-white transition">New Arrivals</a></li>

                        <li><a href="#" class="hover:text-white transition">Men</a></li>

                        <li><a href="#" class="hover:text-white transition">Women</a></li>

                        <li><a href="#" class="hover:text-white transition">Sale</a></li>

                    </ul>

                </div>



                <!-- Column 3: Information and Services -->

                <div>

                    <h5 class="font-bold mb-4 border-b border-gray-700 pb-1">Customer Service</h5>

                    <ul class="space-y-2 text-sm text-gray-400">

                        <li><a href="#" class="hover:text-white transition">Shipping & Returns</a></li>

                        <li><a href="#" class="hover:text-white transition">FAQ</a></li>

                        <li><a href="#" class="hover:text-white transition">Privacy Policy</a></li>

                    </ul>

                </div>



                <!-- Column 4: Contact -->

                <div>

                    <h5 class="font-bold mb-4 border-b border-gray-700 pb-1">Contact Us</h5>

                    <p class="text-sm text-gray-400">

                        Email: info@noctik.com<br>

                        Phone: +123 456 7890

                    </p>

                    <div class="flex space-x-3 mt-4">

                        <!-- Social Icons (Placeholders) -->

                        <span class="text-gray-400 hover:text-white transition text-xl cursor-pointer">F</span>

                        <span class="text-gray-400 hover:text-white transition text-xl cursor-pointer">I</span>

                        <span class="text-gray-400 hover:text-white transition text-xl cursor-pointer">T</span>

                    </div>

                </div>

            </div>



            <div class="mt-12 border-t border-gray-700 pt-6 text-center text-xs text-gray-500">

                &copy; 2025 NOCTIK. All rights reserved.

            </div>

        </div>

    </footer>



    <!-- JavaScript for Tilt Effect and Smooth Scroll -->

    <script>

        document.addEventListener('DOMContentLoaded', () => {

            

            // ===================================================

            // 1. Tilt Effect Logic (تأثير الإمالة عند تمرير الماوس/اللمس)

            // ===================================================

            const tiltContainers = document.querySelectorAll('.tilt-container');



            tiltContainers.forEach(container => {

                const card = container.querySelector('.tilt-card');

                

                // Function to apply the 3D transform

                const applyTilt = (event) => {

                    const bounds = container.getBoundingClientRect();

                    // Handle both mouse and touch events

                    const clientX = event.clientX || (event.touches ? event.touches[0].clientX : 0);

                    const clientY = event.clientY || (event.touches ? event.touches[0].clientY : 0);

                    

                    if (!clientX || !clientY) return;



                    const x = clientX - bounds.left;

                    const y = clientY - bounds.top;



                    const halfWidth = bounds.width / 2;

                    const halfHeight = bounds.height / 2;



                    // Calculate rotation angles (Max 7 degrees)

                    const rotateY = (x - halfWidth) / halfWidth * 7;

                    const rotateX = (y - halfHeight) / halfHeight * -7;



                    card.style.transform = `scale(1.02) perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;

                };



                // Reset function

                const resetTilt = () => {

                    card.style.transform = 'scale(1) perspective(1000px) rotateX(0deg) rotateY(0deg)';

                };

                

                container.addEventListener('mousemove', applyTilt);

                container.addEventListener('touchmove', (e) => {

                    e.preventDefault();

                    applyTilt(e);

                });



                container.addEventListener('mouseleave', resetTilt);

                container.addEventListener('touchend', resetTilt);

                container.addEventListener('touchcancel', resetTilt);

            });



            // ===================================================

            // 2. Smooth Scrolling Logic (التمرير السلس للروابط الداخلية)

            // ===================================================

            const scrollLinks = document.querySelectorAll('a[href^="#"]');



            scrollLinks.forEach(link => {

                link.addEventListener('click', function(e) {

                    // Only prevent default if it's an internal link

                    const targetId = this.getAttribute('href');

                    const targetElement = document.querySelector(targetId);



                    if (targetElement) {

                        e.preventDefault();

                        targetElement.scrollIntoView({

                            behavior: 'smooth',

                            block: 'start'

                        });

                    }

                });

            });



        });

    </script>

</body>
