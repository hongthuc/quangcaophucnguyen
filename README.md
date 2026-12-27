<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>In ấn Quảng cáo Phúc Nguyễn - Thiết Kế & Thi Công Bảng Hiệu Tại Điện Bàn, Đà Nẵng</title>
  <meta name="description" content="In ấn quảng cáo Phúc Nguyễn (quangcaophucnguyen.com) chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu, vách CNC chuyên nghiệp tại Điện Bàn, Đà Nẵng. Hotline: 0799.454.368.">

  <!-- Meta Thumbnail / Open Graph sử dụng logo website khi chia sẻ đường dẫn -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://quangcaophucnguyen.com/">
  <meta property="og:title" content="In ấn Quảng cáo Phúc Nguyễn - quangcaophucnguyen.com">
  <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu uy tín tại Điện Bàn, Đà Nẵng. Hotline/Zalo: 0799.454.368.">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w1000">
  <meta property="og:image:width" content="1000">
  <meta property="og:image:height" content="1000">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="In ấn Quảng cáo Phúc Nguyễn - quangcaophucnguyen.com">
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Điện Bàn, Đà Nẵng - Hotline: 0799.454.368">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w1000">
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w256">

  <!-- Font Inter & Tailwind CSS -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script src="https://cdn.tailwindcss.com"></script>

  <script>
    /* Cấu hình màu sắc đồng bộ theo tông logo In ấn Quảng cáo Phúc Nguyễn (Xanh Navy - Đỏ Quảng Cáo - Vàng Gold) */
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3D7A',      /* Xanh navy chủ đạo */
              dark: '#072852',         /* Xanh đậm */
              accent: '#D9232E',       /* Đỏ nổi bật cho giá & giảm giá Flatsome */
              accentHover: '#B91C1C',
              gold: '#F59E0B',         /* Vàng điểm nhấn */
              light: '#F4F7FB',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Chống tràn viền ngang, chống lệch sang phải trên mọi thiết bị */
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
      background-color: #ffffff;
      color: #222222;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng đúng 98% kích thước màn hình */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Tỷ lệ kích thước Banner chuẩn: Mobile 300x250 px, Desktop 1920x1000 px */
    .hero-slider-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-slider-box {
        aspect-ratio: 1920 / 1000;
        max-height: 780px;
      }
    }

    /* Hiệu ứng trượt mượt mà cho 2 ảnh banner */
    .hero-slides-track {
      display: flex;
      width: 200%;
      height: 100%;
      transition: transform 0.7s cubic-bezier(0.25, 0.8, 0.25, 1);
    }
    .hero-slide-item {
      width: 50%;
      height: 100%;
      flex-shrink: 0;
      position: relative;
      overflow: hidden;
    }

    /* Tiêu đề danh mục chuẩn Flatsome UX Builder */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      padding-bottom: 8px;
      margin-bottom: 16px;
      gap: 8px;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid #0B3D7A;
      color: #0B3D7A;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.01em;
    }

    /* Menu dropdown chuẩn Flatsome trên máy tính */
    .nav-dropdown-parent {
      position: relative;
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      position: absolute;
      top: 100%;
      left: 0;
      z-index: 60;
      min-width: 260px;
    }
    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Ẩn thanh cuộn nhưng vẫn cho vuốt mượt trên dải lọc danh mục di động */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng tỏa sóng nhẹ cho các nút liên hệ nổi Zalo - Facebook - Hotline */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 35, 46, 0.45); }
      70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(217, 35, 46, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 35, 46, 0); }
    }
    .btn-hotline-pulse {
      animation: pulseRing 2.2s infinite;
    }

    /* Đảm bảo tên sản phẩm chuẩn Flatsome không bị mất chữ, tràn khung */
    .product-title-flatsome {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 500;
      color: #1f2937;
      word-break: break-word;
      overflow-wrap: anywhere;
    }
    @media (min-width: 640px) {
      .product-title-flatsome {
        font-size: 13.5px;
      }
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased">

  <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG GỌN GÀNG, KHÔNG NÚT GỌI NGAY) ==================== -->
  <header class="sticky top-0 z-50 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- HÀNG 1: Logo gọn nhỏ, Thanh tìm kiếm, Giỏ hàng -->
    <div class="border-b border-slate-100">
      <div class="site-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu di động + Logo nhỏ gọn -->
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" onclick="toggleMobileMenu(true)" aria-label="Mở danh mục"
            class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-50 active:scale-95 transition">
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 shrink-0">
            <img
              src="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w400"
              alt="Logo In ấn quảng cáo Phúc Nguyễn"
              class="h-8 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
              onerror="handleDriveImageError(this, '1JjO5gc0knOObS5j2jFNvptXHf10tocgd', 'PHUC NGUYEN')"
            >
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">QUẢNG CÁO PHÚC NGUYỄN</span>
              <span class="text-[10px] text-slate-500 font-medium">quangcaophucnguyen.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở giữa hàng trên -->
        <form onsubmit="handleSearchSubmit(event)" class="flex-1 max-w-xl mx-1 sm:mx-3">
          <div class="relative flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
              oninput="handleLiveSearch(this.value)"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng bên phải hàng trên -->
        <div class="flex items-center shrink-0">
          <button type="button" onclick="toggleCartDrawer(true)" aria-label="Giỏ hàng"
            class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-slate-200 bg-slate-50 hover:border-brand-primary hover:bg-white text-brand-primary font-semibold text-xs sm:text-sm transition">
            <i class="fa-solid fa-bag-shopping text-sm sm:text-base"></i>
            <span class="hidden md:inline">Giỏ hàng</span>
            <span id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-brand-accent rounded-full">0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG 2: Thanh Danh Mục Máy Tính (1 hàng gọn gàng, chữ nhỏ, tuyệt đối không xuống dòng) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-primary text-white w-full">
      <div class="site-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              TRANG CHỦ
            </a>
          </li>

          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-2">
              <a href="#cat-chu-noi" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Bảng hiệu chữ nổi</a>
              <a href="#cat-hop-den" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Bảng hiệu hộp đèn</a>
              <a href="#cat-den-led" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Bảng hiệu đèn LED & Điện tử</a>
              <a href="#cat-mat-dung" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Mặt dựng & Trang trí nội ngoại thất</a>
              <a href="#cat-nganh-nghe" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Dịch vụ theo ngành nghề</a>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="nav-dropdown-parent shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-2">
              <a href="#du-an" onclick="scrollToProject(0)" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" onclick="scrollToProject(1)" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Hộp đèn / LED vẫy</a>
              <a href="#du-an" onclick="scrollToProject(2)" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" onclick="scrollToProject(3)" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary whitespace-nowrap">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              BẢNG GIÁ
            </a>
          </li>

          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              TIN TỨC
            </a>
          </li>

          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Dải danh mục trượt ngang gọn đẹp trên điện thoại -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/15">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Dự án đã làm</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (OFF-CANVAS FLATSOME) ==================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 z-[70] hidden">
    <div onclick="toggleMobileMenu(false)" class="absolute inset-0 bg-black/50 backdrop-blur-[1px]"></div>
    <aside class="relative w-[82%] max-w-[310px] h-full bg-white shadow-2xl flex flex-col overflow-y-auto">
      <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
        <span class="text-xs font-bold uppercase tracking-wide">Danh mục website</span>
        <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark text-sm"></i>
        </button>
      </div>
      <ul class="divide-y divide-slate-100 text-xs font-semibold text-slate-800">
        <li><a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">TRANG CHỦ</a></li>
        <li><a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">GIỚI THIỆU</a></li>
        <li>
          <a href="#dich-vu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 bg-slate-50 text-brand-primary uppercase">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
          <ul class="bg-white pl-6 pr-4 py-1 space-y-1 text-[12px] font-medium text-slate-600">
            <li><a href="#cat-chu-noi" onclick="toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-primary">• Bảng hiệu chữ nổi</a></li>
            <li><a href="#cat-hop-den" onclick="toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-primary">• Bảng hiệu hộp đèn</a></li>
            <li><a href="#cat-den-led" onclick="toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-primary">• Bảng hiệu đèn LED & Điện tử</a></li>
            <li><a href="#cat-mat-dung" onclick="toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-primary">• Mặt dựng & Trang trí nội ngoại thất</a></li>
            <li><a href="#cat-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-1.5 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a></li>
          </ul>
        </li>
        <li><a href="#du-an" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">DỰ ÁN ĐÃ LÀM</a></li>
        <li><a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">BẢNG GIÁ</a></li>
        <li><a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">TIN TỨC</a></li>
        <li><a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 hover:bg-slate-50 uppercase">LIÊN HỆ</a></li>
      </ul>
      <div class="mt-auto p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
        <p class="font-bold text-brand-primary">In ấn Quảng cáo Phúc Nguyễn</p>
        <p><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>119 QL1A, Điện Bàn, Đà Nẵng</p>
        <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>0799.454.368</p>
      </div>
    </aside>
  </div>

  <!-- ==================== BANNER TỰ TRƯỢT 2 ẢNH (3 GIÂY) - DESKTOP 1920x1000 / MOBILE 300x250 ==================== -->
  <section id="trang-chu" class="w-full pt-2 sm:pt-3 pb-4">
    <div class="site-container">
      <div class="hero-slider-box rounded-xl shadow-md border border-slate-200 bg-brand-dark select-none"
           onmouseenter="pauseHeroSlider()" onmouseleave="resumeHeroSlider()">

        <!-- Track chứa 2 Slide có kích thước bằng nhau hoàn toàn -->
        <div id="heroSlidesTrack" class="hero-slides-track">

          <!-- SLIDE 1 -->
          <div class="hero-slide-item bg-gradient-to-br from-[#072247] via-[#0B3D7A] to-[#134E9B]">
            <!-- Ảnh nền trang trí nhẹ bên trong khung banner -->
            <img
              src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1200"
              alt="Thi công bảng hiệu chữ nổi Phúc Nguyễn"
              class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-25 pointer-events-none"
              onerror="handleDriveImageError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'BANNER 1')"
            >
            <div class="absolute inset-0 bg-gradient-to-r from-[#061C3B]/95 via-[#0B3D7A]/80 to-[#061C3B]/60"></div>

            <!-- Vùng an toàn cách xa viền banner (đảm bảo không mất chữ trên điện thoại 300x250 lẫn máy tính 1920x1000) -->
            <div class="relative z-10 w-full h-full flex items-center justify-between px-8 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-16 gap-6">
              <div class="w-full md:w-[58%] flex flex-col justify-center items-start text-left space-y-2 sm:space-y-3.5 lg:space-y-5">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-wider text-amber-300">
                  IN ẤN QUẢNG CÁO PHÚC NGUYỄN • ĐIỆN BÀN, ĐÀ NẴNG
                </p>
                <h1 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-4xl xl:text-5xl font-extrabold text-white drop-shadow">
                  THIẾT KẾ & THI CÔNG BẢNG HIỆU QUẢNG CÁO TRỌN GÓI
                </h1>
                <p class="text-[11px] leading-relaxed sm:text-sm lg:text-lg text-slate-100 max-w-xl">
                  Chuyên chữ nổi Mica, Inox 304, Hộp đèn LED, Mặt dựng Alu và Vách ngăn CNC bền đẹp, sắc nét.
                </p>
                <div class="pt-1 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bao-gia-form" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                    <span>Nhận báo giá ngay</span>
                    <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-5 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-[11px] sm:text-sm lg:text-base transition">
                    <span>Xem mẫu bảng hiệu</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh minh họa nằm gọn trong banner trên máy tính/tablet -->
              <div class="hidden md:flex w-[38%] h-[78%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 p-1.5">
                  <img
                    src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w900"
                    alt="Chữ nổi inox vàng đồng 304"
                    class="w-full h-full object-cover rounded-lg"
                    onerror="handleDriveImageError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'CHU NOI INOX')"
                  >
                </div>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="hero-slide-item bg-gradient-to-br from-[#7F131B] via-[#B41C26] to-[#0B3D7A]">
            <img
              src="https://lh3.googleusercontent.com/d/1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5=w1200"
              alt="Xưởng In ấn Quảng cáo Phúc Nguyễn Điện Bàn"
              class="absolute inset-0 w-full h-full object-cover opacity-20 md:opacity-25 pointer-events-none"
              onerror="handleDriveImageError(this, '1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5', 'BANNER 2')"
            >
            <div class="absolute inset-0 bg-gradient-to-r from-[#5C0D14]/95 via-[#9A1B23]/80 to-[#0B3D7A]/75"></div>

            <!-- Vùng an toàn cách xa viền banner -->
            <div class="relative z-10 w-full h-full flex items-center justify-between px-8 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-16 gap-6">
              <div class="w-full md:w-[58%] flex flex-col justify-center items-start text-left space-y-2 sm:space-y-3.5 lg:space-y-5">
                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-wider text-amber-300">
                  XƯỞNG GIA CÔNG TRỰC TIẾP • GIÁ GỐC TẬN XƯỞNG
                </p>
                <h2 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-4xl xl:text-5xl font-extrabold text-white drop-shadow">
                  KHẢO SÁT MIỄN PHÍ – THI CÔNG NHANH – BẢO HÀNH DÀI HẠN
                </h2>
                <p class="text-[11px] leading-relaxed sm:text-sm lg:text-lg text-slate-100 max-w-xl">
                  Giảm đến 15% cho Spa, Quán Cafe, Shop thời trang và Công ty đặt thi công trọn gói tại Điện Bàn – Đà Nẵng.
                </p>
                <div class="pt-1 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#du-an" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-amber-400 hover:bg-amber-300 text-slate-900 font-bold text-[11px] sm:text-sm lg:text-base shadow-lg transition">
                    <span>Xem dự án đã làm</span>
                    <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-5 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-[11px] sm:text-sm lg:text-base transition">
                    <span>Xem bảng giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh xưởng thực tế nằm gọn trong banner trên máy tính/tablet -->
              <div class="hidden md:flex w-[38%] h-[78%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 p-1.5">
                  <img
                    src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w900"
                    alt="Công trình thi công mặt dựng Alu thực tế"
                    class="w-full h-full object-cover rounded-lg"
                    onerror="handleDriveImageError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'CONG TRINH THUC TE')"
                  >
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển slide trái/phải gọn sát mép không đè chữ -->
        <button type="button" onclick="prevHeroSlide()" aria-label="Slide trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
          <i class="fa-solid fa-chevron-left text-[10px] sm:text-sm"></i>
        </button>
        <button type="button" onclick="nextHeroSlide()" aria-label="Slide tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
          <i class="fa-solid fa-chevron-right text-[10px] sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo vị trí slide -->
        <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToHeroSlide(0)" id="heroDot0" aria-label="Banner 1" class="w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-white transition-all"></button>
          <button type="button" onclick="goToHeroSlide(1)" id="heroDot1" aria-label="Banner 2" class="w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== KẾT QUẢ TÌM KIẾM NHANH (CHỈ HIỆN KHI NGƯỜI DÙNG NHẬP TỪ KHÓA) ==================== -->
  <section id="searchResultsSection" class="hidden py-4 bg-slate-50 border-y border-slate-200">
    <div class="site-container">
      <div class="flex items-center justify-between mb-3">
        <h2 id="searchResultsHeading" class="text-sm sm:text-base font-bold text-brand-primary uppercase">Kết quả tìm kiếm</h2>
        <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-accent hover:underline">
          <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
        </button>
      </div>
      <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </div>
  </section>

  <!-- ==================== DANH MỤC SẢN PHẨM / DỊCH VỤ BẢNG HIỆU (CHUẨN FLATSOME) ==================== -->
  <main id="dich-vu" class="py-4 sm:py-6 space-y-8 sm:space-y-10">

    <!-- Thanh chuyển nhanh tới từng nhóm bảng hiệu gọn gàng -->
    <div class="site-container">
      <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-1">
        <a href="#cat-chu-noi" class="shrink-0 px-3 py-1.5 rounded-full bg-brand-light border border-slate-200 text-brand-primary hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold transition">Bảng hiệu chữ nổi</a>
        <a href="#cat-hop-den" class="shrink-0 px-3 py-1.5 rounded-full bg-brand-light border border-slate-200 text-brand-primary hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold transition">Bảng hiệu hộp đèn</a>
        <a href="#cat-den-led" class="shrink-0 px-3 py-1.5 rounded-full bg-brand-light border border-slate-200 text-brand-primary hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold transition">Bảng hiệu đèn LED & Điện tử</a>
        <a href="#cat-mat-dung" class="shrink-0 px-3 py-1.5 rounded-full bg-brand-light border border-slate-200 text-brand-primary hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold transition">Mặt dựng & Trang trí nội ngoại thất</a>
        <a href="#cat-nganh-nghe" class="shrink-0 px-3 py-1.5 rounded-full bg-brand-light border border-slate-200 text-brand-primary hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold transition">Dịch vụ theo ngành nghề</a>
      </div>
    </div>

    <!-- Container được render tự động từ dữ liệu sản phẩm chuẩn Flatsome -->
    <div id="catalogContainer" class="site-container space-y-8 sm:space-y-10"></div>

    <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="bg-slate-50 py-8 sm:py-10 border-y border-slate-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">DỰ ÁN ĐÃ LÀM</h2>
          <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn thi công &rarr;</a>
        </div>
        <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER ==================== -->
    <section id="gioi-thieu" class="site-container">
      <div class="flatsome-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">GIỚI THIỆU IN ẤN QUẢNG CÁO PHÚC NGUYỄN</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-center bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
        <div class="lg:col-span-5">
          <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5=w900"
              alt="Cửa hàng In ấn Quảng cáo Phúc Nguyễn tại Điện Bàn, Đà Nẵng"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5', 'CUA HANG PHUC NGUYEN')"
            >
          </div>
        </div>
        <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">
          <h3 class="text-base sm:text-lg font-bold text-brand-primary">
            Đơn vị thiết kế, in ấn & thi công bảng hiệu quảng cáo uy tín tại Điện Bàn, Đà Nẵng
          </h3>
          <p>
            <strong>In ấn Quảng cáo Phúc Nguyễn</strong> (<em>quangcaophucnguyen.com</em>) trực tiếp gia công và lắp đặt trọn gói các dòng bảng hiệu chữ nổi Mica, chữ Inox 304, chữ Tôn sơn tĩnh điện, hộp đèn hút nổi, hộp đèn siêu mỏng, biển LED ma trận, Neon Sign, ốp mặt dựng Alu và cắt khắc CNC Laser theo yêu cầu.
          </p>
          <p>
            Với hệ thống máy in kỹ thuật số khổ lớn, máy cắt CNC – Laser hiện đại cùng đội ngũ thợ thi công giàu kinh nghiệm tại Điện Bàn và khu vực Đà Nẵng – Quảng Nam, chúng tôi cam kết sản phẩm sắc nét, đúng tiến độ, giá tận xưởng và chế độ bảo hành minh bạch.
          </p>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">500+</div>
              <div class="text-[11px] text-slate-600">Công trình thực tế</div>
            </div>
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-accent">100%</div>
              <div class="text-[11px] text-slate-600">Gia công tại xưởng</div>
            </div>
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-primary">12–24T</div>
              <div class="text-[11px] text-slate-600">Bảo hành tận nơi</div>
            </div>
            <div class="p-3 rounded-lg bg-brand-light border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-accent">Miễn phí</div>
              <div class="text-[11px] text-slate-600">Khảo sát & lên mẫu</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="site-container">
      <div class="flatsome-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
        <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">Yêu cầu báo giá chi tiết &rarr;</a>
      </div>
      <div class="overflow-x-auto rounded-xl border border-slate-200 bg-white shadow-sm">
        <table class="w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="bg-brand-primary text-white">
              <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
              <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách cơ bản</th>
              <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn giá tham khảo</th>
              <th class="py-3 px-3 sm:px-4 font-semibold text-center whitespace-nowrap">Thao tác</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200">
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica viền Inox vàng gương</td>
              <td class="py-3 px-3 sm:px-4 text-slate-600">Mica Đài Loan dày 3mm, viền Inox 304, LED Hàn Quốc</td>
              <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">1.450.000đ / m²</td>
              <td class="py-3 px-3 sm:px-4 text-center"><button type="button" onclick="prefillQuote('Chữ nổi mica vàng, viền inox vàng gương')" class="px-3 py-1 rounded bg-brand-primary text-white text-xs hover:bg-brand-dark transition">Báo giá</button></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Inox vàng đồng 304</td>
              <td class="py-3 px-3 sm:px-4 text-slate-600">Inox 304 uốn nổi theo chiều cao chữ, không rỉ sét</td>
              <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">2.850.000đ / m²</td>
              <td class="py-3 px-3 sm:px-4 text-center"><button type="button" onclick="prefillQuote('Chữ nổi inox vàng đồng 304')" class="px-3 py-1 rounded bg-brand-primary text-white text-xs hover:bg-brand-dark transition">Báo giá</button></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng Alu ngoài trời</td>
              <td class="py-3 px-3 sm:px-4 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu PVDF/PE độ dày chuẩn</td>
              <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">620.000đ / m²</td>
              <td class="py-3 px-3 sm:px-4 text-center"><button type="button" onclick="prefillQuote('Thi công tấm Alu')" class="px-3 py-1 rounded bg-brand-primary text-white text-xs hover:bg-brand-dark transition">Báo giá</button></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn in bạt Hiflex / Hút nổi Mica</td>
              <td class="py-3 px-3 sm:px-4 text-slate-600">In KTS sắc nét, khung sắt hộp, đèn LED siêu sáng</td>
              <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">580.000đ / m²</td>
              <td class="py-3 px-3 sm:px-4 text-center"><button type="button" onclick="prefillQuote('Hộp đèn in bạt Hiflex')" class="px-3 py-1 rounded bg-brand-primary text-white text-xs hover:bg-brand-dark transition">Báo giá</button></td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Biển LED ma trận & Đèn Neon Sign</td>
              <td class="py-3 px-3 sm:px-4 text-slate-600">Điều khiển nội dung qua điện thoại, ánh sáng nổi bật</td>
              <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">1.850.000đ / m²</td>
              <td class="py-3 px-3 sm:px-4 text-center"><button type="button" onclick="prefillQuote('Biển LED ma trận / Neon Sign')" class="px-3 py-1 rounded bg-brand-primary text-white text-xs hover:bg-brand-dark transition">Báo giá</button></td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
    <section id="tin-tuc" class="site-container">
      <div class="flatsome-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">TIN TỨC & KINH NGHIỆM LÀM BẢNG HIỆU</h2>
      </div>
      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ==================== FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-form" class="bg-brand-light py-8 sm:py-10 border-y border-slate-200">
      <div class="site-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Cột trái: Form gửi yêu cầu -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm p-5 sm:p-7">
            <div class="mb-4">
              <h2 class="text-base sm:text-lg font-bold text-brand-primary uppercase">YÊU CẦU TƯ VẤN & BÁO GIÁ NHANH</h2>
              <p class="text-xs sm:text-sm text-slate-600 mt-1">Điền thông tin bên dưới, Quảng cáo Phúc Nguyễn sẽ liên hệ khảo sát và gửi báo giá chi tiết trong vòng 15 phút.</p>
            </div>
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="quoteName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="quoteName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="quotePhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="quotePhone" type="tel" required placeholder="VD: 0799.454.368"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                </div>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="quoteService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu cần làm</label>
                  <select id="quoteService"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                    <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica / LED vẫy)</option>
                    <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED / Neon Sign / Màn hình LED</option>
                    <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường">Ốp mặt dựng Alu / Vách CNC / Tranh 3D</option>
                    <option value="Bảng hiệu Spa / Cafe / Shop / Công ty">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                    <option value="Khác">Yêu cầu thiết kế riêng</option>
                  </select>
                </div>
                <div>
                  <label for="quoteSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ lắp đặt</label>
                  <input id="quoteSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m tại Điện Bàn"
                    class="w-full h-10 px-3 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary">
                </div>
              </div>
              <div>
                <label for="quoteNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung ghi chú thêm</label>
                <textarea id="quoteNote" rows="3" placeholder="Mô tả ý tưởng bảng hiệu, yêu cầu ánh sáng hoặc thời gian cần lắp đặt..."
                  class="w-full p-3 text-xs sm:text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-primary"></textarea>
              </div>
              <button type="submit"
                class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm shadow transition">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
              </button>
            </form>
          </div>

          <!-- Cột phải: Thông tin cửa hàng & Ảnh thực tế cửa hàng -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
              <img
                src="https://lh3.googleusercontent.com/d/1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5=w900"
                alt="Cửa hàng In ấn Quảng cáo Phúc Nguyễn"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, '1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5', 'QUANG CAO PHUC NGUYEN')"
              >
            </div>
            <div class="p-5 flex-1 flex flex-col justify-between space-y-3 text-xs sm:text-sm">
              <div>
                <h3 class="font-bold text-brand-primary text-sm sm:text-base uppercase mb-2">IN ẤN QUẢNG CÁO PHÚC NGUYỄN</h3>
                <ul class="space-y-2 text-slate-700">
                  <li class="flex items-start gap-2">
                    <i class="fa-solid fa-location-dot text-brand-accent mt-1"></i>
                    <span><strong>Địa chỉ:</strong> 119 QL1A, Điện Bàn, Đà Nẵng</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <i class="fa-solid fa-phone text-brand-accent"></i>
                    <span><strong>Hotline / Zalo:</strong> <a href="tel:0799454368" class="font-bold text-brand-accent hover:underline">0799.454.368</a></span>
                  </li>
                  <li class="flex items-center gap-2">
                    <i class="fa-solid fa-globe text-brand-accent"></i>
                    <span><strong>Website:</strong> quangcaophucnguyen.com</span>
                  </li>
                  <li class="flex items-center gap-2">
                    <i class="fa-solid fa-clock text-brand-accent"></i>
                    <span><strong>Làm việc:</strong> 07:30 – 20:00 (Thứ 2 – Chủ nhật)</span>
                  </li>
                </ul>
              </div>
              <div class="flex flex-wrap gap-2 pt-1">
                <a href="https://zalo.me/0799454368" target="_blank" rel="noopener"
                  class="flex-1 text-center py-2 px-3 rounded-lg bg-[#0068FF] hover:opacity-90 text-white font-semibold text-xs transition">
                  Nhắn Zalo tư vấn
                </a>
                <a href="tel:0799454368"
                  class="flex-1 text-center py-2 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-semibold text-xs transition">
                  Gọi 0799.454.368
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== GOOGLE MAP & FANPAGE FACEBOOK NGAY TRÊN TRANG CHỦ ==================== -->
    <section id="lien-he" class="site-container">
      <div class="flatsome-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">BẢN ĐỒ ĐƯỜNG ĐI & FANPAGE CHÍNH THỨC</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Cột trái: Bản đồ Google Maps trực tiếp trên trang chủ -->
        <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
            <span class="text-xs sm:text-sm font-bold text-brand-primary flex items-center gap-1.5">
              <i class="fa-solid fa-map-location-dot text-brand-accent"></i>
              Bản đồ Google Map – Điện Bàn, Đà Nẵng
            </span>
            <a href="https://www.google.com/maps/search/?api=1&query=Dịch+Vụ+Quảng+Cáo+Phúc+Nguyễn+119+QL1A+Điện+Bàn+Đà+Nẵng" target="_blank" rel="noopener"
              class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
              Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5 text-[10px]"></i>
            </a>
          </div>
          <div class="w-full h-[300px] sm:h-[360px] bg-slate-100">
            <iframe
              title="Bản đồ Dịch Vụ Quảng Cáo Phúc Nguyễn tại Điện Bàn, Đà Nẵng"
              src="https://www.google.com/maps?q=D%E1%BB%8Bch+V%E1%BB%A5+Qu%E1%BA%A3ng+C%C3%A1o+Ph%C3%BAc+Nguy%E1%BB%85n+119+QL1A+%C4%90i%E1%BB%87n+B%C3%A0n+%C4%90%C3%A0+N%E1%BA%B5ng&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              allowfullscreen>
            </iframe>
          </div>
        </div>

        <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
            <span class="text-xs sm:text-sm font-bold flex items-center gap-2">
              <i class="fa-brands fa-facebook text-base"></i>
              Fanpage In ấn Quảng cáo Phúc Nguyễn
            </span>
            <a href="https://www.facebook.com/phuc.nguyen.997259/" target="_blank" rel="noopener"
              class="text-[11px] bg-white text-[#1877F2] font-bold px-2.5 py-1 rounded hover:bg-slate-100 transition">
              Theo dõi
            </a>
          </div>

          <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
            <!-- Thẻ Fanpage đồng bộ trực quan -->
            <div class="rounded-lg border border-slate-200 overflow-hidden bg-slate-50">
              <div class="relative h-32 sm:h-36 w-full overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5=w800"
                  alt="Ảnh bìa Fanpage Quảng cáo Phúc Nguyễn"
                  class="w-full h-full object-cover"
                  onerror="handleDriveImageError(this, '1WO4vA_WO2OO0B3PVSpwoCdutxKb7neR5', 'FANPAGE PHUC NGUYEN')"
                >
                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                  <img
                    src="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w250"
                    alt="Avatar Fanpage Phúc Nguyễn"
                    class="w-12 h-12 rounded-lg border-2 border-white bg-white object-contain p-0.5 shrink-0"
                    onerror="handleDriveImageError(this, '1JjO5gc0knOObS5j2jFNvptXHf10tocgd', 'LOGO')"
                  >
                  <div class="min-w-0 text-white">
                    <div class="text-xs sm:text-sm font-bold truncate">In ấn Quảng cáo Phúc Nguyễn</div>
                    <div class="text-[11px] text-slate-200 truncate">facebook.com/phuc.nguyen.997259</div>
                  </div>
                </div>
              </div>
              <div class="p-3 bg-white flex items-center justify-between gap-2 text-xs">
                <span class="text-slate-600"><i class="fa-solid fa-star text-amber-400 mr-1"></i>5.0/5 đánh giá thực tế</span>
                <a href="https://www.facebook.com/phuc.nguyen.997259/" target="_blank" rel="noopener"
                  class="px-3 py-1.5 rounded bg-[#1877F2] hover:bg-blue-700 text-white font-semibold transition">
                  <i class="fa-brands fa-facebook-f mr-1"></i>Xem Fanpage
                </a>
              </div>
            </div>

            <!-- Nhúng Plugin Facebook trực tiếp -->
            <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-slate-50 h-[135px]">
              <iframe
                title="Facebook Fanpage In ấn Quảng cáo Phúc Nguyễn"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fphuc.nguyen.997259%2F&tabs=&width=500&height=135&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-full border-0"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
              </iframe>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-200 mt-8 border-t-4 border-brand-accent">
    <div class="site-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
        <!-- Cột 1: Thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1JjO5gc0knOObS5j2jFNvptXHf10tocgd=w300"
              alt="Logo Phúc Nguyễn"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
              onerror="handleDriveImageError(this, '1JjO5gc0knOObS5j2jFNvptXHf10tocgd', 'LOGO')"
            >
            <div>
              <div class="font-bold text-white uppercase text-sm">Quảng Cáo Phúc Nguyễn</div>
              <div class="text-[11px] text-slate-300">quangcaophucnguyen.com</div>
            </div>
          </div>
          <p class="text-slate-300 leading-relaxed text-xs">
            Chuyên thiết kế, in ấn kỹ thuật số và thi công bảng hiệu quảng cáo chuyên nghiệp tại Điện Bàn, Đà Nẵng và khu vực lân cận.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Dịch vụ bảng hiệu</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><a href="#cat-chu-noi" class="hover:text-white transition">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-white transition">Bảng hiệu hộp đèn Hiflex, Hút nổi</a></li>
            <li><a href="#cat-den-led" class="hover:text-white transition">Biển LED ma trận, Đèn Neon Sign</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-white transition">Ốp mặt dựng Alu & Vách ngăn CNC</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-white transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Thông tin & Hỗ trợ</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu xưởng sản xuất</a></li>
            <li><a href="#du-an" class="hover:text-white transition">Dự án đã thi công thực tế</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá thi công mới nhất</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức & Tư vấn thiết kế</a></li>
            <li><a href="#bao-gia-form" class="hover:text-white transition">Gửi yêu cầu khảo sát miễn phí</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên hệ -->
        <div>
          <h4 class="font-bold text-white uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-white/15">Thông tin liên hệ</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i>
              <span>119 QL1A, Điện Bàn, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-amber-400"></i>
              <a href="tel:0799454368" class="font-bold text-white hover:underline">0799.454.368</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-amber-400"></i>
              <span>quangcaophucnguyen.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-brands fa-facebook text-amber-400"></i>
              <a href="https://www.facebook.com/phuc.nguyen.997259/" target="_blank" rel="noopener" class="hover:text-white underline">Fanpage Quảng cáo Phúc Nguyễn</a>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <div class="bg-[#051B38] py-3 border-t border-white/10">
      <div class="site-container flex flex-col sm:flex-row items-center justify-between gap-1 text-[11px] text-slate-400 text-center">
        <span>© 2026 In ấn Quảng cáo Phúc Nguyễn (quangcaophucnguyen.com). Bảo lưu mọi quyền.</span>
        <span>Điện Bàn, Đà Nẵng • Hotline: 0799.454.368</span>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE) ==================== -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-50 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a href="https://zalo.me/0799454368" target="_blank" rel="noopener" aria-label="Liên hệ Zalo"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] sm:text-[11px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/phuc.nguyen.997259/" target="_blank" rel="noopener" aria-label="Fanpage Facebook"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f text-sm"></i>
      </span>
      <span class="hidden sm:inline text-xs font-bold pr-1 whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0799454368" aria-label="Gọi Hotline 0799.454.368"
      class="btn-hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition">
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white/20 flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume text-sm"></i>
      </span>
      <span class="hidden sm:inline text-xs font-extrabold pr-1 whitespace-nowrap">0799.454.368</span>
    </a>
  </div>

  <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-[80] hidden items-center justify-center p-3 sm:p-4">
    <div onclick="closeDetailModal()" class="absolute inset-0 bg-black/60 backdrop-blur-[1px]"></div>
    <div class="relative z-10 w-full max-w-2xl max-h-[90vh] overflow-y-auto bg-white rounded-xl shadow-2xl border border-slate-200">
      <button type="button" onclick="closeDetailModal()" aria-label="Đóng cửa sổ"
        class="absolute top-3 right-3 z-20 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME ==================== -->
  <div id="cartDrawer" class="fixed inset-0 z-[85] hidden">
    <div onclick="toggleCartDrawer(false)" class="absolute inset-0 bg-black/50"></div>
    <aside class="absolute right-0 top-0 h-full w-[88%] max-w-[380px] bg-white shadow-2xl flex flex-col">
      <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
        <h3 class="text-sm font-bold uppercase flex items-center gap-2">
          <i class="fa-solid fa-bag-shopping"></i> Giỏ hàng của bạn
        </h3>
        <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-sm font-bold">
          <span class="text-slate-700">Tạm tính:</span>
          <span id="cartSubtotal" class="text-brand-accent text-base">0đ</span>
        </div>
        <button type="button" onclick="checkoutFromCart()"
          class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition">
          GỬI ĐƠN BÁO GIÁ TỪ GIỎ HÀNG
        </button>
      </div>
    </aside>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-[95] hidden px-4 py-2.5 rounded-lg bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-xl max-w-[92vw] text-center"></div>

  <!-- ==================== MÃ NGUỒN JAVASCRIPT QUẢN LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    /* Hàm tạo đường dẫn ảnh Google Drive tốc độ cao kèm fallback dự phòng */
    function getDriveImgUrl(fileId, width = 700) {
      return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
    }

    function handleDriveImageError(imgEl, fileId, fallbackText) {
      if (!imgEl.dataset.fallbackStep) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w800`;
      } else if (imgEl.dataset.fallbackStep === '1') {
        imgEl.dataset.fallbackStep = '2';
        imgEl.src = `https://placehold.co/600x450/0B3D7A/FFFFFF?text=${encodeURIComponent(fallbackText)}`;
      }
    }

    /* Định dạng tiền tệ VNĐ */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    /* Dữ liệu 5 nhóm danh mục dịch vụ & 18 sản phẩm thực tế với link ảnh người dùng cung cấp */
    const CATALOG_CATEGORIES = [
      {
        id: 'cat-chu-noi',
        title: 'BẢNG HIỆU CHỮ NỔI',
        items: [
          {
            id: 'cn-1',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            subType: 'Chữ nổi Mica (có đèn / không đèn)',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            originalPrice: 1750000,
            salePrice: 1450000,
            unit: '/m²',
            discount: 17,
            desc: 'Mặt chữ Mica Đài Loan màu vàng nổi bật kết hợp viền Inox 304 vàng gương sáng bóng, tùy chọn gắn LED siêu sáng ban đêm.'
          },
          {
            id: 'cn-2',
            name: 'Chữ nổi inox vàng đồng 304',
            subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            originalPrice: 3250000,
            salePrice: 2850000,
            unit: '/m²',
            discount: 12,
            desc: 'Gia công từ tấm Inox 304 chống gỉ tuyệt đối, sang trọng, bền màu ngoài trời trên 10 năm.'
          },
          {
            id: 'cn-3',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            subType: 'Chữ nổi Tôn sơn tĩnh điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            originalPrice: 1550000,
            salePrice: 1290000,
            unit: '/m²',
            discount: 17,
            desc: 'Phù hợp bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng, sơn tĩnh điện bền màu, chịu gió bão tốt.'
          },
          {
            id: 'cn-4',
            name: 'Chữ nổi Alu',
            subType: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            originalPrice: 1150000,
            salePrice: 950000,
            unit: '/m²',
            discount: 17,
            desc: 'Chữ nổi Aluminium nhẹ, cứng cáp, chi phí tối ưu, màu sắc đa dạng cho bảng hiệu mặt tiền.'
          }
        ]
      },
      {
        id: 'cat-hop-den',
        title: 'BẢNG HIỆU HỘP ĐÈN',
        items: [
          {
            id: 'hd-1',
            name: 'Hộp đèn in bạt Hiflex',
            subType: 'Hộp đèn bạt Hiflex / bạt 3M',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            originalPrice: 680000,
            salePrice: 580000,
            unit: '/m²',
            discount: 15,
            desc: 'Khung sắt hộp mạ kẽm chắc chắn, in bạt Hiflex xuyên sáng sắc nét, chiếu sáng rõ ràng cả ngày lẫn đêm.'
          },
          {
            id: 'hd-2',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            originalPrice: 1100000,
            salePrice: 890000,
            unit: '/bộ',
            discount: 19,
            desc: 'Mặt Mica ép hút nổi 2 mặt, khung nhôm định hình sang trọng, tích hợp LED tiết kiệm điện, in UV logo sắc nét.'
          },
          {
            id: 'hd-3',
            name: 'Hộp đèn siêu mỏng',
            subType: 'Hộp đèn siêu mỏng (tranh điện)',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            originalPrice: 1450000,
            salePrice: 1200000,
            unit: '/bộ',
            discount: 17,
            desc: 'Độ dày chỉ 1.5 – 2.5cm, ánh sáng đều đẹp, dễ dàng thay đổi nội dung backlit film cho menu quán, spa, showroom.'
          },
          {
            id: 'hd-4',
            name: 'Hộp Đèn LED Vẫy',
            subType: 'Hộp đèn LED vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            originalPrice: 1650000,
            salePrice: 1390000,
            unit: '/bộ',
            discount: 16,
            desc: 'Thu hút ánh nhìn trực tiếp từ người đi đường 2 chiều với hiệu ứng chớp nháy linh hoạt, siêu tiết kiệm điện.'
          }
        ]
      },
      {
        id: 'cat-den-led',
        title: 'BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ',
        items: [
          {
            id: 'led-1',
            name: 'Biển LED ma trận',
            subType: 'Bảng hiệu LED ma trận (chạy chữ)',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            originalPrice: 2200000,
            salePrice: 1850000,
            unit: '/m²',
            discount: 16,
            desc: 'Module LED P10/P5 ngoài trời chống nước, dễ dàng thay đổi chữ chạy, chương trình khuyến mãi bằng điện thoại.'
          },
          {
            id: 'led-2',
            name: 'Thi công đèn Neon Sign LED',
            subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            originalPrice: 1500000,
            salePrice: 1250000,
            unit: '/bộ',
            discount: 17,
            desc: 'Dây LED Neon silicon dẻo uốn chữ và logo nghệ thuật theo yêu cầu, an toàn điện 12V, trang trí quán cực bắt mắt.'
          },
          {
            id: 'led-3',
            name: 'Màn hình LED quảng cáo',
            subType: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            originalPrice: 12500000,
            salePrice: 10800000,
            unit: '/m²',
            discount: 14,
            desc: 'Hiển thị hình ảnh và video full color sống động độ sáng cao, lắp đặt cho mặt tiền cửa hàng lớn, sự kiện, hội trường.'
          }
        ]
      },
      {
        id: 'cat-mat-dung',
        title: 'MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT',
        items: [
          {
            id: 'md-1',
            name: 'Thi công tấm Alu',
            subType: 'Ốp mặt dựng Alu (Aluminium)',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            originalPrice: 720000,
            salePrice: 620000,
            unit: '/m²',
            discount: 14,
            desc: 'Ốp mặt dựng Aluminium phẳng đẹp, chống nắng mưa, tăng vẻ hiện đại cho mặt tiền cửa hàng và tòa nhà.'
          },
          {
            id: 'md-2',
            name: 'Vách ngăn CNC',
            subType: 'Vách ngăn CNC / Cắt khắc Laser',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            originalPrice: 1150000,
            salePrice: 950000,
            unit: '/m²',
            discount: 17,
            desc: 'Cắt hoa văn CNC sắc nét trên gỗ MDF, nhựa PVC Foam, Mica trang trí phòng khách, spa, nhà hàng.'
          },
          {
            id: 'md-3',
            name: 'Tranh Dán Tường 3D',
            subType: 'Tranh dán tường, decal kính văn phòng',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            originalPrice: 320000,
            salePrice: 250000,
            unit: '/m²',
            discount: 22,
            desc: 'In UV trên vải lụa cao cấp không phai màu, kèm dịch vụ dán decal kính mờ văn phòng chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'cat-nganh-nghe',
        title: 'DỊCH VỤ THEO NGÀNH NGHỀ',
        items: [
          {
            id: 'nn-1',
            name: 'Bảng Quảng Cáo Spa',
            subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            originalPrice: 5200000,
            salePrice: 4400000,
            unit: '/trọn gói',
            discount: 15,
            desc: 'Thiết kế tinh tế, phối chữ nổi Inox vàng gương hoặc Mica sáng chân tôn lên đẳng cấp thẩm mỹ viện & spa.'
          },
          {
            id: 'nn-2',
            name: 'Bảng hiệu Quán Cafe',
            subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            originalPrice: 4500000,
            salePrice: 3800000,
            unit: '/trọn gói',
            discount: 16,
            desc: 'Phong cách trẻ trung, nổi bật cả ban ngày lẫn buổi tối, kết hợp đèn rọi hoặc hộp đèn hút nổi thu hút khách.'
          },
          {
            id: 'nn-3',
            name: 'Bảng hiệu Shop thời trang',
            subType: 'Bảng hiệu Shop thời trang / Showroom',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            originalPrice: 4800000,
            salePrice: 4100000,
            unit: '/trọn gói',
            discount: 15,
            desc: 'Nâng tầm nhận diện thương hiệu showroom, mặt dựng sắc nét, ánh sáng sang trọng và bền bỉ.'
          },
          {
            id: 'nn-4',
            name: 'Bảng hiệu Công ty',
            subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            originalPrice: 950000,
            salePrice: 780000,
            unit: '/bộ',
            discount: 18,
            desc: 'Thi công bảng tên công ty Inox ăn mòn, Mica in UV, bảng hiệu nhà xưởng chuẩn quy định và thẩm mỹ.'
          }
        ]
      }
    ];

    /* Dữ liệu 4 dự án đã làm thực tế */
    const COMPLETED_PROJECTS = [
      {
        id: 'da-1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'Điện Bàn, Đà Nẵng',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica phát sáng tạo điểm nhấn nổi bật cho mặt tiền quán.'
      },
      {
        id: 'da-2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'Đà Nẵng',
        desc: 'Gia công và lắp đặt hệ thống bảng hiệu hộp đèn, biển vẫy nhận diện thương hiệu chuyên nghiệp, ánh sáng chuẩn màu.'
      },
      {
        id: 'da-3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'Điện Bàn – Đà Nẵng',
        desc: 'Thiết kế vách backdrop quầy lễ tân kết hợp chữ nổi sáng chân sang trọng, nâng tầm không gian đón tiếp khách hàng.'
      },
      {
        id: 'da-4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'Điện Bàn, Đà Nẵng',
        desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng LED độc đáo, tỉ mỉ từng đường nét uốn.'
      }
    ];

    /* Dữ liệu danh mục bài viết trang chủ (Tin tức) */
    const NEWS_POSTS = [
      {
        id: 'news-1',
        title: 'Nên chọn bảng hiệu chữ nổi Mica hay Inox 304 cho mặt tiền cửa hàng?',
        date: '20/12/2026',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền, tính thẩm mỹ, khả năng xuyên sáng ban đêm và chi phí giữa chữ Mica và chữ Inox để chủ shop dễ chọn lựa.',
        content: 'Chữ nổi Mica có ưu điểm màu sắc phong phú, khả năng xuyên sáng cực tốt khi kết hợp đèn LED bên trong, chi phí hợp lý nên rất phù hợp cho quán cafe, shop thời trang, nhà thuốc. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại cảm giác sang trọng, bền bỉ trên 10 năm ngoài trời, đặc biệt phù hợp cho Spa, công ty và showroom cao cấp. Bạn cũng có thể kết hợp mặt Mica với viền Inox vàng gương để tối ưu cả độ sáng lẫn sự đẳng cấp.'
      },
      {
        id: 'news-2',
        title: 'Kinh nghiệm làm bảng hiệu Quán Cafe & Trà sữa thu hút khách ngay từ cái nhìn đầu tiên',
        date: '15/12/2026',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        excerpt: 'Bí quyết chọn phông chữ, màu nền, hộp đèn hút nổi và đèn Neon Sign giúp quán cafe nổi bật cả ban ngày lẫn buổi tối.',
        content: 'Một bảng hiệu quán cafe hiệu quả cần dễ đọc từ khoảng cách 15–20m, độ tương phản cao giữa nền và chữ. Ngoài bảng chính mặt tiền, chủ quán nên lắp thêm 1 hộp đèn Mica hút nổi tròn hoặc chữ nhật 40x60cm treo vuông góc đường để người đi xe máy hai chiều dễ dàng nhìn thấy. Bên trong quán có thể nhấn thêm 1 mẫu đèn Neon Sign LED tạo góc check-in thu hút giới trẻ.'
      },
      {
        id: 'news-3',
        title: 'Báo giá ốp mặt dựng Alu và cắt vách CNC tại Điện Bàn, Đà Nẵng mới nhất',
        date: '08/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Cập nhật đơn giá vật tư tấm Aluminium ngoài trời, khung sắt mạ kẽm và quy trình khảo sát thi công nhanh gọn.',
        content: 'Khi ốp mặt dựng Alu ngoài trời, yếu tố quyết định độ bền nằm ở kết cấu khung sắt hộp mạ kẽm chống rỉ, độ dày lớp nhôm tấm Alu (0.10mm – 0.21mm) và kỹ thuật đi keo silicon chống thấm mối nối. Tại xưởng In ấn Quảng cáo Phúc Nguyễn (119 QL1A, Điện Bàn, Đà Nẵng), khách hàng được khảo sát đo đạc thực tế miễn phí và lên bản vẽ phối cảnh trước khi chốt thi công.'
      },
      {
        id: 'news-4',
        title: 'Lưu ý bảo quản hộp đèn LED vẫy và biển LED ma trận luôn bền sáng mùa mưa bão',
        date: '01/12/2026',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        excerpt: 'Hướng dẫn chọn nguồn chống nước, vị trí đặt hộp kỹ thuật và kiểm tra định kỳ giúp tăng tuổi thọ bảng hiệu điện tử.',
        content: 'Với khí hậu miền Trung có mùa mưa bão kéo dài, bảng hiệu LED ngoài trời bắt buộc phải sử dụng nguồn tổ ong chống nước IP67, module LED ngoài trời có ron cao su kín khít và hệ thống gia cố khung sắt chắc chắn vào tường. Đội ngũ kỹ thuật Phúc Nguyễn luôn kiểm tra kỹ mối hàn và đấu nối chống chập trước khi bàn giao cho khách hàng.'
      }
    ];

    /* Trạng thái giỏ hàng & slider */
    let cart = [];
    let currentSlide = 0;
    let heroTimer = null;
    const ALL_PRODUCTS = CATALOG_CATEGORIES.flatMap(cat =>
      cat.items.map(item => ({ ...item, categoryTitle: cat.title }))
    );

    /* ==================== RENDER THẺ SẢN PHẨM CHUẨN FLATSOME ==================== */
    function createProductCardHTML(item) {
      return `
        <article class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/40 hover:shadow-md transition flex flex-col overflow-hidden">
          <!-- Ảnh sản phẩm + % giảm giá chuẩn Flatsome ở góc trái bên trên -->
          <div class="relative aspect-square w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${item.id}')">
            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-accent text-white text-[11px] sm:text-xs font-bold shadow">
              -${item.discount}%
            </span>
            <img
              src="${getDriveImgUrl(item.driveId, 600)}"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleDriveImageError(this, '${item.driveId}', '${item.name}')"
            >
          </div>

          <!-- Thông tin sản phẩm: tên chữ nhỏ chuẩn Flatsome, không thiếu chữ, không tràn khung -->
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[10px] sm:text-[11px] text-slate-400 uppercase tracking-tight mb-0.5 break-words">${item.subType}</p>
              <h3 onclick="openProductDetail('${item.id}')" class="product-title-flatsome hover:text-brand-primary cursor-pointer">
                ${item.name}
              </h3>
            </div>

            <div class="space-y-2 pt-1 border-t border-slate-100">
              <!-- Giá gốc gạch ngang + Giá giảm nổi bật như Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-[13px] sm:text-[14.5px] font-bold text-brand-accent">${formatVND(item.salePrice)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span></span>
              </div>

              <div class="flex items-center gap-1.5">
                <button type="button" onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition text-center">
                  <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                </button>
                <button type="button" onclick="openProductDetail('${item.id}')" aria-label="Xem chi tiết ${item.name}"
                  class="py-1.5 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] sm:text-xs font-medium transition">
                  Xem
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderCatalog() {
      const container = document.getElementById('catalogContainer');
      container.innerHTML = CATALOG_CATEGORIES.map(cat => `
        <section id="${cat.id}" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base md:text-lg">${cat.title}</h2>
            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Báo giá nhóm này &rarr;</a>
          </div>
          <!-- 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
            ${cat.items.map(createProductCardHTML).join('')}
          </div>
        </section>
      `).join('');
    }

    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = COMPLETED_PROJECTS.map((proj, index) => `
        <article id="project-card-${index}" onclick="openProjectDetail(${index})"
          class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/40 hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer">
          <div class="aspect-[4/3] w-full bg-slate-100 overflow-hidden">
            <img
              src="${getDriveImgUrl(proj.driveId, 700)}"
              alt="${proj.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleDriveImageError(this, '${proj.driveId}', '${proj.name}')"
            >
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-1.5">
            <div>
              <p class="text-[10px] sm:text-[11px] font-semibold text-brand-primary uppercase break-words">${proj.category}</p>
              <h3 class="product-title-flatsome font-semibold mt-0.5 group-hover:text-brand-primary">${proj.name}</h3>
            </div>
            <div class="text-[11px] text-slate-500 flex items-center justify-between pt-1.5 border-t border-slate-100">
              <span><i class="fa-solid fa-location-dot text-brand-accent mr-1"></i>${proj.location}</span>
              <span class="text-brand-primary font-semibold">Chi tiết</span>
            </div>
          </div>
        </article>
      `).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = NEWS_POSTS.map((post, idx) => `
        <article onclick="openNewsDetail(${idx})"
          class="group bg-white rounded-lg border border-slate-200 hover:border-brand-primary/40 hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer">
          <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
            <img
              src="${getDriveImgUrl(post.driveId, 600)}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
              onerror="handleDriveImageError(this, '${post.driveId}', 'TIN TUC')"
            >
          </div>
          <div class="p-3 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
            <div>
              <div class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
              <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug group-hover:text-brand-primary break-words">
                ${post.title}
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <span class="text-xs font-semibold text-brand-primary group-hover:underline">Đọc tiếp &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    /* ==================== ĐIỀU KHIỂN BANNER TỰ TRƯỢT 3 GIÂY ==================== */
    function updateHeroSliderUI() {
      const track = document.getElementById('heroSlidesTrack');
      track.style.transform = `translateX(-${currentSlide * 50}%)`;
      const dot0 = document.getElementById('heroDot0');
      const dot1 = document.getElementById('heroDot1');
      if (currentSlide === 0) {
        dot0.className = 'w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-white transition-all';
        dot1.className = 'w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 transition-all';
      } else {
        dot0.className = 'w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/50 transition-all';
        dot1.className = 'w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-white transition-all';
      }
    }

    function nextHeroSlide() {
      currentSlide = (currentSlide + 1) % 2;
      updateHeroSliderUI();
    }

    function prevHeroSlide() {
      currentSlide = (currentSlide + 1) % 2;
      updateHeroSliderUI();
    }

    function goToHeroSlide(index) {
      currentSlide = index;
      updateHeroSliderUI();
      restartHeroTimer();
    }

    function startHeroTimer() {
      clearInterval(heroTimer);
      heroTimer = setInterval(nextHeroSlide, 3000); /* Tự trượt đúng 3 giây */
    }

    function pauseHeroSlider() {
      clearInterval(heroTimer);
    }

    function resumeHeroSlider() {
      startHeroTimer();
    }

    function restartHeroTimer() {
      startHeroTimer();
    }

    /* ==================== TÌM KIẾM SẢN PHẨM TRÊN HEADER ==================== */
    function handleLiveSearch(keyword) {
      const q = keyword.trim().toLowerCase();
      const section = document.getElementById('searchResultsSection');
      const grid = document.getElementById('searchResultsGrid');
      const heading = document.getElementById('searchResultsHeading');

      if (!q) {
        section.classList.add('hidden');
        return;
      }

      const matched = ALL_PRODUCTS.filter(item =>
        item.name.toLowerCase().includes(q) ||
        item.subType.toLowerCase().includes(q) ||
        item.categoryTitle.toLowerCase().includes(q)
      );

      section.classList.remove('hidden');
      heading.textContent = `Kết quả cho "${keyword.trim()}" (${matched.length} sản phẩm)`;

      if (matched.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-6 text-xs sm:text-sm text-slate-500">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng thử từ khóa khác như: mica, inox, hộp đèn, alu, led...</div>`;
      } else {
        grid.innerHTML = matched.map(createProductCardHTML).join('');
      }
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('headerSearchInput');
      handleLiveSearch(input.value);
      if (input.value.trim()) {
        document.getElementById('searchResultsSection').scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function clearSearch() {
      document.getElementById('headerSearchInput').value = '';
      document.getElementById('searchResultsSection').classList.add('hidden');
    }

    /* ==================== CHI TIẾT SẢN PHẨM, DỰ ÁN & BÀI VIẾT ==================== */
    function openProductDetail(productId) {
      const item = ALL_PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-5 items-start">
          <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-square">
            <span class="absolute top-2.5 left-2.5 z-10 inline-flex items-center justify-center w-10 h-10 rounded-full bg-brand-accent text-white text-xs font-bold shadow">-${item.discount}%</span>
            <img src="${getDriveImgUrl(item.driveId, 800)}" alt="${item.name}" class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '${item.driveId}', '${item.name}')">
          </div>
          <div class="space-y-3">
            <div class="text-[11px] font-semibold text-brand-primary uppercase">${item.categoryTitle} • ${item.subType}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs sm:text-sm text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-brand-accent">${formatVND(item.salePrice)} <span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
            <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
              <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Khảo sát & đo đạc tận nơi tại Điện Bàn – Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Thiết kế bản vẽ mô phỏng trước khi sản xuất</li>
              <li><i class="fa-solid fa-check text-brand-primary mr-1.5"></i>Bảo hành trực tiếp tại xưởng Phúc Nguyễn</li>
            </ul>
            <div class="flex flex-col sm:flex-row gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
              </button>
              <a href="https://zalo.me/0799454368" target="_blank" rel="noopener"
                class="flex-1 text-center py-2.5 px-4 rounded-lg bg-[#0068FF] hover:opacity-90 text-white text-xs sm:text-sm font-bold transition">
                Tư vấn qua Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openProjectDetail(index) {
      const proj = COMPLETED_PROJECTS[index];
      if (!proj) return;
      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <div class="space-y-4">
          <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[16/10]">
            <img src="${getDriveImgUrl(proj.driveId, 900)}" alt="${proj.name}" class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '${proj.driveId}', '${proj.name}')">
          </div>
          <div class="space-y-2">
            <p class="text-xs font-bold text-brand-primary uppercase">${proj.category}</p>
            <h3 class="text-lg font-bold text-slate-900">${proj.name}</h3>
            <p class="text-xs text-slate-500"><i class="fa-solid fa-location-dot text-brand-accent mr-1"></i>Địa điểm thi công: ${proj.location}</p>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${proj.desc}</p>
            <div class="pt-2">
              <button type="button" onclick="closeDetailModal(); prefillQuote('Thi công mẫu tương tự dự án: ${proj.name}');"
                class="px-5 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition">
                Yêu cầu báo giá mẫu tương tự
              </button>
            </div>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openNewsDetail(index) {
      const post = NEWS_POSTS[index];
      if (!post) return;
      const content = document.getElementById('detailModalContent');
      content.innerHTML = `
        <article class="space-y-4">
          <div class="rounded-lg overflow-hidden border border-slate-200 bg-slate-100 aspect-[16/9]">
            <img src="${getDriveImgUrl(post.driveId, 900)}" alt="${post.title}" class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '${post.driveId}', 'TIN TUC')">
          </div>
          <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • In ấn Quảng cáo Phúc Nguyễn</div>
          <h3 class="text-base sm:text-xl font-bold text-brand-primary leading-snug">${post.title}</h3>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="pt-2 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs text-slate-600">Cần tư vấn chi tiết? Hotline/Zalo: <strong class="text-brand-accent">0799.454.368</strong></span>
            <button type="button" onclick="closeDetailModal(); prefillQuote('Cần tư vấn về: ${post.title}');"
              class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold hover:bg-brand-dark transition">
              Đăng ký tư vấn ngay
            </button>
          </div>
        </article>
      `;
      showDetailModal();
    }

    function showDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function scrollToProject(index) {
      setTimeout(() => {
        const card = document.getElementById(`project-card-${index}`);
        if (card) card.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }, 100);
    }

    /* ==================== QUẢN LÝ GIỎ HÀNG ==================== */
    function addToCart(productId) {
      const product = ALL_PRODUCTS.find(p => p.id === productId);
      if (!product) return;

      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
    }

    function updateCartQty(productId, delta) {
      const target = cart.find(c => c.id === productId);
      if (!target) return;
      target.qty += delta;
      if (target.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const subtotalEl = document.getElementById('cartSubtotal');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      badge.textContent = totalQty;
      subtotalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 text-slate-400 space-y-2">
            <i class="fa-solid fa-bag-shopping text-3xl opacity-40"></i>
            <p class="text-xs sm:text-sm">Giỏ hàng đang trống. Hãy chọn mẫu bảng hiệu bạn quan tâm!</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img src="${getDriveImgUrl(item.driveId, 200)}" alt="${item.name}" class="w-16 h-16 rounded object-cover shrink-0 border border-slate-100"
            onerror="handleDriveImageError(this, '${item.driveId}', 'SP')">
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-slate-800 break-words leading-snug">${item.name}</div>
            <div class="text-xs font-bold text-brand-accent mt-1">${formatVND(item.salePrice)}</div>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold min-w-[18px] text-center">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cartDrawer');
      if (open) {
        drawer.classList.remove('hidden');
      } else {
        drawer.classList.add('hidden');
      }
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Giỏ hàng đang trống, vui lòng chọn sản phẩm trước!');
        return;
      }
      const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
      toggleCartDrawer(false);
      prefillQuote(`Báo giá giỏ hàng: ${summary}`);
    }

    /* ==================== FORM YÊU CẦU & BÁO GIÁ ==================== */
    function prefillQuote(text) {
      const note = document.getElementById('quoteNote');
      note.value = text;
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth', block: 'start' });
      setTimeout(() => document.getElementById('quoteName').focus(), 450);
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('quoteName').value.trim();
      const phone = document.getElementById('quotePhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại!');
        return;
      }
      e.target.reset();
      showToast(`Cảm ơn ${name}! Yêu cầu báo giá đã được gửi, Phúc Nguyễn sẽ gọi lại số ${phone} sớm nhất.`);
    }

    /* ==================== MENU DI ĐỘNG & TOAST ==================== */
    function toggleMobileMenu(open) {
      const menu = document.getElementById('mobileMenuOverlay');
      if (open) {
        menu.classList.remove('hidden');
      } else {
        menu.classList.add('hidden');
      }
    }

    let toastTimeout = null;
    function showToast(message) {
      const box = document.getElementById('toastBox');
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderCatalog();
      renderProjects();
      renderNews();
      renderCart();
      updateHeroSliderUI();
      startHeroTimer();
    });
  </script>
</body>
</html>
