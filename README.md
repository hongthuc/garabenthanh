<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Garage Bến Thành | Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng - garabenthanh.com</title>
    <meta name="description" content="Garage Bến Thành - 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0905 320 932.">

    <!-- Ảnh Thumbnail (Logo trang web) hiển thị khi chia sẻ link trên Zalo, Facebook, Messenger -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Garage Bến Thành">
    <meta property="og:url" content="https://garabenthanh.com/">
    <meta property="og:title" content="Garage Bến Thành - Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng">
    <meta property="og:description" content="Địa chỉ: 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng. Hotline cứu hộ & đặt lịch: 0905 320 932.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3">
    <meta property="og:image:alt" content="Logo Garage Bến Thành Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Garage Bến Thành - garabenthanh.com">
    <meta name="twitter:description" content="Sửa chữa, bảo dưỡng ô tô & cứu hộ 24/7 tại 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3">

    <!-- Font Inter chuẩn hiện đại & dễ đọc -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc đồng bộ theo tông màu Logo Garage Bến Thành & Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#B91C1C',   /* Đỏ đô chủ đạo mạnh mẽ theo logo gara */
                            primaryDark: '#991B1B',
                            navy: '#0F2544',      /* Xanh navy đậm sang trọng */
                            navyLight: '#1E3A5F',
                            accent: '#D97706',    /* Vàng đồng điểm nhấn tinh tế */
                            surface: '#F8FAFC',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Đảm bảo Box Sizing chuẩn và tuyệt đối không tràn viền ngang, không lệch sang phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1E293B;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung Flatsome Container: 95% chiều ngang trên máy tính, 100% có padding an toàn trên điện thoại */
        .flatsome-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .flatsome-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Banner chuẩn kích thước tỷ lệ: Điện thoại 300x250 px, Máy tính 1920x600 px */
        .banner-aspect-box {
            width: 100%;
            aspect-ratio: 300 / 250;
            position: relative;
            overflow: hidden;
        }
        @media (min-width: 768px) {
            .banner-aspect-box {
                aspect-ratio: 1920 / 600;
            }
        }

        /* Ẩn thanh cuộn cho thanh danh mục trượt ngang trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Dropdown menu mượt mà chuẩn Flatsome trên máy tính */
        .nav-dropdown-wrapper:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng sóng nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(185, 28, 28, 0); }
            100% { box-shadow: 0 0 0 0 rgba(185, 28, 28, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Đảm bảo tất cả hình ảnh không bị tràn khung */
        img {
            max-width: 100%;
            display: block;
        }

        /* Khoảng đệm đáy trên điện thoại để không bị thanh liên hệ nổi che mất footer */
        @media (max-width: 767px) {
            body {
                padding-bottom: 62px;
            }
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo (gọn nhỏ), Tìm kiếm và Giỏ hàng (Không để nút gọi ngay để tránh tràn viền) -->
    <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
        <!-- Header Main Row -->
        <div class="flatsome-container py-2.5 md:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4">

                <!-- Bên trái: Nút mở Menu Mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg text-brand-navy hover:bg-slate-100 transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 group shrink-0">
                        <img data-drive-id="1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                             src="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                             alt="Logo Garage Bến Thành"
                             class="h-9 sm:h-11 md:h-12 w-auto object-contain rounded-md">
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight">GARAGE BẾN THÀNH</span>
                            <span class="text-[11px] font-medium text-brand-primary">garabenthanh.com</span>
                        </div>
                    </a>
                </div>

                <!-- Ở giữa: Thanh tìm kiếm dịch vụ & sản phẩm -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-4">
                    <form id="headerSearchForm" class="relative flex items-center w-full">
                        <input id="headerSearchInput" type="text"
                            placeholder="Tìm dịch vụ, bảo dưỡng, phụ tùng..."
                            class="w-full pl-3.5 pr-10 py-2 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1.5 p-1.5 rounded-full bg-brand-primary text-white hover:bg-brand-primaryDark transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </button>
                    </form>
                </div>

                <!-- Bên phải: Nút Giỏ hàng gọn gàng -->
                <div class="flex items-center shrink-0">
                    <button id="cartOpenBtn" type="button" aria-label="Mở giỏ hàng"
                        class="relative inline-flex items-center gap-2 px-3 py-2 rounded-full bg-slate-100 hover:bg-brand-navy hover:text-white text-brand-navy transition font-semibold text-xs sm:text-sm">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                        </svg>
                        <span class="hidden md:inline whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge"
                            class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-brand-primary text-white">
                            0
                        </span>
                    </button>
                </div>

            </div>
        </div>

        <!-- Header Bottom Row: Thanh danh mục trang web chuẩn Flatsome (1 hàng gọn trên máy tính, không xuống dòng tên danh mục) -->
        <nav class="bg-brand-navy text-white border-t border-brand-navyLight">
            <div class="flatsome-container">
                <!-- Menu trên máy tính (LG trở lên): viết liền trên 1 hàng, chữ nhỏ gọn, whitespace-nowrap -->
                <ul class="hidden lg:flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
                    <li class="shrink-0">
                        <a href="#trang-chu"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Trang chủ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Giới thiệu
                        </a>
                    </li>
                    <li class="relative nav-dropdown-wrapper shrink-0">
                        <a href="#dich-vu"
                           class="flex items-center gap-1 px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            <span>Dịch vụ sửa chữa</span>
                            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <!-- Menu con 5 dịch vụ sửa chữa -->
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50 list-none">
                            <li>
                                <a href="#dv-bao-duong" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition">
                                    Bảo dưỡng định kỳ
                                </a>
                            </li>
                            <li>
                                <a href="#dv-dong-co" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition">
                                    Sửa chữa Động cơ – Hộp số
                                </a>
                            </li>
                            <li>
                                <a href="#dv-gam-lai" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition">
                                    Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </a>
                            </li>
                            <li>
                                <a href="#dv-dien-lanh" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition">
                                    Điện – Điện lạnh ô tô
                                </a>
                            </li>
                            <li>
                                <a href="#dv-cuu-ho" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition">
                                    Cứu hộ ô tô 24/7
                                </a>
                            </li>
                        </ul>
                    </li>
                    <li class="shrink-0">
                        <a href="#san-pham"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Sản phẩm &amp; Gói dịch vụ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Bảng giá
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Tin tức
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he"
                           class="block px-3.5 py-2.5 text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
                            Liên hệ
                        </a>
                    </li>
                </ul>

                <!-- Thanh danh mục nhanh trượt ngang gọn đẹp trên Điện thoại / Tablet -->
                <div class="lg:hidden flex items-center gap-1.5 overflow-x-auto no-scrollbar py-2">
                    <a href="#trang-chu" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Trang chủ</a>
                    <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Giới thiệu</a>
                    <a href="#dich-vu" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Dịch vụ sửa chữa</a>
                    <a href="#bang-gia" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Bảng giá</a>
                    <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Tin tức</a>
                    <a href="#lien-he" class="shrink-0 whitespace-nowrap px-3 py-1 rounded-full bg-white/10 text-white text-xs font-semibold">Liên hệ</a>
                </div>
            </div>
        </nav>
    </header>

    <!-- Ngăn kéo Menu Mobile (Flatsome Off-Canvas Sidebar) -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer"
        class="fixed top-0 left-0 bottom-0 w-72 max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
            <div class="flex items-center gap-2">
                <img data-drive-id="1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                     src="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                     alt="Logo Garage Bến Thành" class="h-8 w-auto rounded bg-white p-0.5">
                <span class="font-bold text-sm">GARAGE BẾN THÀNH</span>
            </div>
            <button id="mobileDrawerClose" type="button" class="p-1.5 rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <nav class="flex-1 overflow-y-auto py-3 px-3 space-y-1 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Giới thiệu</a>
            <div class="px-3 py-2 font-semibold text-brand-primary">Dịch vụ sửa chữa</div>
            <div class="pl-4 space-y-1 border-l-2 border-slate-200 ml-3">
                <a href="#dv-bao-duong" class="mobile-nav-link block px-3 py-2 rounded-lg text-slate-700 hover:bg-slate-100">Bảo dưỡng định kỳ</a>
                <a href="#dv-dong-co" class="mobile-nav-link block px-3 py-2 rounded-lg text-slate-700 hover:bg-slate-100">Sửa chữa Động cơ – Hộp số</a>
                <a href="#dv-gam-lai" class="mobile-nav-link block px-3 py-2 rounded-lg text-slate-700 hover:bg-slate-100">Hệ thống Gầm – Lái – Phanh</a>
                <a href="#dv-dien-lanh" class="mobile-nav-link block px-3 py-2 rounded-lg text-slate-700 hover:bg-slate-100">Điện – Điện lạnh ô tô</a>
                <a href="#dv-cuu-ho" class="mobile-nav-link block px-3 py-2 rounded-lg text-slate-700 hover:bg-slate-100">Cứu hộ ô tô 24/7</a>
            </div>
            <a href="#san-pham" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Sản phẩm &amp; Gói dịch vụ</a>
            <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-navy hover:bg-slate-100">Liên hệ</a>
        </nav>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-navy">34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng</p>
            <p>Hotline 24/7: <a href="tel:0905320932" class="font-bold text-brand-primary">0905 320 932</a></p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- SECTION 1: UX SLIDER - 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP -->
        <!-- Kích thước tỷ lệ đồng nhất: Desktop 1920x600px, Mobile 300x250px. Chữ và nội dung nằm trọn trong khung, cách xa viền -->
        <section class="w-full bg-slate-100 py-3 md:py-4">
            <div class="flatsome-container">
                <div id="heroSlider" class="banner-aspect-box rounded-xl md:rounded-2xl shadow-md bg-brand-navy select-none">

                    <!-- Track chứa 2 Slide bằng kích thước nhau tuyệt đối -->
                    <div id="sliderTrack" class="flex w-full h-full transition-transform duration-700 ease-in-out">

                        <!-- BANNER 1 -->
                        <div class="relative w-full h-full shrink-0 overflow-hidden">
                            <img data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                                 src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                                 alt="Garage Bến Thành Đà Nẵng - Bảo dưỡng và sửa chữa ô tô chuyên nghiệp"
                                 class="w-full h-full object-cover object-center">
                            <!-- Lớp phủ chuyển sắc đảm bảo chữ luôn nổi bật sắc nét -->
                            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/90 via-slate-900/75 to-slate-900/45"></div>

                            <!-- Vùng nội dung chữ cách xa 4 viền banner, đảm bảo không cắt chữ trên cả 300x250 và 1920x600 -->
                            <div class="absolute inset-0 flex items-center">
                                <div class="w-full px-7 py-6 sm:px-12 md:px-16 lg:px-24">
                                    <div class="max-w-2xl space-y-2 md:space-y-3.5">
                                        <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-400">
                                            Garage Bến Thành • 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng
                                        </p>
                                        <h1 class="text-lg sm:text-2xl md:text-3xl lg:text-4xl font-extrabold text-white leading-snug">
                                            BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUYÊN SÂU
                                        </h1>
                                        <p class="text-xs sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                                            Động cơ – Hộp số – Gầm lái phanh – Điện lạnh chuẩn hãng. Kiểm tra kỹ lưỡng, báo giá minh bạch trước khi thực hiện.
                                        </p>
                                        <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2.5">
                                            <a href="#form-bao-gia"
                                               class="inline-flex items-center justify-center px-4 py-2 md:px-6 md:py-2.5 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-semibold text-xs md:text-sm shadow transition">
                                                Đặt Lịch &amp; Báo Giá
                                            </a>
                                            <a href="#dich-vu"
                                               class="inline-flex items-center justify-center px-4 py-2 md:px-6 md:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-xs md:text-sm transition">
                                                Xem Dịch Vụ
                                            </a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="relative w-full h-full shrink-0 overflow-hidden">
                            <img data-drive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu"
                                 src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu"
                                 alt="Cứu hộ ô tô 24/7 và chẩn đoán lỗi chuyên dụng tại Garage Bến Thành"
                                 class="w-full h-full object-cover object-center">
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/92 via-brand-navy/75 to-slate-900/45"></div>

                            <!-- Vùng nội dung chữ cách xa 4 viền banner -->
                            <div class="absolute inset-0 flex items-center">
                                <div class="w-full px-7 py-6 sm:px-12 md:px-16 lg:px-24">
                                    <div class="max-w-2xl space-y-2 md:space-y-3.5">
                                        <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-400">
                                            Hỗ Trợ Nhanh Toàn Khu Vực Đà Nẵng • 0905 320 932
                                        </p>
                                        <h2 class="text-lg sm:text-2xl md:text-3xl lg:text-4xl font-extrabold text-white leading-snug">
                                            CỨU HỘ Ô TÔ 24/7 &amp; CHẨN ĐOÁN LỖI CHÍNH XÁC
                                        </h2>
                                        <p class="text-xs sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                                            Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng. Phụ tùng chính hãng, bảo hành chu đáo.
                                        </p>
                                        <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2.5">
                                            <a href="tel:0905320932"
                                               class="inline-flex items-center justify-center px-4 py-2 md:px-6 md:py-2.5 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-semibold text-xs md:text-sm shadow transition">
                                                Hotline: 0905 320 932
                                            </a>
                                            <a href="#bang-gia"
                                               class="inline-flex items-center justify-center px-4 py-2 md:px-6 md:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-xs md:text-sm transition">
                                                Xem Bảng Giá
                                            </a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
                    <button id="sliderPrev" type="button" aria-label="Banner trước"
                        class="hidden sm:inline-flex items-center justify-center absolute left-2.5 md:left-4 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white transition">
                        <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button id="sliderNext" type="button" aria-label="Banner tiếp theo"
                        class="hidden sm:inline-flex items-center justify-center absolute right-2.5 md:right-4 top-1/2 -translate-y-1/2 w-8 h-8 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white transition">
                        <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Chấm chỉ báo 2 banner -->
                    <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                        <button type="button" data-slide="0" aria-label="Slide 1"
                            class="slider-dot w-6 h-1.5 rounded-full bg-white transition-all"></button>
                        <button type="button" data-slide="1" aria-label="Slide 2"
                            class="slider-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: 4 CAM KẾT CỐT LÕI (FLATSOME ROW 4 COL) -->
        <section class="py-6 md:py-8 bg-white border-b border-slate-100">
            <div class="flatsome-container">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
                    <div class="flex items-start gap-3 p-3.5 md:p-4 rounded-xl bg-slate-50 border border-slate-100">
                        <div class="shrink-0 w-9 h-9 md:w-10 md:h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Báo Giá Minh Bạch</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kiểm tra rõ ràng, duyệt giá trước khi làm</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3 p-3.5 md:p-4 rounded-xl bg-slate-50 border border-slate-100">
                        <div class="shrink-0 w-9 h-9 md:w-10 md:h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ Thuật Viên Giỏi</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kinh nghiệm sửa đa dạng các dòng xe</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3 p-3.5 md:p-4 rounded-xl bg-slate-50 border border-slate-100">
                        <div class="shrink-0 w-9 h-9 md:w-10 md:h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ Tùng Chính Hãng</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Nguồn gốc rõ ràng, bảo hành chu đáo</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-3 p-3.5 md:p-4 rounded-xl bg-slate-50 border border-slate-100">
                        <div class="shrink-0 w-9 h-9 md:w-10 md:h-10 rounded-lg bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu Hộ Ô Tô 24/7</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh tại Đà Nẵng: 0905 320 932</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: GIỚI THIỆU GARAGE BẾN THÀNH (FLATSOME ROW 2 COL) -->
        <section id="gioi-thieu" class="py-10 md:py-14 bg-white">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-10 items-center">
                    <!-- Cột ảnh thực tế tại xưởng -->
                    <div class="lg:col-span-6">
                        <div class="rounded-2xl overflow-hidden shadow-md border border-slate-200 aspect-[16/10] bg-slate-100">
                            <img data-drive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby"
                                 src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby"
                                 alt="Không gian xưởng sửa chữa thực tế tại Garage Bến Thành Đà Nẵng"
                                 class="w-full h-full object-cover">
                        </div>
                    </div>
                    <!-- Cột nội dung giới thiệu -->
                    <div class="lg:col-span-6 space-y-4">
                        <div class="border-l-4 border-brand-primary pl-3.5">
                            <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Về Garage Bến Thành</p>
                            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                                Trung Tâm Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Tại Cẩm Lệ, Đà Nẵng
                            </h2>
                        </div>
                        <p class="text-sm md:text-base text-slate-600 leading-relaxed">
                            Tọa lạc tại <strong>34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng</strong>, <strong>Garage Bến Thành (garabenthanh.com)</strong> là địa chỉ chăm sóc, bảo dưỡng và sửa chữa ô tô tin cậy cho khách hàng khu vực Đà Nẵng và miền Trung.
                        </p>
                        <p class="text-sm md:text-base text-slate-600 leading-relaxed">
                            Xưởng được đầu tư đầy đủ hệ thống cầu nâng tiêu chuẩn, máy chẩn đoán đọc lỗi chuyên dụng và đội ngũ kỹ thuật viên dày dặn kinh nghiệm. Chúng tôi chuyên xử lý triệt để các hạng mục bảo dưỡng định kỳ, động cơ – hộp số, gầm – lái – phanh, điện – điện lạnh và cứu hộ lưu động 24/7.
                        </p>
                        <div class="grid grid-cols-2 gap-3 pt-1">
                            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                                <p class="text-sm font-bold text-brand-navy">Thiết Bị Hiện Đại</p>
                                <p class="text-xs text-slate-600 mt-0.5">Máy đọc lỗi OBD-II &amp; cầu nâng chuyên dụng</p>
                            </div>
                            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                                <p class="text-sm font-bold text-brand-navy">Dịch Vụ Tận Tâm</p>
                                <p class="text-xs text-slate-600 mt-0.5">Tư vấn đúng bệnh, tối ưu chi phí sửa chữa</p>
                            </div>
                        </div>
                        <div class="pt-2 flex flex-wrap gap-3">
                            <a href="#form-bao-gia"
                               class="inline-flex items-center px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-primary text-white text-sm font-semibold transition">
                                Nhận Tư Vấn Miễn Phí
                            </a>
                            <a href="#hinh-anh-gara"
                               class="inline-flex items-center px-5 py-2.5 rounded-lg border border-slate-300 hover:border-brand-navy text-brand-navy text-sm font-semibold transition">
                                Xem Ảnh Thực Tế Xưởng
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 4: DỊCH VỤ SỬA CHỮA (5 DANH MỤC CHÍNH ĐÚNG ẢNH GOOGLE DRIVE) -->
        <section id="dich-vu" class="py-10 md:py-14 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Chuyên Môn Toàn Diện</p>
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                        Dịch Vụ Sửa Chữa Ô Tô Tại Garage Bến Thành
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Quy trình tiếp nhận, kiểm tra và sửa chữa chuyên nghiệp cho các dòng xe du lịch và bán tải.
                    </p>
                </div>

                <!-- Lưới 5 dịch vụ sửa chữa sạch sẽ, không nhãn dán -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 md:gap-6">

                    <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
                    <article id="dv-bao-duong" class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img data-drive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                                 src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                                 alt="Bảo dưỡng định kỳ ô tô tại Garage Bến Thành"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <h3 class="text-base md:text-lg font-bold text-brand-navy">Bảo Dưỡng Định Kỳ</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Thay nhớt máy, lọc nhớt, lọc gió động cơ, lọc gió điều hòa và kiểm tra bảo dưỡng theo từng cấp (5.000km, 10.000km, 40.000km...) giúp xe vận hành bền bỉ và tiết kiệm nhiên liệu.
                            </p>
                            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
                                <button type="button" onclick="selectServiceAndScroll('Bảo dưỡng định kỳ')"
                                    class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                    Đặt lịch bảo dưỡng &rarr;
                                </button>
                                <a href="#bang-gia" class="text-xs font-medium text-slate-500 hover:text-brand-navy">Xem bảng giá</a>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
                    <article id="dv-dong-co" class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img data-drive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                                 src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                                 alt="Sửa chữa Động cơ - Hộp số tại Garage Bến Thành"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <h3 class="text-base md:text-lg font-bold text-brand-navy">Sửa Chữa Động Cơ – Hộp Số</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Đại tu máy chuyên sâu, sửa chữa hộp số tự động và hộp số sàn, xử lý triệt để tình trạng chảy nhớt, động cơ rung giật, máy yếu, hao xăng và quá nhiệt.
                            </p>
                            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
                                <button type="button" onclick="selectServiceAndScroll('Sửa chữa Động cơ – Hộp số')"
                                    class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                    Yêu cầu kiểm tra &rarr;
                                </button>
                                <a href="#bang-gia" class="text-xs font-medium text-slate-500 hover:text-brand-navy">Xem bảng giá</a>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
                    <article id="dv-gam-lai" class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img data-drive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                                 src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                                 alt="Sửa chữa Hệ thống Gầm - Lái - Phanh tại Garage Bến Thành"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <h3 class="text-base md:text-lg font-bold text-brand-navy">Sửa Chữa Hệ Thống Gầm – Lái – Phanh</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), láng đĩa phanh, thay má phanh và thay thế rô-tuyn, cao su càng A giúp xe đầm chắc an toàn.
                            </p>
                            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
                                <button type="button" onclick="selectServiceAndScroll('Sửa chữa Hệ thống Gầm – Lái – Phanh')"
                                    class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                    Kiểm tra gầm phanh &rarr;
                                </button>
                                <a href="#bang-gia" class="text-xs font-medium text-slate-500 hover:text-brand-navy">Xem bảng giá</a>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
                    <article id="dv-dien-lanh" class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img data-drive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                                 src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                                 alt="Sửa chữa Điện - Điện lạnh ô tô tại Garage Bến Thành"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <h3 class="text-base md:text-lg font-bold text-brand-navy">Điện – Điện Lạnh Ô Tô</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Sửa chữa hệ thống điều hòa (bơm gas lạnh, vệ sinh dàn lạnh nội soi, thay lốc lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng và sửa chữa hệ thống khởi động, máy phát điện.
                            </p>
                            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
                                <button type="button" onclick="selectServiceAndScroll('Điện – Điện lạnh ô tô')"
                                    class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                    Đặt lịch kiểm tra &rarr;
                                </button>
                                <a href="#bang-gia" class="text-xs font-medium text-slate-500 hover:text-brand-navy">Xem bảng giá</a>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
                    <article id="dv-cuu-ho" class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                                 src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                                 alt="Dịch vụ Cứu hộ ô tô 24/7 Đà Nẵng - Garage Bến Thành"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <h3 class="text-base md:text-lg font-bold text-brand-navy">Cứu Hộ Ô Tô 24/7</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                                Cứu hộ nhanh chóng ngày đêm tại Đà Nẵng: kích bình ắc quy tận nơi, thay thế lốp dự phòng lưu động, cẩu kéo xe gặp sự cố kỹ thuật hoặc va chạm về gara an toàn.
                            </p>
                            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between">
                                <a href="tel:0905320932" class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                    Gọi cứu hộ: 0905 320 932 &rarr;
                                </a>
                                <button type="button" onclick="selectServiceAndScroll('Cứu hộ ô tô 24/7')"
                                    class="text-xs font-medium text-slate-500 hover:text-brand-navy">Yêu cầu</button>
                            </div>
                        </div>
                    </article>

                    <!-- Khối hỗ trợ đặt lịch nhanh giúp cân đối lưới 3x2 trên màn hình lớn -->
                    <div class="bg-brand-navy text-white rounded-2xl p-6 flex flex-col justify-between shadow-sm">
                        <div class="space-y-3">
                            <p class="text-xs font-bold uppercase tracking-wider text-amber-400">Hỗ Trợ Kỹ Thuật Nhanh</p>
                            <h3 class="text-lg md:text-xl font-extrabold leading-snug">
                                Cần Kiểm Tra Xe Hoặc Báo Giá Chi Tiết?
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                                Đội ngũ kỹ thuật viên Garage Bến Thành luôn sẵn sàng tư vấn tình trạng xe, báo giá vật tư phụ tùng minh bạch và sắp xếp lịch vào xưởng không phải chờ đợi.
                            </p>
                        </div>
                        <div class="mt-6 space-y-2.5">
                            <a href="tel:0905320932"
                               class="w-full inline-flex items-center justify-center px-4 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-sm transition">
                                Hotline: 0905 320 932
                            </a>
                            <a href="https://zalo.me/0905320932" target="_blank" rel="noopener noreferrer"
                               class="w-full inline-flex items-center justify-center px-4 py-2.5 rounded-lg bg-white/10 hover:bg-white/20 text-white font-semibold text-sm transition">
                                Nhắn Zalo Gửi Ảnh Lỗi Xe
                            </a>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- SECTION 5: SẢN PHẨM & GÓI DỊCH VỤ (CHIA 2 CỘT TRÊN ĐIỆN THOẠI, TÊN ĐẦY ĐỦ KHÔNG TRÀN/THIẾU CHỮ, KHÔNG NHÃN DÁN) -->
        <section id="san-pham" class="py-10 md:py-14 bg-white">
            <div class="flatsome-container">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Danh Mục Gói Dịch Vụ &amp; Vật Tư</p>
                        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                            Gói Bảo Dưỡng &amp; Phụ Tùng Chính Hãng
                        </h2>
                    </div>

                    <!-- Thanh lọc danh mục nhỏ gọn, 1 hàng không xuống dòng tên danh mục -->
                    <div id="productFilterTabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1">
                        <button type="button" data-filter="all"
                            class="product-tab active shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition">
                            Tất cả
                        </button>
                        <button type="button" data-filter="bao-duong"
                            class="product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                            Bảo dưỡng định kỳ
                        </button>
                        <button type="button" data-filter="dong-co"
                            class="product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                            Động cơ – Hộp số
                        </button>
                        <button type="button" data-filter="gam-phanh"
                            class="product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                            Gầm – Lái – Phanh
                        </button>
                        <button type="button" data-filter="dien-lanh"
                            class="product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                            Điện – Điện lạnh
                        </button>
                        <button type="button" data-filter="cuu-ho"
                            class="product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
                            Cứu hộ 24/7
                        </button>
                    </div>
                </div>

                <!-- Thông báo trạng thái tìm kiếm (nếu có) -->
                <div id="searchStatusBanner" class="hidden mb-4 p-3 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between text-xs sm:text-sm">
                    <span id="searchStatusText" class="text-slate-700 font-medium"></span>
                    <button type="button" id="clearSearchBtn" class="text-brand-primary font-bold hover:underline">Xem tất cả</button>
                </div>

                <!-- Lưới sản phẩm: 2 CỘT trên điện thoại (grid-cols-2), 3 cột trên tablet, 5 cột trên desktop -->
                <div id="productGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 md:gap-4">
                    <!-- Sản phẩm được render tự động từ dữ liệu chuẩn bên dưới -->
                </div>
            </div>
        </section>

        <!-- SECTION 6: BẢNG GIÁ DỊCH VỤ THAM KHẢO (FLATSOME CLEAN TABLE) -->
        <section id="bang-gia" class="py-10 md:py-14 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Minh Bạch Chi Phí</p>
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                        Bảng Giá Dịch Vụ Tham Khảo
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Chi phí thực tế phụ thuộc vào dòng xe và vật tư lựa chọn. Garage Bến Thành luôn kiểm tra và gửi báo giá chi tiết trước khi tiến hành.
                    </p>
                </div>

                <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                                    <th class="py-3.5 px-4 font-semibold">Hạng Mục Dịch Vụ</th>
                                    <th class="py-3.5 px-4 font-semibold">Nội Dung Thực Hiện</th>
                                    <th class="py-3.5 px-4 font-semibold whitespace-nowrap">Giá Tham Khảo</th>
                                    <th class="py-3.5 px-4 font-semibold text-right whitespace-nowrap">Đặt Lịch</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng định kỳ cấp 5.000km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt động cơ, vệ sinh lọc gió, kiểm tra 18 hạng mục an toàn</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 650.000đ</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <button type="button" onclick="selectServiceAndScroll('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000km – 40.000km</td>
                                    <td class="py-3.5 px-4 text-slate-600">Thay nhớt, lọc nhớt, lọc gió động cơ/điều hòa, vệ sinh phanh, kiểm tra bugi &amp; dầu hộp số</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 1.250.000đ</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <button type="button" onclick="selectServiceAndScroll('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                                    <td class="py-3.5 px-4 text-slate-600">Xử lý chảy nhớt, vệ sinh kim phun – họng ga, đại tu máy, sửa hộp số AT/MT</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Báo giá theo xe</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <button type="button" onclick="selectServiceAndScroll('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition">Báo giá</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                                    <td class="py-3.5 px-4 text-slate-600">Cân chỉnh thước lái, bảo dưỡng 4 cụm phanh, thay phuộc giảm xóc, thay rô-tuyn</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 450.000đ</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <button type="button" onclick="selectServiceAndScroll('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                                    <td class="py-3.5 px-4 text-slate-600">Chẩn đoán máy đọc lỗi, vệ sinh dàn lạnh, bơm gas lạnh R134a, sửa máy phát/đề</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 350.000đ</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <button type="button" onclick="selectServiceAndScroll('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-primary transition">Đặt lịch</button>
                                    </td>
                                </tr>
                                <tr class="hover:bg-slate-50">
                                    <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7 Đà Nẵng</td>
                                    <td class="py-3.5 px-4 text-slate-600">Kích bình ắc quy, thay lốp dự phòng tận nơi, cẩu kéo xe gặp sự cố về xưởng</td>
                                    <td class="py-3.5 px-4 font-bold text-brand-primary whitespace-nowrap">Từ 250.000đ</td>
                                    <td class="py-3.5 px-4 text-right whitespace-nowrap">
                                        <a href="tel:0905320932" class="inline-block px-3 py-1.5 rounded-lg bg-brand-primary text-white text-xs font-semibold hover:bg-brand-primaryDark transition">Gọi ngay</a>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 7: HÌNH ẢNH THỰC TẾ TẠI GARAGE BẾN THÀNH (9 ẢNH GOOGLE DRIVE) -->
        <section id="hinh-anh-gara" class="py-10 md:py-14 bg-white">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Hoạt Động Thực Tế</p>
                    <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                        Hình Ảnh Thực Tế Tại Garage Bến Thành
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-2">
                        Cơ sở vật chất và quy trình tiếp nhận, sửa chữa thực tế tại 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng. Bấm vào ảnh để xem rõ hơn.
                    </p>
                </div>

                <!-- Lưới 9 ảnh thực tế chuẩn Flatsome Gallery -->
                <div id="garageGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-3 md:gap-4">
                    <!-- 9 ảnh thực tế từ Google Drive được render bằng JS và hỗ trợ bấm phóng to Lightbox -->
                </div>
            </div>
        </section>

        <!-- SECTION 8: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ (3 ẢNH TIN TỨC GOOGLE DRIVE) -->
        <section id="tin-tuc" class="py-10 md:py-14 bg-slate-50 border-y border-slate-200">
            <div class="flatsome-container">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-primary">Cẩm Nang Chăm Sóc Xe</p>
                        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
                            Tin Tức &amp; Kinh Nghiệm Bảo Dưỡng Ô Tô
                        </h2>
                    </div>

                    <!-- Danh mục các bài viết trang chủ gọn gàng, 1 hàng -->
                    <div id="newsCategoryTabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1">
                        <button type="button" data-news-cat="all"
                            class="news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition">
                            Tất cả bài viết
                        </button>
                        <button type="button" data-news-cat="bao-duong"
                            class="news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
                            Bảo dưỡng định kỳ
                        </button>
                        <button type="button" data-news-cat="ky-thuat"
                            class="news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
                            Kỹ thuật sửa chữa
                        </button>
                        <button type="button" data-news-cat="an-toan"
                            class="news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
                            Kinh nghiệm lái xe
                        </button>
                    </div>
                </div>

                <!-- Lưới 3 bài viết nổi bật với đúng 3 ảnh Google Drive -->
                <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-5 md:gap-6">
                    <!-- Bài viết được render tự động từ JS -->
                </div>
            </div>
        </section>

        <!-- SECTION 9: FORM YÊU CẦU & BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK TRANG CHỦ -->
        <section id="lien-he" class="py-10 md:py-14 bg-white">
            <div class="flatsome-container space-y-10">

                <!-- Hàng 1: Form Yêu Cầu & Báo Giá + Thông tin liên hệ trực tiếp -->
                <div id="form-bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-stretch">
                    <!-- Thông tin liên hệ bên trái -->
                    <div class="lg:col-span-5 bg-brand-navy text-white rounded-2xl p-6 md:p-8 flex flex-col justify-between">
                        <div class="space-y-4">
                            <p class="text-xs font-bold uppercase tracking-wider text-amber-400">Liên Hệ Trực Tiếp</p>
                            <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">
                                Đăng Ký Đặt Lịch &amp; Nhận Báo Giá Nhanh
                            </h2>
                            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                                Để lại thông tin dòng xe và tình trạng gặp phải, kỹ thuật viên Garage Bến Thành sẽ liên hệ tư vấn và gửi báo giá chi tiết trong vòng 15 phút.
                            </p>

                            <div class="space-y-3 pt-2 text-xs sm:text-sm">
                                <div class="flex items-start gap-3">
                                    <span class="shrink-0 w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                                        </svg>
                                    </span>
                                    <div>
                                        <p class="text-slate-400 text-xs">Địa chỉ xưởng</p>
                                        <p class="font-semibold">34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng</p>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3">
                                    <span class="shrink-0 w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                                        </svg>
                                    </span>
                                    <div>
                                        <p class="text-slate-400 text-xs">Hotline &amp; Zalo 24/7</p>
                                        <a href="tel:0905320932" class="font-bold text-base text-white hover:text-amber-300">0905 320 932</a>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3">
                                    <span class="shrink-0 w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                        </svg>
                                    </span>
                                    <div>
                                        <p class="text-slate-400 text-xs">Giờ làm việc</p>
                                        <p class="font-semibold">Thứ 2 – Thứ 7: 07:30 – 17:30 (Cứu hộ 24/7)</p>
                                    </div>
                                </div>
                                <div class="flex items-start gap-3">
                                    <span class="shrink-0 w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center text-amber-400">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"/>
                                        </svg>
                                    </span>
                                    <div>
                                        <p class="text-slate-400 text-xs">Website chính thức</p>
                                        <p class="font-semibold">garabenthanh.com</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="mt-6 pt-4 border-t border-white/15 flex flex-wrap gap-2.5">
                            <a href="https://zalo.me/0905320932" target="_blank" rel="noopener noreferrer"
                               class="px-4 py-2 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold transition">
                                Chat Zalo Ngay
                            </a>
                            <a href="https://share.google/Wr6tSKiPlayJtpvkt" target="_blank" rel="noopener noreferrer"
                               class="px-4 py-2 rounded-lg bg-white/15 hover:bg-white/25 text-white text-xs font-bold transition">
                                Chỉ Đường Google Maps
                            </a>
                        </div>
                    </div>

                    <!-- Form Yêu Cầu & Báo Giá bên phải -->
                    <div class="lg:col-span-7 bg-slate-50 rounded-2xl p-6 md:p-8 border border-slate-200">
                        <h3 class="text-lg md:text-xl font-bold text-brand-navy mb-4">Form Yêu Cầu Tư Vấn &amp; Báo Giá</h3>
                        <form id="quoteForm" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0905 xxx xxx"
                                        class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="qCar" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                                    <input id="qCar" type="text" placeholder="VD: Toyota Vios 2020, Ford Ranger..."
                                        class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                                    <select id="qService" required
                                        class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand-primary">
                                        <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km – 40.000km...)</option>
                                        <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                        <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                        <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                        <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả dấu hiệu bất thường hoặc lịch hẹn mong muốn..."
                                    class="w-full px-3.5 py-2.5 rounded-lg bg-white border border-slate-300 text-sm focus:outline-none focus:border-brand-primary"></textarea>
                            </div>
                            <button type="submit"
                                class="w-full sm:w-auto px-7 py-3 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-sm shadow-sm transition">
                                Gửi Yêu Cầu Báo Giá Ngay
                            </button>

                            <!-- Hộp thông báo kết quả gửi form (thay cho alert) -->
                            <div id="quoteSuccessBox" class="hidden p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm">
                                <p class="font-bold">Gửi yêu cầu báo giá thành công!</p>
                                <p class="mt-1">Cảm ơn quý khách đã liên hệ Garage Bến Thành. Kỹ thuật viên sẽ gọi lại xác nhận qua số điện thoại bạn đã đăng ký trong ít phút.</p>
                            </div>
                        </form>
                    </div>
                </div>

                <!-- Hàng 2: ĐƯA GOOGLE MAP VÀ FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ (FLATSOME 2 CỘT) -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8">

                    <!-- Cột 1: Bản đồ Google Maps Garage Bến Thành -->
                    <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-5 py-3.5 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Bản Đồ Chỉ Đường – Garage Bến Thành</h3>
                                <p class="text-xs text-slate-500">34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng</p>
                            </div>
                            <a href="https://share.google/Wr6tSKiPlayJtpvkt" target="_blank" rel="noopener noreferrer"
                               class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-brand-primary text-white text-xs font-semibold hover:bg-brand-primaryDark transition">
                                <span>Mở Google Maps</span>
                                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                                </svg>
                            </a>
                        </div>
                        <div class="w-full h-72 sm:h-80 bg-slate-100 flex-1">
                            <iframe
                                title="Bản đồ Garage Bến Thành 34 Ông Ích Đường Cẩm Lệ Đà Nẵng"
                                src="https://maps.google.com/maps?q=Garage%20B%E1%BA%BFn%20Th%C3%A0nh%2C%2034%20%C3%94ng%20%C3%8Dch%20%C4%90%C6%B0%E1%BB%9Dng%2C%20C%E1%BA%A9m%20L%E1%BB%87%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                    </div>

                    <!-- Cột 2: Fanpage Facebook Garage Bến Thành hiển thị trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="px-5 py-3.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <span class="w-6 h-6 rounded-full bg-[#1877F2] text-white flex items-center justify-center font-bold text-xs">f</span>
                                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Fanpage Facebook Chính Thức</h3>
                            </div>
                            <span class="text-xs text-slate-500">Cập nhật hằng ngày</span>
                        </div>

                        <!-- Khung mô phỏng Facebook Page Plugin chuẩn gọn đẹp, hiển thị ổn định 100% trên mọi trình duyệt -->
                        <div class="flex-1 flex flex-col">
                            <!-- Ảnh bìa Fanpage lấy từ ảnh thực tế gara -->
                            <div class="relative h-36 sm:h-40 w-full overflow-hidden bg-brand-navy">
                                <img data-drive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB"
                                     src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB"
                                     alt="Ảnh bìa Fanpage Garage Bến Thành Đà Nẵng"
                                     class="w-full h-full object-cover">
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                                <div class="absolute bottom-3 left-4 right-4 flex items-center gap-3">
                                    <img data-drive-id="1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                                         src="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                                         alt="Avatar Fanpage Garage Bến Thành"
                                         class="w-12 h-12 rounded-lg bg-white p-1 object-contain shadow border border-white shrink-0">
                                    <div class="min-w-0 text-white">
                                        <p class="font-bold text-sm sm:text-base truncate">Garage Bến Thành Đà Nẵng</p>
                                        <p class="text-xs text-slate-200 truncate">34 Ông Ích Đường, Cẩm Lệ • 0905 320 932</p>
                                    </div>
                                </div>
                            </div>

                            <!-- Nội dung cập nhật mới trên Fanpage -->
                            <div class="p-4 flex-1 flex flex-col justify-between space-y-4">
                                <div class="space-y-2 text-xs sm:text-sm text-slate-600">
                                    <p class="font-semibold text-brand-navy">
                                        Theo dõi Fanpage Garage Bến Thành để cập nhật:
                                    </p>
                                    <ul class="space-y-1.5 text-xs text-slate-600 list-disc pl-4">
                                        <li>Hình ảnh thực tế bảo dưỡng &amp; sửa chữa xe mỗi ngày tại xưởng.</li>
                                        <li>Chương trình kiểm tra xe miễn phí và ưu đãi thay nhớt định kỳ.</li>
                                        <li>Tư vấn trực tiếp qua Messenger về lỗi động cơ, gầm, điện lạnh.</li>
                                    </ul>
                                </div>

                                <div class="grid grid-cols-2 gap-2.5 pt-2">
                                    <a href="https://www.facebook.com/search/top?q=Garage%20B%E1%BA%BFn%20Th%C3%A0nh%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
                                       class="inline-flex items-center justify-center gap-1.5 px-3 py-2.5 rounded-lg bg-[#1877F2] hover:bg-[#166FE5] text-white text-xs font-bold transition">
                                        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                        <span>Thích Fanpage</span>
                                    </a>
                                    <a href="https://zalo.me/0905320932" target="_blank" rel="noopener noreferrer"
                                       class="inline-flex items-center justify-center gap-1.5 px-3 py-2.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-brand-navy text-xs font-bold transition">
                                        <span>Nhắn Tin Tư Vấn</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-navy text-slate-300 pt-12 pb-6 border-t-4 border-brand-primary">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">

                <!-- Cột 1: Logo & Giới thiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img data-drive-id="1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                             src="https://lh3.googleusercontent.com/d/1exJGP5TUq_ExeL9sxS5NrwKzVlb218D3"
                             alt="Logo Garage Bến Thành"
                             class="h-10 w-auto rounded bg-white p-1 object-contain">
                        <div>
                            <p class="font-extrabold text-white text-sm">GARAGE BẾN THÀNH</p>
                            <p class="text-xs text-amber-400">garabenthanh.com</p>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-300">
                        Trung tâm sửa chữa, bảo dưỡng ô tô và cứu hộ 24/7 uy tín tại Cẩm Lệ, Đà Nẵng. Cam kết kiểm tra kỹ lưỡng, phụ tùng chính hãng và bảo hành minh bạch.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ sửa chữa -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Dịch Vụ Sửa Chữa</h4>
                    <ul class="space-y-2 text-xs list-none p-0 m-0">
                        <li><a href="#dv-bao-duong" class="hover:text-amber-300 transition">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dv-dong-co" class="hover:text-amber-300 transition">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dv-gam-lai" class="hover:text-amber-300 transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dv-dien-lanh" class="hover:text-amber-300 transition">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dv-cuu-ho" class="hover:text-amber-300 transition">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Danh Mục Trang Web</h4>
                    <ul class="space-y-2 text-xs list-none p-0 m-0">
                        <li><a href="#trang-chu" class="hover:text-amber-300 transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu</a></li>
                        <li><a href="#san-pham" class="hover:text-amber-300 transition">Sản phẩm &amp; Gói dịch vụ</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Cẩm nang</a></li>
                        <li><a href="#lien-he" class="hover:text-amber-300 transition">Liên hệ &amp; Bản đồ</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3">Thông Tin Liên Hệ</h4>
                    <ul class="space-y-2 text-xs list-none p-0 m-0">
                        <li><strong class="text-white">Địa chỉ:</strong> 34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng</li>
                        <li><strong class="text-white">Hotline 24/7:</strong> <a href="tel:0905320932" class="text-amber-400 font-bold">0905 320 932</a></li>
                        <li><strong class="text-white">Website:</strong> garabenthanh.com</li>
                        <li><strong class="text-white">Bản đồ:</strong> <a href="https://share.google/Wr6tSKiPlayJtpvkt" target="_blank" rel="noopener noreferrer" class="underline hover:text-amber-300">Xem vị trí trên Google Maps</a></li>
                    </ul>
                </div>

            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>&copy; 2026 Garage Bến Thành – garabenthanh.com. Bảo lưu mọi quyền.</p>
                <p>34 Ông Ích Đường, Cẩm Lệ, Đà Nẵng • Hotline: 0905 320 932</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <!-- Phiên bản Máy Tính (Desktop Floating Stack bên góc phải dưới) -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
        <!-- Facebook -->
        <a href="https://www.facebook.com/search/top?q=Garage%20B%E1%BA%BFn%20Th%C3%A0nh%20%C4%90%C3%A0%20N%E1%BA%B5ng"
           target="_blank" rel="noopener noreferrer" aria-label="Facebook Garage Bến Thành"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465CC] text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
            </svg>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Zalo -->
        <a href="https://zalo.me/0905320932"
           target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0905 320 932"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white px-3.5 py-2.5 rounded-full shadow-lg transition">
            <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Hotline nổi bật có hiệu ứng sóng -->
        <a href="tel:0905320932" aria-label="Gọi Hotline 0905 320 932"
           class="hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-primaryDark text-white px-4 py-2.5 rounded-full shadow-xl transition">
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="text-xs font-extrabold whitespace-nowrap">0905 320 932</span>
        </a>
    </div>

    <!-- Phiên bản Điện Thoại (Thanh liên hệ nổi 3 nút cố định dưới đáy màn hình, dễ chạm, không tràn viền) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_15px_rgba(0,0,0,0.08)]">
        <div class="grid grid-cols-3 divide-x divide-slate-200">
            <a href="tel:0905320932"
               class="flex items-center justify-center gap-1.5 py-3 bg-brand-primary text-white font-bold text-xs active:bg-brand-primaryDark">
                <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                </svg>
                <span>Hotline</span>
            </a>
            <a href="https://zalo.me/0905320932" target="_blank" rel="noopener noreferrer"
               class="flex items-center justify-center gap-1.5 py-3 bg-[#0068FF] text-white font-bold text-xs active:bg-[#0055D4]">
                <span class="px-1 py-0.5 rounded bg-white text-[#0068FF] text-[9px] font-extrabold leading-none">Zalo</span>
                <span>Chat Zalo</span>
            </a>
            <a href="https://www.facebook.com/search/top?q=Garage%20B%E1%BA%BFn%20Th%C3%A0nh%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
               class="flex items-center justify-center gap-1.5 py-3 bg-[#1877F2] text-white font-bold text-xs active:bg-[#1465CC]">
                <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24">
                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                </svg>
                <span>Facebook</span>
            </a>
        </div>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG (FLATSOME CART DRAWER) ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer"
        class="fixed top-0 right-0 bottom-0 w-80 sm:w-96 max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="px-4 py-3.5 bg-brand-navy text-white flex items-center justify-between">
            <h3 class="font-bold text-sm uppercase tracking-wide">Giỏ Hàng Dịch Vụ</h3>
            <button id="cartCloseBtn" type="button" class="p-1.5 rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
            <!-- Danh sách sản phẩm trong giỏ -->
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-slate-600">Tạm tính:</span>
                <span id="cartTotalText" class="font-extrabold text-brand-primary text-base">0đ</span>
            </div>
            <button id="cartCheckoutBtn" type="button"
                class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-primaryDark text-white font-bold text-sm transition">
                Gửi Yêu Cầu Đặt Lịch Ngay
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL PHÓNG TO ẢNH (LIGHTBOX) ==================== -->
    <div id="lightboxModal" class="fixed inset-0 z-50 bg-black/85 hidden items-center justify-center p-4">
        <button id="lightboxClose" type="button" aria-label="Đóng ảnh"
            class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
            </svg>
        </button>
        <div class="max-w-4xl w-full flex flex-col items-center">
            <img id="lightboxImg" src="" alt="Ảnh thực tế tại Garage Bến Thành" class="max-h-[80vh] w-auto rounded-xl shadow-2xl object-contain">
            <p id="lightboxCaption" class="text-white text-xs sm:text-sm mt-3 text-center"></p>
        </div>
    </div>

    <!-- ==================== MODAL XEM CHI TIẾT BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-50 bg-black/70 hidden items-center justify-center p-3 sm:p-6">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white border-b border-slate-200 px-5 py-3.5 flex items-center justify-between">
                <span id="articleModalCat" class="text-xs font-bold uppercase text-brand-primary">Tin tức</span>
                <button id="articleModalClose" type="button" class="p-1.5 rounded-lg hover:bg-slate-100 text-slate-600">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
            <div class="p-5 sm:p-6 space-y-4">
                <img id="articleModalImg" src="" alt="" class="w-full h-56 sm:h-64 object-cover rounded-xl bg-slate-100">
                <h3 id="articleModalTitle" class="text-lg sm:text-xl font-extrabold text-brand-navy leading-snug"></h3>
                <div id="articleModalBody" class="text-sm text-slate-600 leading-relaxed space-y-3"></div>
                <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-3">
                    <a href="tel:0905320932" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold">Hotline Tư Vấn: 0905 320 932</a>
                    <button type="button" onclick="closeArticleModal(); selectServiceAndScroll('Bảo dưỡng định kỳ')"
                        class="px-4 py-2 rounded-lg bg-brand-navy text-white text-xs font-bold">Đặt Lịch Kiểm Tra Xe</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST GỌN NHẸ ==================== -->
    <div id="toastMessage"
        class="fixed bottom-16 md:bottom-6 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-full bg-brand-navy text-white text-xs sm:text-sm font-semibold shadow-xl opacity-0 pointer-events-none transition-opacity duration-300 whitespace-nowrap">
    </div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh trực tiếp từ Google Drive ID và cơ chế dự phòng đa tầng
         * Giúp ảnh Google Drive hiển thị ổn định trên cả điện thoại và máy tính
         */
        function getDriveImageUrl(id) {
            return `https://lh3.googleusercontent.com/d/${id}`;
        }

        function attachDriveImageFallback(imgElement) {
            if (!imgElement) return;
            imgElement.addEventListener('error', function () {
                const driveId = this.getAttribute('data-drive-id');
                const step = parseInt(this.getAttribute('data-fallback-step') || '0', 10);
                if (driveId && step === 0) {
                    this.setAttribute('data-fallback-step', '1');
                    this.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w1000`;
                } else if (step <= 1) {
                    this.setAttribute('data-fallback-step', '2');
                    const altText = encodeURIComponent(this.alt || 'Garage Ben Thanh');
                    this.src = `https://placehold.co/800x500/0F2544/FFFFFF?text=${altText}`;
                }
            });
        }

        // Gắn dự phòng cho toàn bộ ảnh tĩnh trên trang
        document.querySelectorAll('img[data-drive-id]').forEach(attachDriveImageFallback);

        /**
         * DỮ LIỆU DANH MỤC SẢN PHẨM & GÓI DỊCH VỤ THỰC TẾ TẠI GARAGE BẾN THÀNH
         * Tên sản phẩm chuẩn thực tế, gọn rõ ràng để hiển thị đủ 100% trên lưới 2 cột điện thoại
         */
        const PRODUCTS = [
            {
                id: 'sp-1',
                name: 'Gói Bảo Dưỡng Định Kỳ Cấp 5.000km (Nhớt & Lọc)',
                category: 'bao-duong',
                price: 650000,
                priceDisplay: '650.000đ',
                driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
            },
            {
                id: 'sp-2',
                name: 'Gói Bảo Dưỡng Cấp 10.000km – 40.000km Toàn Diện',
                category: 'bao-duong',
                price: 1450000,
                priceDisplay: '1.450.000đ',
                driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy'
            },
            {
                id: 'sp-3',
                name: 'Combo Lọc Nhớt, Lọc Gió Động Cơ & Lọc Điều Hòa',
                category: 'bao-duong',
                price: 550000,
                priceDisplay: '550.000đ',
                driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r'
            },
            {
                id: 'sp-4',
                name: 'Đại Tu Động Cơ & Xử Lý Chảy Nhớt, Máy Yếu',
                category: 'dong-co',
                price: 0,
                priceDisplay: 'Liên hệ báo giá',
                driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
            },
            {
                id: 'sp-5',
                name: 'Sửa Chữa Hộp Số Tự Động & Thay Dầu Hộp Số',
                category: 'dong-co',
                price: 1850000,
                priceDisplay: 'Từ 1.850.000đ',
                driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY'
            },
            {
                id: 'sp-6',
                name: 'Cân Chỉnh Thước Lái & Thay Rô-Tuyn Gầm Xe',
                category: 'gam-phanh',
                price: 600000,
                priceDisplay: 'Từ 600.000đ',
                driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
            },
            {
                id: 'sp-7',
                name: 'Bảo Dưỡng Hệ Thống Phanh & Thay Phuộc Giảm Xóc',
                category: 'gam-phanh',
                price: 450000,
                priceDisplay: 'Từ 450.000đ',
                driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr'
            },
            {
                id: 'sp-8',
                name: 'Vệ Sinh Dàn Lạnh & Bơm Gas Điều Hòa Ô Tô',
                category: 'dien-lanh',
                price: 550000,
                priceDisplay: '550.000đ',
                driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
            },
            {
                id: 'sp-9',
                name: 'Chẩn Đoán Lỗi Hộp Đen & Sửa Máy Phát, Khởi Động',
                category: 'dien-lanh',
                price: 350000,
                priceDisplay: 'Từ 350.000đ',
                driveId: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN'
            },
            {
                id: 'sp-10',
                name: 'Cứu Hộ Kích Bình Ắc Quy, Thay Lốp & Cẩu Kéo 24/7',
                category: 'cuu-ho',
                price: 300000,
                priceDisplay: 'Từ 300.000đ',
                driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514'
            }
        ];

        /**
         * DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARAGE BẾN THÀNH (ĐÚNG ID GOOGLE DRIVE)
         */
        const GARAGE_GALLERY = [
            { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và bảo dưỡng ô tô tại Garage Bến Thành' },
            { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Không gian xưởng sửa chữa tại 34 Ông Ích Đường, Cẩm Lệ' },
            { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kỹ thuật viên kiểm tra và sửa chữa xe trực tiếp trên cầu nâng' },
            { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Hệ thống trang thiết bị phục vụ sửa chữa đa dạng dòng xe' },
            { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Quy trình bảo dưỡng định kỳ và kiểm tra khoang động cơ' },
            { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Sửa chữa chuyên sâu động cơ – hộp số tại Garage Bến Thành' },
            { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Kiểm tra hệ thống gầm, thước lái và phanh an toàn' },
            { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Chẩn đoán lỗi điện và bảo dưỡng hệ thống điều hòa ô tô' },
            { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Bàn giao xe sạch sẽ, kiểm tra kỹ lưỡng trước khi xuất xưởng' }
        ];

        /**
         * DỮ LIỆU 3 BÀI VIẾT TIN TỨC (ĐÚNG 3 ẢNH GOOGLE DRIVE NGƯỜI DÙNG CUNG CẤP)
         */
        const NEWS_ARTICLES = [
            {
                id: 'news-1',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                date: '20/11/2026',
                title: 'Lịch Bảo Dưỡng Ô Tô Theo Cấp 5.000km – 10.000km – 40.000km Chủ Xe Cần Nhớ',
                excerpt: 'Nắm rõ các mốc thay nhớt, lọc nhớt, lọc gió và kiểm tra gầm phanh giúp kéo dài tuổi thọ động cơ và tiết kiệm chi phí sửa chữa lớn.',
                driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                content: [
                    'Bảo dưỡng định kỳ là yếu tố quan trọng nhất giúp chiếc xe của bạn luôn vận hành ổn định, êm ái và an toàn trên mọi cung đường tại Đà Nẵng.',
                    'Ở mốc 5.000km: Chủ xe nên thay nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, dầu phanh và áp suất lốp.',
                    'Ở mốc 10.000km – 20.000km: Thay lọc nhớt, đảo lốp, vệ sinh hệ thống phanh 4 bánh, kiểm tra rô-tuyn và phuộc giảm xóc.',
                    'Ở mốc 40.000km (cấp lớn): Thay dầu hộp số, dầu phanh, nước làm mát, bugi, lọc nhiên liệu và kiểm tra dây curoa tổng. Hãy ghé Garage Bến Thành – 34 Ông Ích Đường để được kiểm tra miễn phí và tư vấn hạng mục cần thiết nhất.'
                ]
            },
            {
                id: 'news-2',
                category: 'ky-thuat',
                categoryLabel: 'Kỹ thuật sửa chữa',
                date: '14/11/2026',
                title: 'Dấu Hiệu Nhận Biết Hệ Thống Gầm – Lái – Phanh Đang Gặp Sự Cố Cần Kiểm Tra',
                excerpt: 'Xe có tiếng kêu lục cục khi qua gờ giảm tốc, vô lăng bị lệch hay phanh kêu ken két là những cảnh báo an toàn không nên bỏ qua.',
                driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                content: [
                    'Hệ thống gầm, thước lái và phanh ảnh hưởng trực tiếp tới khả năng kiểm soát xe và sự an toàn của hành khách.',
                    'Khi xe xuất hiện tiếng kêu lục cục dưới gầm, lốp mòn không đều, vô lăng rung lắc ở tốc độ cao hoặc phanh bị hụt, rất có thể rô-tuyn, cao su càng A, phuộc giảm xóc hoặc má phanh đã xuống cấp.',
                    'Tại Garage Bến Thành, kỹ thuật viên sẽ nâng cầu kiểm tra tổng thể gầm – lái – phanh, cân chỉnh thước lái chuẩn xác và thay thế phụ tùng đúng thông số hãng.'
                ]
            },
            {
                id: 'news-3',
                category: 'an-toan',
                categoryLabel: 'Kinh nghiệm lái xe',
                date: '05/11/2026',
                title: 'Cách Xử Lý Khi Xe Hết Bình Ắc Quy, Điều Hòa Kém Mát Hoặc Gặp Sự Cố Dọc Đường',
                excerpt: 'Hướng dẫn các bước xử lý bình tĩnh, đảm bảo an toàn và gọi đội cứu hộ ô tô 24/7 nhanh chóng tại khu vực Đà Nẵng.',
                driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                content: [
                    'Trong quá trình sử dụng xe, tình trạng hết bình ắc quy do quên tắt đèn, thủng lốp bất ngờ hay điều hòa mất lạnh giữa trời nắng nóng có thể xảy ra bất kỳ lúc nào.',
                    'Trước tiên, hãy đưa xe vào lề đường an toàn, bật đèn cảnh báo nguy hiểm và đặt vật cảnh báo phía sau xe. Không cố đề máy liên tục khi bình yếu hoặc xe đang báo quá nhiệt động cơ.',
                    'Liên hệ ngay Hotline cứu hộ 24/7 của Garage Bến Thành qua số 0905 320 932 để được hỗ trợ kích bình tận nơi, thay lốp dự phòng hoặc cẩu kéo về xưởng 34 Ông Ích Đường nhanh chóng nhất.'
                ]
            }
        ];

        /* ==================== 1. SLIDER 2 BANNER TỰ TRƯỢT ==================== */
        (function initHeroSlider() {
            const track = document.getElementById('sliderTrack');
            const dots = document.querySelectorAll('.slider-dot');
            const prevBtn = document.getElementById('sliderPrev');
            const nextBtn = document.getElementById('sliderNext');
            const sliderBox = document.getElementById('heroSlider');
            let currentSlide = 0;
            const totalSlides = 2;
            let autoTimer = null;

            function goToSlide(index) {
                currentSlide = (index + totalSlides) % totalSlides;
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
                dots.forEach((dot, i) => {
                    if (i === currentSlide) {
                        dot.classList.remove('w-2.5', 'bg-white/50');
                        dot.classList.add('w-6', 'bg-white');
                    } else {
                        dot.classList.remove('w-6', 'bg-white');
                        dot.classList.add('w-2.5', 'bg-white/50');
                    }
                });
            }

            function startAutoPlay() {
                stopAutoPlay();
                autoTimer = setInterval(() => goToSlide(currentSlide + 1), 5000);
            }

            function stopAutoPlay() {
                if (autoTimer) clearInterval(autoTimer);
            }

            if (prevBtn) prevBtn.addEventListener('click', () => { goToSlide(currentSlide - 1); startAutoPlay(); });
            if (nextBtn) nextBtn.addEventListener('click', () => { goToSlide(currentSlide + 1); startAutoPlay(); });
            dots.forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.getAttribute('data-slide'), 10));
                    startAutoPlay();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại
            let touchStartX = 0;
            sliderBox.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
                stopAutoPlay();
            }, { passive: true });
            sliderBox.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startAutoPlay();
            }, { passive: true });

            startAutoPlay();
        })();

        /* ==================== 2. RENDER SẢN PHẨM & LỌC / TÌM KIẾM ==================== */
        let activeProductFilter = 'all';
        let activeSearchKeyword = '';

        function renderProducts() {
            const grid = document.getElementById('productGrid');
            const statusBanner = document.getElementById('searchStatusBanner');
            const statusText = document.getElementById('searchStatusText');

            const filtered = PRODUCTS.filter(item => {
                const matchCat = activeProductFilter === 'all' || item.category === activeProductFilter;
                const matchSearch = !activeSearchKeyword ||
                    item.name.toLowerCase().includes(activeSearchKeyword.toLowerCase());
                return matchCat && matchSearch;
            });

            if (activeSearchKeyword) {
                statusBanner.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${filtered.length} kết quả cho từ khóa "${activeSearchKeyword}"`;
            } else {
                statusBanner.classList.add('hidden');
            }

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full py-10 text-center bg-slate-50 rounded-xl border border-slate-200">
                        <p class="text-sm font-semibold text-slate-700">Không tìm thấy dịch vụ hoặc sản phẩm phù hợp.</p>
                        <button type="button" onclick="resetProductFilters()" class="mt-3 px-4 py-2 rounded-lg bg-brand-navy text-white text-xs font-bold">
                            Xem tất cả danh mục
                        </button>
                    </div>`;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col">
                    <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                        <img data-drive-id="${item.driveId}"
                             src="${getDriveImageUrl(item.driveId)}"
                             alt="${item.name}"
                             class="w-full h-full object-cover hover:scale-105 transition duration-500">
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                        <!-- Tên sản phẩm hiển thị đầy đủ, không cắt chữ, không tràn viền trên 2 cột mobile -->
                        <h3 class="text-xs sm:text-[13px] md:text-sm font-bold text-brand-navy leading-snug break-words">
                            ${item.name}
                        </h3>
                        <div class="space-y-2 pt-1">
                            <p class="text-xs sm:text-sm font-extrabold text-brand-primary">${item.priceDisplay}</p>
                            <button type="button" onclick="addToCart('${item.id}')"
                                class="w-full py-2 px-2 rounded-lg bg-slate-100 hover:bg-brand-primary hover:text-white text-brand-navy font-semibold text-[11px] sm:text-xs transition">
                                + Thêm vào giỏ
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');

            grid.querySelectorAll('img[data-drive-id]').forEach(attachDriveImageFallback);
        }

        function resetProductFilters() {
            activeProductFilter = 'all';
            activeSearchKeyword = '';
            document.getElementById('headerSearchInput').value = '';
            updateProductTabStyles();
            renderProducts();
        }

        function updateProductTabStyles() {
            document.querySelectorAll('.product-tab').forEach(btn => {
                const isMatch = btn.getAttribute('data-filter') === activeProductFilter;
                btn.className = isMatch
                    ? 'product-tab active shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition'
                    : 'product-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
            });
        }

        document.querySelectorAll('.product-tab').forEach(btn => {
            btn.addEventListener('click', () => {
                activeProductFilter = btn.getAttribute('data-filter');
                updateProductTabStyles();
                renderProducts();
            });
        });

        // Xử lý tìm kiếm trên Header
        document.getElementById('headerSearchForm').addEventListener('submit', function (e) {
            e.preventDefault();
            activeSearchKeyword = document.getElementById('headerSearchInput').value.trim();
            renderProducts();
            document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
        });
        document.getElementById('clearSearchBtn').addEventListener('click', resetProductFilters);

        /* ==================== 3. RENDER 9 ẢNH THỰC TẾ TẠI GARA & LIGHTBOX ==================== */
        function renderGallery() {
            const container = document.getElementById('garageGalleryGrid');
            container.innerHTML = GARAGE_GALLERY.map((photo, idx) => `
                <button type="button" onclick="openLightbox(${idx})"
                    class="group relative aspect-[4/3] w-full rounded-xl overflow-hidden bg-slate-100 border border-slate-200 shadow-sm focus:outline-none">
                    <img data-drive-id="${photo.id}"
                         src="${getDriveImageUrl(photo.id)}"
                         alt="${photo.caption}"
                         class="w-full h-full object-cover group-hover:scale-105 transition duration-500">
                </button>
            `).join('');
            container.querySelectorAll('img[data-drive-id]').forEach(attachDriveImageFallback);
        }

        function openLightbox(index) {
            const photo = GARAGE_GALLERY[index];
            const modal = document.getElementById('lightboxModal');
            const img = document.getElementById('lightboxImg');
            const caption = document.getElementById('lightboxCaption');
            img.setAttribute('data-drive-id', photo.id);
            img.removeAttribute('data-fallback-step');
            img.src = getDriveImageUrl(photo.id);
            caption.textContent = photo.caption;
            attachDriveImageFallback(img);
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeLightbox() {
            const modal = document.getElementById('lightboxModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }
        document.getElementById('lightboxClose').addEventListener('click', closeLightbox);
        document.getElementById('lightboxModal').addEventListener('click', function (e) {
            if (e.target === this) closeLightbox();
        });

        /* ==================== 4. RENDER DANH MỤC BÀI VIẾT & TIN TỨC ==================== */
        let activeNewsCategory = 'all';

        function renderNews() {
            const grid = document.getElementById('newsGrid');
            const list = NEWS_ARTICLES.filter(a => activeNewsCategory === 'all' || a.category === activeNewsCategory);

            grid.innerHTML = list.map(article => `
                <article class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-sm hover:shadow-md transition flex flex-col">
                    <button type="button" onclick="openArticleModal('${article.id}')" class="aspect-[16/10] w-full overflow-hidden bg-slate-100 block text-left">
                        <img data-drive-id="${article.driveId}"
                             src="${getDriveImageUrl(article.driveId)}"
                             alt="${article.title}"
                             class="w-full h-full object-cover hover:scale-105 transition duration-500">
                    </button>
                    <div class="p-5 flex-1 flex flex-col">
                        <div class="flex items-center justify-between text-[11px] font-semibold text-slate-500 mb-2">
                            <span class="text-brand-primary">${article.categoryLabel}</span>
                            <span>${article.date}</span>
                        </div>
                        <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug hover:text-brand-primary transition cursor-pointer"
                            onclick="openArticleModal('${article.id}')">
                            ${article.title}
                        </h3>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed flex-1">
                            ${article.excerpt}
                        </p>
                        <div class="mt-4 pt-3 border-t border-slate-100">
                            <button type="button" onclick="openArticleModal('${article.id}')"
                                class="text-xs sm:text-sm font-bold text-brand-primary hover:underline">
                                Đọc chi tiết &rarr;
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
            grid.querySelectorAll('img[data-drive-id]').forEach(attachDriveImageFallback);
        }

        document.querySelectorAll('.news-tab').forEach(btn => {
            btn.addEventListener('click', () => {
                activeNewsCategory = btn.getAttribute('data-news-cat');
                document.querySelectorAll('.news-tab').forEach(b => {
                    const active = b.getAttribute('data-news-cat') === activeNewsCategory;
                    b.className = active
                        ? 'news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white transition'
                        : 'news-tab shrink-0 whitespace-nowrap px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition';
                });
                renderNews();
            });
        });

        function openArticleModal(articleId) {
            const article = NEWS_ARTICLES.find(a => a.id === articleId);
            if (!article) return;
            document.getElementById('articleModalCat').textContent = `${article.categoryLabel} • ${article.date}`;
            document.getElementById('articleModalTitle').textContent = article.title;
            const img = document.getElementById('articleModalImg');
            img.setAttribute('data-drive-id', article.driveId);
            img.removeAttribute('data-fallback-step');
            img.src = getDriveImageUrl(article.driveId);
            img.alt = article.title;
            attachDriveImageFallback(img);
            document.getElementById('articleModalBody').innerHTML = article.content.map(p => `<p>${p}</p>`).join('');
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }
        document.getElementById('articleModalClose').addEventListener('click', closeArticleModal);
        document.getElementById('articleModal').addEventListener('click', function (e) {
            if (e.target === this) closeArticleModal();
        });

        /* ==================== 5. GIỎ HÀNG DỊCH VỤ ==================== */
        let cart = [];

        function formatVnd(amount) {
            return amount.toLocaleString('vi-VN') + 'đ';
        }

        function showToast(msg) {
            const toast = document.getElementById('toastMessage');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            toast.classList.add('opacity-100');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                toast.classList.remove('opacity-100');
                toast.classList.add('opacity-0');
            }, 2400);
        }

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalText = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            badge.textContent = totalQty;

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center text-slate-500 text-sm">
                        <p>Chưa có dịch vụ nào trong giỏ hàng.</p>
                        <p class="text-xs mt-1">Hãy chọn gói bảo dưỡng hoặc phụ tùng để nhận báo giá nhanh.</p>
                    </div>`;
                totalText.textContent = '0đ';
                return;
            }

            let totalMoney = 0;
            container.innerHTML = cart.map(item => {
                totalMoney += item.price * item.qty;
                return `
                    <div class="flex gap-3 p-2.5 rounded-xl bg-slate-50 border border-slate-200">
                        <img src="${getDriveImageUrl(item.driveId)}" data-drive-id="${item.driveId}" alt="${item.name}"
                             class="w-16 h-14 rounded-lg object-cover shrink-0 bg-slate-200">
                        <div class="flex-1 min-w-0">
                            <p class="text-xs font-bold text-brand-navy leading-snug">${item.name}</p>
                            <p class="text-xs font-bold text-brand-primary mt-1">${item.priceDisplay}</p>
                            <div class="flex items-center gap-2 mt-1.5">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)"
                                    class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold">-</button>
                                <span class="text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)"
                                    class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold">+</button>
                            </div>
                        </div>
                    </div>`;
            }).join('');

            container.querySelectorAll('img[data-drive-id]').forEach(attachDriveImageFallback);
            totalText.textContent = totalMoney > 0 ? formatVnd(totalMoney) : 'Liên hệ báo giá';
        }

        function openCartDrawer() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCartDrawer() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
        document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
        document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

        document.getElementById('cartCheckoutBtn').addEventListener('click', function () {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 dịch vụ trước khi đặt lịch');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            document.getElementById('qNote').value = `Yêu cầu đặt lịch các hạng mục: ${summary}`;
            closeCartDrawer();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách dịch vụ vào Form báo giá');
        });

        /* ==================== 6. MENU MOBILE DRAWER & FORM BÁO GIÁ ==================== */
        function openMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }
        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('mobileDrawerClose').addEventListener('click', closeMobileMenu);
        document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(link => {
            link.addEventListener('click', closeMobileMenu);
        });

        function selectServiceAndScroll(serviceName) {
            const selectEl = document.getElementById('qService');
            if (selectEl) {
                selectEl.value = serviceName;
            }
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        }

        document.getElementById('quoteForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const successBox = document.getElementById('quoteSuccessBox');
            successBox.classList.remove('hidden');
            this.reset();
            showToast('Đã gửi yêu cầu báo giá thành công!');
        });

        // Khởi tạo toàn bộ dữ liệu khi tải trang
        window.addEventListener('DOMContentLoaded', function () {
            renderProducts();
            renderGallery();
            renderNews();
            updateCartUI();
        });
    </script>
</body>
</html>
