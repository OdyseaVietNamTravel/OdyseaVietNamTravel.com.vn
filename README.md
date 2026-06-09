# OdyseaVietNamTravel.com.vn
Đây là trang web hỗ trợ cho học phần mô phỏng doanh nghiệp, thực hiẹn bởi sinh viên trường Đại học Văn Lang
<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Odysea Việt Nam - Biển gọi, Mình đi!</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;1,400&family=Alex+Brush&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        odysea: {
                            dark: '#032B53',   /* Deep Navy */
                            blue: '#0E6BA8',   /* Active Sea Blue */
                            light: '#EAF2F8',  /* Soft Sky Blue background */
                            accent: '#00A896', /* Soft Teal Wave */
                            gold: '#D4AF37'    /* Elegant Gold details */
                        }
                    },
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        serif: ['"Playfair Display"', 'serif'],
                        script: ['"Alex Brush"', 'cursive']
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Wave animation & styling for absolute precision */
        .wave-bg {
            background: linear-gradient(135deg, #032B53 0%, #0E6BA8 50%, #00A896 100%);
        }
        .text-gradient {
            background: linear-gradient(to right, #032B53, #0E6BA8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .sidebar-active {
            background-color: rgba(14, 107, 168, 0.1);
            color: #0E6BA8;
            border-left: 4px solid #0E6BA8;
        }
        /* Custom scrollbar for premium look */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #0E6BA8;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #032B53;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 font-sans antialiased overflow-x-hidden">

    <!-- MOBILE MENU HEADER -->
    <header class="lg:hidden bg-odysea-dark text-white px-4 py-3 flex justify-between items-center sticky top-0 z-50 shadow-md">
        <div class="flex items-center space-x-3">
            <!-- Simplified Logo for Mobile -->
            <svg class="w-8 h-8" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="50" cy="45" r="30" stroke="white" stroke-width="8" stroke-linecap="round" fill="none" />
                <path d="M20 65 C 30 55, 45 55, 55 65 C 65 75, 80 65, 85 60" stroke="#00A896" stroke-width="6" stroke-linecap="round" fill="none" />
                <path d="M25 75 C 35 68, 45 68, 55 75 C 65 82, 75 75, 80 70" stroke="#EAF2F8" stroke-width="4" stroke-linecap="round" fill="none" />
            </svg>
            <div>
                <span class="font-bold tracking-wider text-sm block">ODYSEA TRAVEL</span>
                <span class="font-script text-odysea-accent text-xs">Biển gọi - Mình đi!</span>
            </div>
        </div>
        <button id="mobileMenuBtn" class="text-white text-2xl focus:outline-none hover:text-odysea-accent transition duration-200">
            <i class="fa-solid fa-bars"></i>
        </button>
    </header>

    <!-- MAIN CONTAINER (LEFT SIDEBAR + RIGHT CONTENT) -->
    <div class="flex min-h-screen relative">
        
        <!-- SIDEBAR (LEFT TOOLBAR) -->
        <aside id="sidebar" class="fixed inset-y-0 left-0 z-40 w-72 bg-white border-r border-gray-100 shadow-2xl lg:shadow-none flex flex-col justify-between transform -translate-x-full lg:translate-x-0 transition-transform duration-300 ease-in-out">
            <div>
                <!-- SIDEBAR LOGO CONTAINER -->
                <div class="p-6 text-center border-b border-gray-100 relative">
                    <!-- Close button for mobile -->
                    <button id="closeSidebarBtn" class="lg:hidden absolute top-4 right-4 text-gray-400 hover:text-gray-600">
                        <i class="fa-solid fa-xmark text-xl"></i>
                    </button>
                    
                    <!-- HIGH FIDELITY SVG LOGO (Recreated from upload) -->
                    <div class="flex flex-col items-center justify-center">
                        <svg class="w-24 h-24 mb-2 drop-shadow-md" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <!-- Outer Elegant Stylized Circle "O" -->
                            <defs>
                                <linearGradient id="blueGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                                    <stop offset="0%" stop-color="#032B53" />
                                    <stop offset="50%" stop-color="#0E6BA8" />
                                    <stop offset="100%" stop-color="#00A896" />
                                </linearGradient>
                            </defs>
                            <!-- Elegant "O" Letter -->
                            <path d="M60,15 C83.5,15 101,31.5 101,55 C101,63.5 98,71.5 93,78" stroke="url(#blueGradient)" stroke-width="10" stroke-linecap="round" fill="none"/>
                            <path d="M60,15 C36.5,15 19,31.5 19,55 C19,63.5 22,71.5 27,78" stroke="url(#blueGradient)" stroke-width="10" stroke-linecap="round" fill="none"/>
                            
                            <!-- Master Wave Graphic intersecting the base of O -->
                            <path d="M15,82 C30,68 48,68 63,82 C78,96 95,85 105,75" stroke="#00A896" stroke-width="7" stroke-linecap="round" fill="none" />
                            <path d="M22,91 C35,80 50,80 63,91 C76,102 90,92 100,83" stroke="#0E6BA8" stroke-width="5" stroke-linecap="round" fill="none" />
                            <path d="M32,98 C42,90 54,90 64,98 C74,106 84,98 90,92" stroke="#EAF2F8" stroke-width="3" stroke-linecap="round" fill="none" />
                        </svg>
                        
                        <!-- Typography -->
                        <h1 class="text-odysea-dark text-xl font-bold tracking-[0.2em] font-sans">ODYSEA</h1>
                        <p class="text-xs text-gray-500 font-semibold tracking-[0.4em] uppercase -mt-0.5">TRAVEL</p>
                        
                        <!-- Slogan in cursive handwriting style -->
                        <p class="font-script text-odysea-blue text-2xl mt-1 select-none">Biển gọi - Mình đi!</p>
                    </div>
                </div>

                <!-- NAVIGATION LINKS -->
                <nav class="mt-8 px-4 space-y-2">
                    <a href="#gioi-thieu" class="nav-link flex items-center space-x-3 px-4 py-3 rounded-xl font-medium text-gray-600 hover:bg-gray-50 hover:text-odysea-blue transition duration-200 sidebar-active">
                        <i class="fa-solid fa-compass text-lg"></i>
                        <span>Giới thiệu</span>
                    </a>
                    <a href="#dich-vu" class="nav-link flex items-center space-x-3 px-4 py-3 rounded-xl font-medium text-gray-600 hover:bg-gray-50 hover:text-odysea-blue transition duration-200">
                        <i class="fa-solid fa-ship text-lg"></i>
                        <span>Dịch vụ lữ hành</span>
                    </a>
                    <a href="#lien-he" class="nav-link flex items-center space-x-3 px-4 py-3 rounded-xl font-medium text-gray-600 hover:bg-gray-50 hover:text-odysea-blue transition duration-200">
                        <i class="fa-solid fa-envelope-open-text text-lg"></i>
                        <span>Liên hệ</span>
                    </a>
                </nav>
            </div>

            <!-- SIDEBAR FOOTER (CONTACT INFO & SOCIAL) -->
            <div class="p-6 border-t border-gray-100 bg-gray-50 rounded-b-2xl">
                <div class="space-y-3 text-xs text-gray-500">
                    <div class="flex items-start space-x-2">
                        <i class="fa-solid fa-location-dot text-odysea-blue mt-0.5"></i>
                        <span>69/68 Đặng Thùy Trâm, P. An Nhơn, TP. Hồ Chí Minh</span>
                    </div>
                    <div class="flex items-center space-x-2">
                        <i class="fa-solid fa-phone text-odysea-blue"></i>
                        <span>028 8490 9999</span>
                    </div>
                </div>
                <!-- Social media -->
                <div class="flex justify-around mt-4 pt-4 border-t border-gray-200 text-gray-400">
                    <a href="#" class="hover:text-odysea-blue transition-colors"><i class="fa-brands fa-facebook text-lg"></i></a>
                    <a href="#" class="hover:text-odysea-blue transition-colors"><i class="fa-brands fa-instagram text-lg"></i></a>
                    <a href="#" class="hover:text-odysea-blue transition-colors"><i class="fa-brands fa-youtube text-lg"></i></a>
                    <a href="#" class="hover:text-odysea-blue transition-colors"><i class="fa-brands fa-tiktok text-lg"></i></a>
                </div>
            </div>
        </aside>

        <!-- BACKDROP FOR MOBILE SIDEBAR -->
        <div id="sidebarBackdrop" class="fixed inset-0 bg-black/40 z-30 hidden lg:hidden transition-opacity duration-300"></div>

        <!-- MAIN CONTENT AREA (RIGHT SIDE) -->
        <main class="flex-1 min-h-screen lg:ml-72 bg-white pb-16">

            <!-- HIGH-FIDELITY MAIN BANNER (As Requested: Recreates Banner 1) -->
            <section class="relative w-full overflow-hidden wave-bg text-white shadow-lg">
                <!-- Decorative Top Sunbeam and Lighthouse backdrop simulated with beautiful assets -->
                <div class="absolute inset-0 bg-cover bg-center mix-blend-overlay opacity-30" style="background-image: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1920&q=80');"></div>
                
                <!-- Sunrays Effect -->
                <div class="absolute top-0 right-0 w-96 h-96 bg-yellow-200/10 rounded-full blur-3xl pointer-events-none"></div>

                <!-- Main Grid Layout inside Banner matching the visual weight of upload 1 -->
                <div class="relative max-w-7xl mx-auto px-6 py-12 lg:py-20 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    
                    <!-- Left Section: Text Content & Brand Logo -->
                    <div class="lg:col-span-6 space-y-6">
                        <!-- Tiny badge -->
                        <div class="inline-flex items-center space-x-2 bg-white/10 backdrop-blur-md px-3 py-1.5 rounded-full border border-white/20 text-xs tracking-wider uppercase font-semibold">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            <span>Chào Mừng Đến Với Trải Nghiệm Việt Nam</span>
                        </div>
                        
                        <!-- Company Header Name matching banner text style -->
                        <div>
                            <h2 class="text-xs lg:text-sm font-bold tracking-widest text-odysea-light/90 uppercase border-b border-white/20 pb-2 inline-block">CÔNG TY TNHH DU LỊCH ODYSEA VIỆT NAM</h2>
                            <h3 class="text-4xl lg:text-6xl font-extrabold tracking-tight mt-4 leading-tight font-serif drop-shadow-md">
                                Khám phá <br class="hidden lg:block"/>
                                <span class="text-emerald-300">Hành Trình Việt</span>
                            </h3>
                        </div>

                        <!-- Brand Slogan from image -->
                        <div class="flex items-center space-x-4">
                            <span class="h-px w-12 bg-white/40"></span>
                            <span class="font-script text-emerald-300 text-3xl lg:text-4xl drop-shadow-md">Biển gọi - Mình đi!</span>
                            <span class="h-px w-12 bg-white/40"></span>
                        </div>

                        <!-- Mini Contacts directly in banner for convenience -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4 text-sm bg-black/10 p-4 rounded-2xl backdrop-blur-sm border border-white/10">
                            <div class="flex items-center space-x-3">
                                <span class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-emerald-300">
                                    <i class="fa-solid fa-location-dot"></i>
                                </span>
                                <span class="text-xs text-gray-200">Đặng Thùy Trâm, TP. HCM</span>
                            </div>
                            <div class="flex items-center space-x-3">
                                <span class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-emerald-300">
                                    <i class="fa-solid fa-phone"></i>
                                </span>
                                <span class="text-xs text-gray-200">+84 844 091 999</span>
                            </div>
                            <div class="flex items-center space-x-3 sm:col-span-2">
                                <span class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-emerald-300">
                                    <i class="fa-solid fa-globe"></i>
                                </span>
                                <span class="text-xs text-gray-200 font-medium">www.odyseavietnam.com.vn</span>
                            </div>
                        </div>
                    </div>

                    <!-- Right Section: Scenic Mockup reflecting the Lighthouse, Sailboats, and Vietnamese flag in the photo -->
                    <div class="lg:col-span-6 relative flex justify-center">
                        <div class="relative w-full max-w-lg aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl border-4 border-white/20 group">
                            <!-- Premium Scenery Image representing Halong Bay / Vietnamese Sea from the banner -->
                            <img src="https://images.unsplash.com/photo-1524492412937-b28074a5d7da?auto=format&fit=crop&w=800&q=80" alt="Hạ Long Bay" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700">
                            
                            <!-- Overlay gradients for artistic feel -->
                            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent"></div>

                            <!-- Decorative sailboat icon or floating badge -->
                            <div class="absolute top-4 left-4 bg-white/90 backdrop-blur-md px-3 py-2 rounded-2xl text-odysea-dark flex items-center space-x-2 shadow-lg">
                                <i class="fa-solid fa-ship text-odysea-blue animate-bounce"></i>
                                <span class="text-xs font-bold">Du thuyền Odysea</span>
                            </div>

                            <!-- Simulated Vietnam Lighthouse / Flag badge -->
                            <div class="absolute bottom-4 right-4 bg-red-600 text-white px-3 py-2 rounded-2xl flex items-center space-x-2 shadow-lg">
                                <div class="w-5 h-5 bg-yellow-400 flex items-center justify-center rounded-sm font-bold text-red-600 text-[10px] shadow-sm">
                                    ★
                                </div>
                                <span class="text-xs font-bold uppercase tracking-wider">Hải Đăng Tổ Quốc</span>
                            </div>
                        </div>

                        <!-- Background floating graphic circles -->
                        <div class="absolute -bottom-6 -left-6 w-24 h-24 bg-teal-400/20 rounded-full blur-xl"></div>
                        <div class="absolute -top-6 -right-6 w-32 h-32 bg-blue-400/20 rounded-full blur-xl"></div>
                    </div>
                </div>

                <!-- Bottom curved wave divider to transition gracefully into content -->
                <div class="absolute bottom-0 left-0 right-0 w-full overflow-hidden leading-[0]">
                    <svg viewBox="0 0 1200 120" preserveAspectRatio="none" class="relative block w-full h-12 lg:h-20 text-white fill-current">
                        <path d="M985.66,92.83C906.67,72,823.78,31,743.84,14.19c-82.26-17.34-168.06-16.33-250.45.39-57.84,11.73-114,31.07-172,41.86A600.21,600.21,0,0,1,0,27.35V120H1200V95.8C1130.5,108.6,1057.4,105.6,985.66,92.83Z"></path>
                    </svg>
                </div>
            </section>


            <!-- GIỚI THIỆU SECTION -->
            <section id="gioi-thieu" class="py-16 px-6 lg:px-12 max-w-7xl mx-auto scroll-mt-20">
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="text-sm font-bold text-odysea-blue uppercase tracking-widest block mb-2">Về Chúng Tôi</span>
                    <h2 class="text-3xl lg:text-4xl font-extrabold text-odysea-dark font-serif">Khát Vọng Kiến Tạo Hành Trình Độc Bản</h2>
                    <div class="w-24 h-1 bg-odysea-accent mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                    
                    <!-- Text Story -->
                    <div class="space-y-6">
                        <h3 class="text-2xl font-bold text-odysea-dark">Công Ty TNHH Du Lịch Odysea Việt Nam</h3>
                        <p class="text-gray-600 leading-relaxed">
                            Khởi nguồn từ tình yêu cháy bỏng với đại dương bát ngát và những dải cát trắng tuyệt mỹ của dải đất hình chữ S, 
                            <strong class="text-odysea-blue">Odysea Việt Nam</strong> tự hào là người bạn đồng hành tin cậy trên hành trình chinh phục những nẻo đường biển đảo quê hương. 
                            Chúng tôi luôn nỗ lực không ngừng để tạo nên những hải trình đặc sắc, đưa bạn chạm tới vẻ đẹp tinh khôi nhất của thiên nhiên.
                        </p>
                        <p class="text-gray-600 leading-relaxed">
                            Với triết lý dịch vụ từ trái tim và câu khẩu hiệu bất hủ <span class="font-script text-odysea-blue text-2xl font-semibold">"Biển gọi - Mình đi!"</span>, 
                            chúng tôi tin rằng mỗi chuyến đi không chỉ đơn thuần là sự dịch chuyển không gian, mà còn là một cuốn nhật ký đầy cảm xúc, 
                            đáp lại lời vẫy gọi nguyên sơ tràn đầy năng lượng tươi mát từ biển cả.
                        </p>

                        <!-- Highlight metrics -->
                        <div class="grid grid-cols-3 gap-6 pt-6 border-t border-gray-100">
                            <div>
                                <span class="block text-3xl font-extrabold text-odysea-blue">15K+</span>
                                <span class="text-xs text-gray-500 uppercase tracking-wider font-semibold">Khách hàng hài lòng</span>
                            </div>
                            <div>
                                <span class="block text-3xl font-extrabold text-odysea-accent">50+</span>
                                <span class="text-xs text-gray-500 uppercase tracking-wider font-semibold">Tours biển đảo biệt lập</span>
                            </div>
                            <div>
                                <span class="block text-3xl font-extrabold text-odysea-dark">99%</span>
                                <span class="text-xs text-gray-500 uppercase tracking-wider font-semibold">Đánh giá 5 sao</span>
                            </div>
                        </div>
                    </div>

                    <!-- Visual Grid -->
                    <div class="grid grid-cols-2 gap-4 relative">
                        <div class="space-y-4">
                            <div class="rounded-3xl overflow-hidden shadow-md">
                                <img src="https://images.unsplash.com/photo-1506929562872-bb421503ef21?auto=format&fit=crop&w=400&q=80" alt="Bãi biển hoang sơ" class="w-full object-cover h-48 hover:scale-105 transition duration-500">
                            </div>
                            <div class="rounded-3xl overflow-hidden shadow-md bg-odysea-dark text-white p-6 flex flex-col justify-between h-48">
                                <i class="fa-solid fa-anchor text-3xl text-emerald-300"></i>
                                <p class="text-sm font-semibold leading-snug">Dịch vụ vận chuyển và du thuyền sang trọng chuẩn quốc tế.</p>
                            </div>
                        </div>
                        <div class="space-y-4 pt-8">
                            <div class="rounded-3xl overflow-hidden shadow-md bg-odysea-blue text-white p-6 flex flex-col justify-between h-48">
                                <i class="fa-solid fa-shield-halved text-3xl text-yellow-300"></i>
                                <p class="text-sm font-semibold leading-snug">An toàn tuyệt đối cho mọi chuyến đi là cam kết cao nhất của chúng tôi.</p>
                            </div>
                            <div class="rounded-3xl overflow-hidden shadow-md">
                                <img src="https://images.unsplash.com/photo-1544735716-392fe2489ffa?auto=format&fit=crop&w=400&q=80" alt="Du khách trên tàu" class="w-full object-cover h-48 hover:scale-105 transition duration-500">
                            </div>
                        </div>
                        
                        <!-- Decorative element -->
                        <div class="absolute -z-10 -right-4 -bottom-4 w-32 h-32 bg-teal-50 rounded-full"></div>
                    </div>

                </div>
            </section>


            <!-- DỊCH VỤ LỮ HÀNH SECTION -->
            <section id="dich-vu" class="py-16 bg-gray-50 px-6 lg:px-12 scroll-mt-20">
                <div class="max-w-7xl mx-auto">
                    <div class="text-center max-w-3xl mx-auto mb-16">
                        <span class="text-sm font-bold text-odysea-blue uppercase tracking-widest block mb-2">Dịch Vụ Của Odysea</span>
                        <h2 class="text-3xl lg:text-4xl font-extrabold text-odysea-dark font-serif">Hải Trình Kỳ Thú Đang Chờ Bạn</h2>
                        <div class="w-24 h-1 bg-odysea-accent mx-auto mt-4 rounded-full"></div>
                    </div>

                    <!-- Services Grid -->
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                        
                        <!-- Service Item 1 -->
                        <div class="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 flex flex-col justify-between group">
                            <div>
                                <div class="relative h-60 overflow-hidden">
                                    <img src="https://images.unsplash.com/photo-1567899378494-47b22a2ae96a?auto=format&fit=crop&w=600&q=80" alt="Tour du thuyền hạng sang" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                                    <span class="absolute top-4 right-4 bg-odysea-dark text-white text-xs font-bold px-3 py-1.5 rounded-full uppercase tracking-wider">Bán chạy nhất</span>
                                </div>
                                <div class="p-6">
                                    <div class="flex items-center space-x-2 text-odysea-accent text-sm font-bold mb-2">
                                        <i class="fa-solid fa-ranking-star"></i>
                                        <span>Luxury Tour</span>
                                    </div>
                                    <h3 class="text-xl font-bold text-odysea-dark mb-3">Hải Trình Du Thuyền 5 Sao</h3>
                                    <p class="text-gray-500 text-sm leading-relaxed">
                                        Thưởng ngoạn hoàng hôn biển trên du thuyền sang trọng bậc nhất, phục vụ ẩm thực Á-Âu thượng hạng cùng âm nhạc du dương.
                                    </p>
                                </div>
                            </div>
                            <div class="p-6 pt-0">
                                <hr class="border-gray-100 mb-4" />
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-gray-400">Giá chỉ từ</span>
                                    <span class="text-lg font-extrabold text-odysea-blue">2.890.000đ / Khách</span>
                                </div>
                                <button onclick="openBookingModal('Hải Trình Du Thuyền 5 Sao')" class="w-full mt-4 bg-odysea-blue hover:bg-odysea-dark text-white py-3 rounded-2xl font-bold transition duration-200 shadow-md">Đăng ký ngay</button>
                            </div>
                        </div>

                        <!-- Service Item 2 -->
                        <div class="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 flex flex-col justify-between group">
                            <div>
                                <div class="relative h-60 overflow-hidden">
                                    <img src="https://images.unsplash.com/photo-1504280390367-361c6d9f38f4?auto=format&fit=crop&w=600&q=80" alt="Khám phá biển đảo hoang sơ" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                                    <span class="absolute top-4 right-4 bg-emerald-500 text-white text-xs font-bold px-3 py-1.5 rounded-full uppercase tracking-wider">Phiêu lưu</span>
                                </div>
                                <div class="p-6">
                                    <div class="flex items-center space-x-2 text-odysea-accent text-sm font-bold mb-2">
                                        <i class="fa-solid fa-mask-snorkel"></i>
                                        <span>Island Explorer</span>
                                    </div>
                                    <h3 class="text-xl font-bold text-odysea-dark mb-3">Khám Phá Đảo Hoang Kỳ Vĩ</h3>
                                    <p class="text-gray-500 text-sm leading-relaxed">
                                        Lặn ngắm san hô tự nhiên tại các vùng vịnh biệt lập, cắm trại lãng mạn bên bờ cát và trải nghiệm câu cá, câu mực đêm cùng ngư dân bản địa.
                                    </p>
                                </div>
                            </div>
                            <div class="p-6 pt-0">
                                <hr class="border-gray-100 mb-4" />
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-gray-400">Giá chỉ từ</span>
                                    <span class="text-lg font-extrabold text-odysea-blue">1.490.000đ / Khách</span>
                                </div>
                                <button onclick="openBookingModal('Khám Phá Đảo Hoang Kỳ Vĩ')" class="w-full mt-4 bg-odysea-blue hover:bg-odysea-dark text-white py-3 rounded-2xl font-bold transition duration-200 shadow-md">Đăng ký ngay</button>
                            </div>
                        </div>

                        <!-- Service Item 3 -->
                        <div class="bg-white rounded-3xl overflow-hidden shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 flex flex-col justify-between group">
                            <div>
                                <div class="relative h-60 overflow-hidden">
                                    <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=600&q=80" alt="Teambuilding bãi biển" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                                    <span class="absolute top-4 right-4 bg-amber-500 text-white text-xs font-bold px-3 py-1.5 rounded-full uppercase tracking-wider">Doanh nghiệp</span>
                                </div>
                                <div class="p-6">
                                    <div class="flex items-center space-x-2 text-odysea-accent text-sm font-bold mb-2">
                                        <i class="fa-solid fa-people-group"></i>
                                        <span>Corporate MICE</span>
                                    </div>
                                    <h3 class="text-xl font-bold text-odysea-dark mb-3">Teambuilding & Sự Kiện Biển</h3>
                                    <p class="text-gray-500 text-sm leading-relaxed">
                                        Thiết kế chương trình sự kiện, ngày hội gia đình và chuỗi hoạt động gắn kết tập thể sáng tạo ngay trên bãi cát vàng tuyệt đẹp.
                                    </p>
                                </div>
                            </div>
                            <div class="p-6 pt-0">
                                <hr class="border-gray-100 mb-4" />
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-gray-400">Giá chỉ từ</span>
                                    <span class="text-lg font-extrabold text-odysea-blue">Liên hệ báo giá</span>
                                </div>
                                <button onclick="openBookingModal('Teambuilding & Sự Kiện Biển')" class="w-full mt-4 bg-odysea-blue hover:bg-odysea-dark text-white py-3 rounded-2xl font-bold transition duration-200 shadow-md">Yêu cầu báo giá</button>
                            </div>
                        </div>

                    </div>
                </div>
            </section>


            <!-- LIÊN HỆ SECTION -->
            <section id="lien-he" class="py-16 px-6 lg:px-12 max-w-7xl mx-auto scroll-mt-20">
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="text-sm font-bold text-odysea-blue uppercase tracking-widest block mb-2">Kết Nối Với Chúng Tôi</span>
                    <h2 class="text-3xl lg:text-4xl font-extrabold text-odysea-dark font-serif">Khởi Đầu Hành Trình Của Bạn</h2>
                    <div class="w-24 h-1 bg-odysea-accent mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
                    
                    <!-- Contact details -->
                    <div class="lg:col-span-5 space-y-8">
                        <div>
                            <h3 class="text-xl font-bold text-odysea-dark mb-4">Thông tin liên hệ chính thức</h3>
                            <p class="text-gray-500 text-sm leading-relaxed">
                                Đừng ngần ngại liên lạc với Odysea Travel để nhận tư vấn và thiết kế hải trình riêng biệt hoàn toàn miễn phí. Đội ngũ tư vấn viên của chúng tôi hoạt động 24/7 luôn sẵn sàng hỗ trợ bạn.
                            </p>
                        </div>

                        <div class="space-y-6">
                            <!-- Address -->
                            <div class="flex items-start space-x-4">
                                <div class="w-12 h-12 rounded-2xl bg-odysea-light text-odysea-blue flex items-center justify-center flex-shrink-0 text-xl shadow-inner">
                                    <i class="fa-solid fa-map-location-dot"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-gray-700 text-sm">Văn phòng chính</h4>
                                    <p class="text-gray-600 text-sm mt-1">69/68 Đặng Thùy Trâm, Phường An Nhơn, Thành phố Hồ Chí Minh, Việt Nam.</p>
                                </div>
                            </div>

                            <!-- Phone -->
                            <div class="flex items-start space-x-4">
                                <div class="w-12 h-12 rounded-2xl bg-odysea-light text-odysea-blue flex items-center justify-center flex-shrink-0 text-xl shadow-inner">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-gray-700 text-sm">Điện thoại / Hotline</h4>
                                    <p class="text-gray-600 text-sm mt-1">028 8490 9999 / +84 844 091 999</p>
                                </div>
                            </div>

                            <!-- Website -->
                            <div class="flex items-start space-x-4">
                                <div class="w-12 h-12 rounded-2xl bg-odysea-light text-odysea-blue flex items-center justify-center flex-shrink-0 text-xl shadow-inner">
                                    <i class="fa-solid fa-earth-americas"></i>
                                </div>
                                <div>
                                    <h4 class="font-bold text-gray-700 text-sm">Cổng thông tin điện tử</h4>
                                    <p class="text-gray-600 text-sm mt-1 hover:text-odysea-blue transition-colors">
                                        <a href="https://www.odyseavietnam.com.vn" target="_blank">www.odyseavietnam.com.vn</a>
                                    </p>
                                </div>
                            </div>
                        </div>

                        <!-- Mini Map Visual -->
                        <div class="rounded-3xl overflow-hidden border border-gray-200 shadow-md relative aspect-video bg-gray-100 flex items-center justify-center text-center p-4">
                            <!-- Simulating Google Map visual -->
                            <div class="absolute inset-0 bg-cover bg-center opacity-40 filter grayscale" style="background-image: url('https://images.unsplash.com/photo-1524661135-423995f22d0b?auto=format&fit=crop&w=600&q=80');"></div>
                            <div class="relative z-10 space-y-2">
                                <i class="fa-solid fa-location-crosshairs text-3xl text-odysea-blue animate-pulse"></i>
                                <p class="font-bold text-odysea-dark text-xs">Vị trí Odysea Travel Hồ Chí Minh</p>
                                <span class="text-[10px] text-gray-500 block">69/68 Đặng Thùy Trâm, P. An Nhơn, TP. HCM</span>
                                <a href="https://maps.google.com" target="_blank" class="inline-block mt-2 text-[10px] bg-odysea-blue hover:bg-odysea-dark text-white px-3 py-1.5 rounded-full font-bold shadow transition">Xem Google Map</a>
                            </div>
                        </div>
                    </div>

                    <!-- Contact Form Box -->
                    <div class="lg:col-span-7 bg-white border border-gray-100 shadow-xl rounded-3xl p-8 lg:p-10 relative overflow-hidden">
                        <!-- Decorative top gradient bar -->
                        <div class="absolute top-0 left-0 right-0 h-2 wave-bg"></div>

                        <h3 class="text-xl font-bold text-odysea-dark mb-2">Gửi lời vẫy gọi tới chúng tôi!</h3>
                        <p class="text-gray-400 text-xs mb-6">Chúng tôi sẽ phản hồi trong vòng tối đa 30 phút làm việc.</p>

                        <form id="contactForm" class="space-y-5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div class="space-y-1">
                                    <label class="text-xs font-semibold text-gray-500 uppercase">Họ và tên *</label>
                                    <input type="text" id="contactName" required placeholder="Nguyễn Văn A" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-odysea-blue transition duration-200 text-sm">
                                </div>
                                <div class="space-y-1">
                                    <label class="text-xs font-semibold text-gray-500 uppercase">Số điện thoại *</label>
                                    <input type="tel" id="contactPhone" required placeholder="0901234567" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-odysea-blue transition duration-200 text-sm">
                                </div>
                            </div>

                            <div class="space-y-1">
                                <label class="text-xs font-semibold text-gray-500 uppercase">Địa chỉ Email</label>
                                <input type="email" id="contactEmail" placeholder="email@viethanh.com" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-odysea-blue transition duration-200 text-sm">
                            </div>

                            <div class="space-y-1">
                                <label class="text-xs font-semibold text-gray-500 uppercase">Chuyến đi bạn quan tâm</label>
                                <select id="contactTourType" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-odysea-blue transition duration-200 text-sm text-gray-600 bg-white">
                                    <option value="Hải Trình Du Thuyền 5 Sao">Hải Trình Du Thuyền 5 Sao</option>
                                    <option value="Khám Phá Đảo Hoang Kỳ Vĩ">Khám Phá Đảo Hoang Kỳ Vĩ</option>
                                    <option value="Teambuilding & Sự Kiện Biển">Teambuilding & Sự Kiện Biển</option>
                                    <option value="Khác">Dịch vụ yêu cầu riêng biệt</option>
                                </select>
                            </div>

                            <div class="space-y-1">
                                <label class="text-xs font-semibold text-gray-500 uppercase">Nội dung tin nhắn / Yêu cầu đặc biệt</label>
                                <textarea id="contactMessage" rows="4" placeholder="Tôi muốn đặt tour vào cuối tuần tới..." class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:border-odysea-blue transition duration-200 text-sm resize-none"></textarea>
                            </div>

                            <button type="submit" class="w-full wave-bg hover:opacity-90 text-white font-bold py-4 rounded-xl shadow-md transition duration-200 flex items-center justify-center space-x-2">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>Gửi Thông Tin Yêu Cầu</span>
                            </button>
                        </form>
                    </div>

                </div>
            </section>

        </main>
    </div>

    <!-- BOOKING MODAL (TỐI ƯU HƠN THAY VÌ DÙNG BROWSER ALERT) -->
    <div id="bookingModal" class="fixed inset-0 z-50 flex items-center justify-center hidden p-4">
        <!-- Modal Backdrop -->
        <div class="fixed inset-0 bg-black/60 backdrop-blur-sm" onclick="closeBookingModal()"></div>
        
        <!-- Modal Box -->
        <div class="bg-white rounded-3xl max-w-md w-full relative z-10 shadow-2xl border border-gray-100 overflow-hidden transform scale-95 transition-transform duration-300">
            <!-- Header bar with wave pattern -->
            <div class="wave-bg text-white px-6 py-4 flex justify-between items-center">
                <h4 class="font-bold text-lg"><i class="fa-solid fa-ship mr-2"></i>Đặt Chuyến Đi</h4>
                <button onclick="closeBookingModal()" class="text-white hover:text-emerald-300 transition-colors"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>
            
            <div class="p-6 space-y-4">
                <p class="text-gray-500 text-xs">Bạn đang lựa chọn:</p>
                <div class="bg-odysea-light border border-odysea-blue/20 p-3 rounded-xl">
                    <span id="modalTourName" class="font-extrabold text-odysea-dark text-sm">Hải Trình Du Thuyền 5 Sao</span>
                </div>

                <form id="modalForm" class="space-y-3">
                    <div class="space-y-1">
                        <label class="text-[10px] font-bold text-gray-400 uppercase">Họ và tên của bạn</label>
                        <input type="text" required id="modalName" placeholder="Nguyễn Văn A" class="w-full px-3 py-2 rounded-lg border border-gray-200 focus:outline-none focus:border-odysea-blue text-xs">
                    </div>
                    <div class="space-y-1">
                        <label class="text-[10px] font-bold text-gray-400 uppercase">Số điện thoại liên hệ</label>
                        <input type="tel" required id="modalPhone" placeholder="0901234567" class="w-full px-3 py-2 rounded-lg border border-gray-200 focus:outline-none focus:border-odysea-blue text-xs">
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-gray-400 uppercase">Số lượng khách</label>
                            <input type="number" min="1" value="1" required id="modalGuests" class="w-full px-3 py-2 rounded-lg border border-gray-200 focus:outline-none focus:border-odysea-blue text-xs">
                        </div>
                        <div class="space-y-1">
                            <label class="text-[10px] font-bold text-gray-400 uppercase">Ngày đi mong muốn</label>
                            <input type="date" required id="modalDate" class="w-full px-3 py-2 rounded-lg border border-gray-200 focus:outline-none focus:border-odysea-blue text-xs text-gray-600">
                        </div>
                    </div>

                    <button type="submit" class="w-full bg-odysea-blue hover:bg-odysea-dark text-white font-bold py-3 rounded-xl text-sm transition mt-4">Xác nhận gửi đăng ký</button>
                </form>
            </div>
        </div>
    </div>

    <!-- SUCCESS ALERT POPUP BOX -->
    <div id="successBox" class="fixed top-6 right-6 z-50 bg-white border-l-4 border-emerald-500 shadow-2xl p-4 rounded-xl flex items-center space-x-4 max-w-sm transform translate-x-[120%] transition-transform duration-300 ease-out hidden">
        <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-500 flex items-center justify-center flex-shrink-0">
            <i class="fa-solid fa-circle-check text-xl"></i>
        </div>
        <div>
            <h5 class="font-bold text-gray-800 text-sm">Gửi thành công!</h5>
            <p id="successBoxMessage" class="text-xs text-gray-500 mt-0.5">Yêu cầu của bạn đã được tiếp nhận thành công.</p>
        </div>
    </div>


    <!-- JAVASCRIPT FOR DYNAMIC INTERACTIONS -->
    <script>
        // DOM Elements
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const closeSidebarBtn = document.getElementById('closeSidebarBtn');
        const sidebar = document.getElementById('sidebar');
        const sidebarBackdrop = document.getElementById('sidebarBackdrop');
        const navLinks = document.querySelectorAll('.nav-link');
        
        // Mobile Sidebar Toggles
        function openSidebar() {
            sidebar.classList.remove('-translate-x-full');
            sidebarBackdrop.classList.remove('hidden');
        }
        
        function closeSidebar() {
            sidebar.classList.add('-translate-x-full');
            sidebarBackdrop.classList.add('hidden');
        }

        mobileMenuBtn.addEventListener('click', openSidebar);
        closeSidebarBtn.addEventListener('click', closeSidebar);
        sidebarBackdrop.addEventListener('click', closeSidebar);

        // Sidebar link active state on click
        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                // Remove active classes
                navLinks.forEach(l => l.classList.remove('sidebar-active'));
                
                // Add to current
                link.classList.add('sidebar-active');
                
                // Close mobile menu if open
                closeSidebar();
            });
        });

        // Auto Active state on Scroll (Intersection Observer)
        const sections = document.querySelectorAll('section[id]');
        window.addEventListener('scroll', () => {
            let current = '';
            const scrollY = window.pageYOffset;
            
            sections.forEach(section => {
                const sectionHeight = section.offsetHeight;
                const sectionTop = section.offsetTop - 120;
                const sectionId = section.getAttribute('id');
                
                if (scrollY > sectionTop && scrollY <= sectionTop + sectionHeight) {
                    current = sectionId;
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('sidebar-active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('sidebar-active');
                }
            });
        });

        // Booking Modal Management
        const bookingModal = document.getElementById('bookingModal');
        const modalTourName = document.getElementById('modalTourName');
        const modalForm = document.getElementById('modalForm');

        function openBookingModal(tourName) {
            modalTourName.textContent = tourName;
            bookingModal.classList.remove('hidden');
            setTimeout(() => {
                bookingModal.querySelector('.max-w-md').classList.remove('scale-95');
            }, 10);
        }

        function closeBookingModal() {
            bookingModal.querySelector('.max-w-md').classList.add('scale-95');
            setTimeout(() => {
                bookingModal.classList.add('hidden');
            }, 150);
        }

        // Custom Success Notification Toast
        const successBox = document.getElementById('successBox');
        const successBoxMessage = document.getElementById('successBoxMessage');

        function triggerSuccessToast(message) {
            successBoxMessage.textContent = message;
            successBox.classList.remove('hidden');
            setTimeout(() => {
                successBox.classList.remove('translate-x-[120%]');
            }, 10);

            // Auto hide after 4 seconds
            setTimeout(() => {
                successBox.classList.add('translate-x-[120%]');
                setTimeout(() => {
                    successBox.classList.add('hidden');
                }, 300);
            }, 4000);
        }

        // Handle Main Contact Form Submission
        const contactForm = document.getElementById('contactForm');
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('contactName').value;
            const phone = document.getElementById('contactPhone').value;
            const tour = document.getElementById('contactTourType').value;
            
            triggerSuccessToast(`Cảm ơn anh/chị ${name}. Odysea sẽ liên hệ hỗ trợ tour "${tour}" tới SĐT ${phone} sớm nhất!`);
            contactForm.reset();
        });

        // Handle Modal Form Submission
        modalForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('modalName').value;
            const phone = document.getElementById('modalPhone').value;
            const date = document.getElementById('modalDate').value;
            const tour = modalTourName.textContent;
            
            closeBookingModal();
            triggerSuccessToast(`Chúc mừng anh/chị ${name} đã giữ chỗ tour "${tour}" thành công cho ngày ${date}!`);
            modalForm.reset();
        });
    </script>
</body>
</html>
