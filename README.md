<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Xlv · Mèo tuyết</title>
    <style>
        /* reset cơ bản */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: system-ui, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
            background: #f0f5fa; /* nền nhẹ, mát */
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            /* đảm bảo nội dung luôn đủ cao cho header */
        }

        /* ----- HEADER (thanh trên cùng) ----- */
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.75rem 1.5rem;
            background: #ffffff;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
            border-bottom: 1px solid #e2e9f0;
            /* hỗ trợ 720p: giữ chiều cao hợp lý, vẫn thoáng */
        }

        /* Bên trái: "Xlv, chào mừng" */
        .greeting {
            font-size: 1.5rem;
            font-weight: 500;
            letter-spacing: -0.01em;
            color: #1e2b3a;
            white-space: nowrap;
        }

        .greeting span {
            font-weight: 400;
            color: #4a5c6e;
            margin-left: 0.1rem;
        }

        /* Bên phải: icon mèo tuyết */
        .snow-cat-icon {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 56px;          /* kích thước vừa đủ, dễ nhìn */
            height: 56px;
            transition: transform 0.15s ease;
            flex-shrink: 0;
        }

        .snow-cat-icon svg {
            width: 100%;
            height: 100%;
            display: block;
            filter: drop-shadow(0 2px 4px rgba(0, 20, 30, 0.08));
        }

        .snow-cat-icon:hover {
            transform: scale(1.02);
        }

        /* ----- PHẦN CÒN LẠI (có thể thêm nội dung sau này) ----- */
        .main-content {
            flex: 1;
            /* giữ trống, sẵn sàng cho kế hoạch tiếp theo */
            padding: 1.5rem;
            display: flex;
            align-items: flex-start;
            justify-content: center;
            color: #6b7b8c;
            font-size: 0.95rem;
        }

        /* Tùy chỉnh cho màn hình nhỏ (dưới 480px) */
        @media (max-width: 480px) {
            .top-bar {
                padding: 0.6rem 1rem;
            }

            .greeting {
                font-size: 1.2rem;
            }

            .snow-cat-icon {
                width: 44px;
                height: 44px;
            }
        }

        /* Đảm bảo hiển thị đẹp trên 720p (1280x720) trở lên */
        @media (min-width: 1280px) {
            .top-bar {
                padding: 0.9rem 2rem;
            }

            .greeting {
                font-size: 1.8rem;
            }

            .snow-cat-icon {
                width: 64px;
                height: 64px;
            }
        }

        /* Hiệu ứng tuyết nhẹ? (tùy chọn, chỉ mang tính thẩm mỹ) */
        /* Không cần thiết, giữ code gọn */
    </style>
</head>
<body>
    <!-- Thanh trên cùng: trái + phải -->
    <header class="top-bar">
        <!-- "Xlv,chào mừng" (có dấu phẩy như yêu cầu) -->
        <div class="greeting">
            Xlv,<span>chào mừng</span>
        </div>

        <!-- Icon mèo tuyết (SVG) -->
        <div class="snow-cat-icon" aria-label="Mèo tuyết" role="img">
            <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Tai trái (bông tuyết) -->
                <path d="M30 30 L20 18 L33 22 Z" fill="#D9E9F2" stroke="#8AA9C1" stroke-width="2.2" stroke-linejoin="round"/>
                <!-- Tai phải -->
                <path d="M70 30 L80 18 L67 22 Z" fill="#D9E9F2" stroke="#8AA9C1" stroke-width="2.2" stroke-linejoin="round"/>
                
                <!-- Đầu mèo (bông tuyết) -->
                <circle cx="50" cy="48" r="26" fill="#F4FAFF" stroke="#8AA9C1" stroke-width="2.8"/>
                
                <!-- Mắt trái (bông tuyết nhỏ) -->
                <circle cx="40" cy="44" r="4.5" fill="#2C3E4F"/>
                <circle cx="39" cy="42.5" r="1.5" fill="#FFFFFF"/> <!-- ánh sáng -->
                
                <!-- Mắt phải -->
                <circle cx="60" cy="44" r="4.5" fill="#2C3E4F"/>
                <circle cx="59" cy="42.5" r="1.5" fill="#FFFFFF"/>
                
                <!-- Mũi (tam giác bông tuyết) -->
                <path d="M46 55 L54 55 L50 62 Z" fill="#C0D9E8" stroke="#8AA9C1" stroke-width="1.8" stroke-linejoin="round"/>
                
                <!-- Miệng (nét cong) -->
                <path d="M45 64 Q50 70 55 64" stroke="#8AA9C1" stroke-width="2.2" fill="none" stroke-linecap="round"/>
                
                <!-- Ria mép trái (bông tuyết) -->
                <line x1="26" y1="50" x2="36" y2="53" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                <line x1="26" y1="56" x2="36" y2="56" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                <line x1="27" y1="62" x2="37" y2="60" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                
                <!-- Ria mép phải -->
                <line x1="74" y1="50" x2="64" y2="53" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                <line x1="74" y1="56" x2="64" y2="56" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                <line x1="73" y1="62" x2="63" y2="60" stroke="#B2CCE0" stroke-width="2.4" stroke-linecap="round"/>
                
                <!-- Bông tuyết trang trí trên đầu (những chấm nhỏ) -->
                <circle cx="40" cy="32" r="2.2" fill="#C4DCEB"/>
                <circle cx="50" cy="29" r="2.6" fill="#C4DCEB"/>
                <circle cx="60" cy="32" r="2.2" fill="#C4DCEB"/>
                
                <!-- Bông tuyết nhỏ xung quanh (tạo cảm giác mèo tuyết) -->
                <path d="M18 15 L22 11 M16 26 L20 26 M82 15 L78 11 M84 26 L80 26" stroke="#B8D4E6" stroke-width="2.2" stroke-linecap="round"/>
                
                <!-- Thêm bông tuyết nhỏ dạng dấu cộng -->
                <g stroke="#C4DCEB" stroke-width="2" stroke-linecap="round">
                    <line x1="12" y1="40" x2="18" y2="40" />
                    <line x1="15" y1="37" x2="15" y2="43" />
                    <line x1="88" y1="60" x2="94" y2="60" />
                    <line x1="91" y1="57" x2="91" y2="63" />
                    <line x1="12" y1="70" x2="18" y2="70" />
                    <line x1="15" y1="67" x2="15" y2="73" />
                </g>
            </svg>
        </div>
    </header>

    <!-- Vùng nội dung chính (có thể thêm sau) -->
    <main class="main-content">
        <!-- Bạn có thể thêm nội dung tại đây sau khi bàn bạc thêm -->
        <!-- Hiện tại để trống, chỉ giữ chỗ -->
    </main>

    <!-- Script không cần thiết, chỉ để placeholder nếu sau này cần -->
    <script>
        // Có thể thêm logic sau này
        console.log('Trang đã sẵn sàng. Chờ kế hoạch tiếp theo!');
    </script>
</body>
</html>
