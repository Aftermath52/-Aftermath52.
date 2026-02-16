<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@Aftermath52 — Минимализм</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --black: #0a0a0a;
            --white: #ffffff;
            --gray: #f2f2f2;
            --dark-gray: #1a1a1a;
            --medium-gray: #888888;
        }

        @font-face {
            font-family: 'Helvetica Neue';
            src: local('Helvetica Neue Bold');
            font-weight: 700;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background: var(--white);
            color: var(--black);
            line-height: 1.1;
            overflow-x: hidden;
        }

        /* Скроллбар */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--white);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--black);
        }

        /* Навигация */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 3rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(0,0,0,0.05);
        }

        .logo {
            font-size: 1.4rem;
            font-weight: 700;
            letter-spacing: -0.03em;
            text-transform: lowercase;
            cursor: pointer;
        }

        .nav-links {
            display: flex;
            gap: 3rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--black);
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            position: relative;
            padding-bottom: 0.3rem;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--black);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-icons {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
            font-size: 1.2rem;
        }

        .cart-count {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--black);
            color: var(--white);
            font-size: 0.6rem;
            width: 16px;
            height: 16px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
        }

        .menu-btn {
            width: 24px;
            height: 18px;
            position: relative;
            cursor: pointer;
            display: none;
        }

        .menu-btn span {
            position: absolute;
            width: 100%;
            height: 1.5px;
            background: var(--black);
            left: 0;
            transition: 0.3s;
        }

        .menu-btn span:nth-child(1) { top: 0; }
        .menu-btn span:nth-child(2) { top: 50%; transform: translateY(-50%); }
        .menu-btn span:nth-child(3) { bottom: 0; }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
            background: var(--white);
            margin-top: 0;
        }

        .hero-content {
            text-align: center;
            z-index: 2;
            position: relative;
        }

        .hero-title {
            font-size: clamp(4rem, 18vw, 14rem);
            font-weight: 700;
            letter-spacing: -0.06em;
            line-height: 0.85;
            text-transform: lowercase;
            margin-bottom: 2rem;
        }

        .hero-subtitle {
            font-size: 0.8rem;
            letter-spacing: 0.3em;
            text-transform: uppercase;
            opacity: 0.4;
            margin-bottom: 3rem;
        }

        .hero-cta {
            display: inline-block;
            padding: 1.2rem 3rem;
            border: 1px solid var(--black);
            text-decoration: none;
            color: var(--black);
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            transition: all 0.4s;
            background: transparent;
            cursor: pointer;
        }

        .hero-cta:hover {
            background: var(--black);
            color: var(--white);
        }

        .hero-image {
            position: absolute;
            width: 35%;
            height: 70%;
            object-fit: cover;
            filter: grayscale(100%) contrast(1.1) brightness(0.9);
            opacity: 0.85;
            z-index: 1;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }

        /* Фильтры */
        .filters-section {
            padding: 4rem 3rem;
            background: var(--white);
            border-bottom: 1px solid rgba(0,0,0,0.05);
            position: sticky;
            top: 70px;
            z-index: 100;
        }

        .filters-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 2rem;
        }

        .filter-group {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        .filter-label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            opacity: 0.5;
        }

        .filter-options {
            display: flex;
            gap: 1rem;
        }

        .filter-btn {
            padding: 0.6rem 1.2rem;
            border: 1px solid rgba(0,0,0,0.1);
            background: transparent;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            cursor: pointer;
            transition: all 0.3s;
            font-family: inherit;
        }

        .filter-btn:hover,
        .filter-btn.active {
            background: var(--black);
            color: var(--white);
            border-color: var(--black);
        }

        .sort-select {
            padding: 0.6rem 1.5rem;
            border: 1px solid rgba(0,0,0,0.1);
            background: transparent;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            cursor: pointer;
            font-family: inherit;
        }

        /* Коллекция */
        .collection {
            padding: 6rem 3rem;
            background: var(--white);
            min-height: 100vh;
        }

        .section-header {
            max-width: 1400px;
            margin: 0 auto 4rem;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            border-bottom: 1px solid rgba(0,0,0,0.1);
            padding-bottom: 2rem;
        }

        .section-title {
            font-size: clamp(1.5rem, 4vw, 3rem);
            font-weight: 700;
            text-transform: lowercase;
            letter-spacing: -0.03em;
        }

        .items-count {
            font-size: 0.8rem;
            opacity: 0.4;
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }

        /* Сетка товаров */
        .products {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 4rem 3rem;
        }

        .product {
            position: relative;
            cursor: pointer;
            group: product;
        }

        .product-image {
            width: 100%;
            aspect-ratio: 3/4;
            background: var(--gray);
            overflow: hidden;
            position: relative;
            margin-bottom: 1.5rem;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: grayscale(100%) contrast(1.05);
            transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .product:hover .product-image img {
            transform: scale(1.08);
            filter: grayscale(0%) contrast(1.05);
        }

        .product-badge {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: var(--black);
            color: var(--white);
            padding: 0.4rem 0.8rem;
            font-size: 0.6rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            z-index: 10;
        }

        .quick-add {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: var(--black);
            color: var(--white);
            padding: 1.2rem;
            text-align: center;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            transform: translateY(100%);
            transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            border: none;
            cursor: pointer;
            font-family: inherit;
        }

        .product:hover .quick-add {
            transform: translateY(0);
        }

        .product-info {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }

        .product-details h3 {
            font-size: 1rem;
            font-weight: 700;
            text-transform: lowercase;
            letter-spacing: -0.01em;
            margin-bottom: 0.3rem;
        }

        .product-details p {
            font-size: 0.75rem;
            opacity: 0.4;
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }

        .product-price {
            font-size: 0.9rem;
            font-weight: 700;
            text-align: right;
        }

        .product-price .original {
            text-decoration: line-through;
            opacity: 0.3;
            display: block;
            font-size: 0.75rem;
            margin-bottom: 0.2rem;
        }

        /* Корзина */
        .cart-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 2000;
            opacity: 0;
            visibility: hidden;
            transition: all 0.4s;
        }

        .cart-overlay.active {
            opacity: 1;
            visibility: visible;
        }

        .cart-sidebar {
            position: fixed;
            top: 0;
            right: 0;
            width: 450px;
            max-width: 100%;
            height: 100vh;
            background: var(--white);
            z-index: 2001;
            transform: translateX(100%);
            transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1);
            display: flex;
            flex-direction: column;
        }

        .cart-sidebar.active {
            transform: translateX(0);
        }

        .cart-header {
            padding: 2rem;
            border-bottom: 1px solid rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cart-header h2 {
            font-size: 1.2rem;
            font-weight: 700;
            text-transform: lowercase;
            letter-spacing: -0.02em;
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            padding: 0.5rem;
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 2rem;
        }

        .cart-item {
            display: grid;
            grid-template-columns: 100px 1fr auto;
            gap: 1.5rem;
            margin-bottom: 2rem;
            padding-bottom: 2rem;
            border-bottom: 1px solid rgba(0,0,0,0.05);
        }

        .cart-item-image {
            width: 100px;
            height: 130px;
            background: var(--gray);
            overflow: hidden;
        }

        .cart-item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: grayscale(100%);
        }

        .cart-item-details h4 {
            font-size: 0.9rem;
            font-weight: 700;
            text-transform: lowercase;
            margin-bottom: 0.5rem;
        }

        .cart-item-details p {
            font-size: 0.75rem;
            opacity: 0.4;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            margin-bottom: 0.3rem;
        }

        .cart-item-qty {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-top: 1rem;
        }

        .qty-btn {
            width: 30px;
            height: 30px;
            border: 1px solid rgba(0,0,0,0.1);
            background: transparent;
            cursor: pointer;
            font-size: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .cart-item-price {
            font-weight: 700;
            font-size: 0.9rem;
        }

        .remove-item {
            background: none;
            border: none;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            opacity: 0.4;
            cursor: pointer;
            margin-top: 0.5rem;
            transition: opacity 0.3s;
        }

        .remove-item:hover {
            opacity: 1;
        }

        .cart-empty {
            text-align: center;
            padding: 4rem 2rem;
            opacity: 0.4;
        }

        .cart-footer {
            padding: 2rem;
            border-top: 1px solid rgba(0,0,0,0.1);
            background: var(--white);
        }

        .cart-subtotal {
            display: flex;
            justify-content: space-between;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            margin-bottom: 2rem;
            font-size: 1.2rem;
            font-weight: 700;
            text-transform: lowercase;
        }

        .checkout-btn {
            width: 100%;
            padding: 1.5rem;
            background: var(--black);
            color: var(--white);
            border: none;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            cursor: pointer;
            transition: all 0.3s;
            font-family: inherit;
            font-weight: 700;
        }

        .checkout-btn:hover {
            background: var(--dark-gray);
        }

        .continue-shopping {
            display: block;
            text-align: center;
            margin-top: 1rem;
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            opacity: 0.4;
            cursor: pointer;
            transition: opacity 0.3s;
        }

        .continue-shopping:hover {
            opacity: 1;
        }

        /* О бренде */
        .about {
            padding: 10rem 3rem;
            background: var(--black);
            color: var(--white);
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8rem;
            align-items: center;
        }

        .about-content h2 {
            font-size: clamp(2rem, 4vw, 3.5rem);
            font-weight: 700;
            line-height: 1.1;
            letter-spacing: -0.03em;
            text-transform: lowercase;
            margin-bottom: 3rem;
        }

        .about-content p {
            font-size: 1.1rem;
            line-height: 1.6;
            opacity: 0.6;
            margin-bottom: 2rem;
            font-weight: 400;
        }

        .about-image {
            width: 100%;
            height: 80vh;
            background: var(--dark-gray);
            position: relative;
            overflow: hidden;
        }

        .about-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: grayscale(100%) contrast(1.1);
            opacity: 0.8;
        }

        /* Футер */
        footer {
            padding: 6rem 3rem 3rem;
            background: var(--white);
            border-top: 1px solid rgba(0,0,0,0.1);
        }

        .footer-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 4rem;
            margin-bottom: 6rem;
        }

        .footer-brand h3 {
            font-size: 1.5rem;
            font-weight: 700;
            text-transform: lowercase;
            letter-spacing: -0.02em;
            margin-bottom: 1.5rem;
        }

        .footer-brand p {
            font-size: 0.9rem;
            opacity: 0.5;
            line-height: 1.6;
            max-width: 300px;
        }

        .footer-col h4 {
            font-size: 0.75rem;
            margin-bottom: 2rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            opacity: 0.4;
        }

        .footer-col ul {
            list-style: none;
        }

        .footer-col li {
            margin-bottom: 1rem;
        }

        .footer-col a {
            text-decoration: none;
            color: var(--black);
            font-size: 0.9rem;
            opacity: 0.7;
            transition: opacity 0.3s;
            display: inline-block;
        }

        .footer-col a:hover {
            opacity: 1;
        }

        .footer-bottom {
            max-width: 1400px;
            margin: 0 auto;
            padding-top: 3rem;
            border-top: 1px solid rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 2rem;
        }

        .footer-large {
            font-size: clamp(4rem, 12vw, 10rem);
            font-weight: 700;
            text-transform: lowercase;
            letter-spacing: -0.05em;
            opacity: 0.05;
            line-height: 0.9;
        }

        .copyright {
            font-size: 0.75rem;
            opacity: 0.4;
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }

        .social-links {
            display: flex;
            gap: 2rem;
        }

        .social-links a {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            opacity: 0.4;
            transition: opacity 0.3s;
            text-decoration: none;
            color: var(--black);
        }

        .social-links a:hover {
            opacity: 1;
        }

        /* Адаптив */
        @media (max-width: 1024px) {
            .nav-links { display: none; }
            .menu-btn { display: block; }
            .about { grid-template-columns: 1fr; gap: 4rem; }
            .footer-grid { grid-template-columns: 1fr 1fr; }
            .products { grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); }
        }

        @media (max-width: 768px) {
            nav { padding: 1rem 1.5rem; }
            .hero { padding: 0 1.5rem; }
            .collection { padding: 4rem 1.5rem; }
            .filters-container { flex-direction: column; align-items: flex-start; }
            .about { padding: 6rem 1.5rem; }
            .about-image { height: 50vh; }
            footer { padding: 4rem 1.5rem 2rem; }
            .footer-grid { grid-template-columns: 1fr; gap: 3rem; }
            .cart-sidebar { width: 100%; }
        }

        /* Анимации */
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(40px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .animate {
            animation: fadeInUp 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .delay-1 { animation-delay: 0.1s; }
        .delay-2 { animation-delay: 0.2s; }
        .delay-3 { animation-delay: 0.3s; }

        /* Toast уведомление */
        .toast {
            position: fixed;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--black);
            color: var(--white);
            padding: 1rem 2rem;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            z-index: 3000;
            opacity: 0;
            transition: all 0.4s;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }
    </style>
</head>
<body>

    <!-- Навигация -->
    <nav>
        <div class="logo">@Aftermath52</div>
        <ul class="nav-links">
            <li><a href="#collection">Коллекция</a></li>
            <li><a href="#new">Новинки</a></li>
            <li><a href="#about">О бренде</a></li>
            <li><a href="#contact">Контакты</a></li>
        </ul>
        <div class="nav-icons">
            <div class="cart-icon" onclick="toggleCart()">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                    <path d="M6 6h15l-1.5 9h-12z"></path>
                    <circle cx="9" cy="20" r="1"></circle>
                    <circle cx="18" cy="20" r="1"></circle>
                    <path d="M6 6L5 3H2"></path>
                </svg>
                <span class="cart-count" id="cartCount">0</span>
            </div>
            <div class="menu-btn">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Hero -->
    <section class="hero">
        <img src="https://images.unsplash.com/photo-1509631179647-0177331693ae?w=1000&q=80" alt="Model" class="hero-image">
        <div class="hero-content">
            <h1 class="hero-title animate">@Aftermath52</h1>
            <p class="hero-subtitle animate delay-1">Осень / Зима 2025</p>
            <a href="#collection" class="hero-cta animate delay-2">Смотреть коллекцию</a>
        </div>
    </section>

    <!-- Фильтры -->
    <section class="filters-section" id="collection">
        <div class="filters-container">
            <div class="filter-group">
                <span class="filter-label">Категория:</span>
                <div class="filter-options">
                    <button class="filter-btn active" data-filter="all">Все</button>
                    <button class="filter-btn" data-filter="outerwear">Верхняя одежда</button>
                    <button class="filter-btn" data-filter="tops">Верх</button>
                    <button class="filter-btn" data-filter="bottoms">Низ</button>
                    <button class="filter-btn" data-filter="accessories">Аксессуары</button>
                </div>
            </div>
            <div class="filter-group">
                <span class="filter-label">Сортировка:</span>
                <select class="sort-select">
                    <option>По умолчанию</option>
                    <option>По цене ↑</option>
                    <option>По цене ↓</option>
                    <option>Новинки</option>
                </select>
            </div>
        </div>
    </section>

    <!-- Коллекция -->
    <section class="collection">
        <div class="section-header">
            <h2 class="section-title">Коллекция</h2>
            <span class="items-count">12 товаров</span>
        </div>
        
        <div class="products" id="productsGrid">
            <!-- Товар 1 -->
            <div class="product" data-category="outerwear" data-price="2400">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1591047139829-d91aecb6caea?w=600&q=80" alt="Oversized Coat">
                    <span class="product-badge">New</span>
                    <button class="quick-add" onclick="addToCart('Пальто Оверсайз', 2400, 'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Пальто Оверсайз</h3>
                        <p>Верхняя одежда</p>
                    </div>
                    <div class="product-price">€2,400</div>
                </div>
            </div>

            <!-- Товар 2 -->
            <div class="product" data-category="tops" data-price="1890">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1552374196-1ab2a1c593e8?w=600&q=80" alt="Structured Jacket">
                    <button class="quick-add" onclick="addToCart('Куртка Структурная', 1890, 'https://images.unsplash.com/photo-1552374196-1ab2a1c593e8?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Куртка Структурная</h3>
                        <p>Верх</p>
                    </div>
                    <div class="product-price">€1,890</div>
                </div>
            </div>

            <!-- Товар 3 -->
            <div class="product" data-category="bottoms" data-price="980">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=600&q=80" alt="Wide Trousers">
                    <button class="quick-add" onclick="addToCart('Брюки Широкие', 980, 'https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Брюки Широкие</h3>
                        <p>Низ</p>
                    </div>
                    <div class="product-price">€980</div>
                </div>
            </div>

            <!-- Товар 4 -->
            <div class="product" data-category="accessories" data-price="1250">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?w=600&q=80" alt="Minimal Boots">
                    <button class="quick-add" onclick="addToCart('Ботинки Минимал', 1250, 'https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Ботинки Минимал</h3>
                        <p>Аксессуары</p>
                    </div>
                    <div class="product-price">€1,250</div>
                </div>
            </div>

            <!-- Товар 5 -->
            <div class="product" data-category="outerwear" data-price="3200">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1544022613-e87ca75a784a?w=600&q=80" alt="Long Coat">
                    <span class="product-badge">Sale</span>
                    <button class="quick-add" onclick="addToCart('Пальто Макси', 3200, 'https://images.unsplash.com/photo-1544022613-e87ca75a784a?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Пальто Макси</h3>
                        <p>Верхняя одежда</p>
                    </div>
                    <div class="product-price">
                        <span class="original">€4,000</span>
                        €3,200
                    </div>
                </div>
            </div>

            <!-- Товар 6 -->
            <div class="product" data-category="tops" data-price="750">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1618354691373-d851c5c3a990?w=600&q=80" alt="Basic Tee">
                    <button class="quick-add" onclick="addToCart('Футболка Базовая', 750, 'https://images.unsplash.com/photo-1618354691373-d851c5c3a990?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Футболка Базовая</h3>
                        <p>Верх</p>
                    </div>
                    <div class="product-price">€750</div>
                </div>
            </div>

            <!-- Товар 7 -->
            <div class="product" data-category="bottoms" data-price="1100">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1552902865-b72c031ac5ea?w=600&q=80" alt="Cargo Pants">
                    <button class="quick-add" onclick="addToCart('Брюки Карго', 1100, 'https://images.unsplash.com/photo-1552902865-b72c031ac5ea?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Брюки Карго</h3>
                        <p>Низ</p>
                    </div>
                    <div class="product-price">€1,100</div>
                </div>
            </div>

            <!-- Товар 8 -->
            <div class="product" data-category="accessories" data-price="890">
                <div class="product-image">
                    <img src="https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=600&q=80" alt="Leather Bag">
                    <button class="quick-add" onclick="addToCart('Сумка Кожаная', 890, 'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=600&q=80')">Добавить в корзину</button>
                </div>
                <div class="product-info">
                    <div class="product-details">
                        <h3>Сумка Кожаная</h3>
                        <p>Аксессуары</p>
                    </div>
                    <div class="product-price">€890</div>
                </div>
            </div>
        </div>
    </section>

    <!-- О бренде -->
    <section class="about" id="about">
        <div class="about-content">
            <h2>@Aftermath52 — это не просто одежда. Это состояние ума.</h2>
            <p>Мы создаем вещи для тех, кто ценит абсолютную чистоту формы. Никаких лишних деталей, только идеальные пропорции и премиальные материалы.</p>
            <p>Каждая коллекция — это исследование минимализма в его крайней форме. Мы верим, что настоящая роскошь — это свобода от всего лишнего.</p>
        </div>
        <div class="about-image">
            <img src="https://images.unsplash.com/photo-1469334031218-e382a71b716b?w=800&q=80" alt="About">
        </div>
    </section>

    <!-- Футер -->
    <footer id="contact">
        <div class="footer-grid">
            <div class="footer-brand">
                <h3>@Aftermath52</h3>
                <p>Минималистичная одежда премиум-класса. Создано для тех, кто понимает, что меньше — значит больше.</p>
            </div>
            <div class="footer-col">
                <h4>Магазин</h4>
                <ul>
                    <li><a href="#">Новая коллекция</a></li>
                    <li><a href="#">Верхняя одежда</a></li>
                    <li><a href="#">Верх</a></li>
                    <li><a href="#">Низ</a></li>
                    <li><a href="#">Аксессуары</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>Клиентам</h4>
                <ul>
                    <li><a href="#">Доставка</a></li>
                    <li><a href="#">Возврат</a></li>
                    <li><a href="#">Размеры</a></li>
                    <li><a href="#">Уход за изделиями</a></li>
                    <li><a href="#">FAQ</a></li>
                </ul>
            </div>
            <div class="footer-col">
                <h4>Контакты</h4>
                <ul>
                    <li><a href="mailto:hello@aftermath52.com">hello@aftermath52.com</a></li>
                    <li><a href="tel:+74951234567">+7 (495) 123-45-67</a></li>
                    <li><a href="#">Москва, ул. Минимализма, 52</a></li>
                </ul>
            </div>
        </div>
        
        <div class="footer-large">@Aftermath52</div>
        
        <div class="footer-bottom">
            <span class="copyright">© 2025 @Aftermath52. Все права защищены.</span>
            <div class="social-links">
                <a href="#">Instagram</a>
                <a href="#">TikTok</a>
                <a href="#">Pinterest</a>
                <a href="#">Telegram</a>
            </div>
        </div>
    </footer>

    <!-- Корзина -->
    <div class="cart-overlay" id="cartOverlay" onclick="toggleCart()"></div>
    <div class="cart-sidebar" id="cartSidebar">
        <div class="cart-header">
            <h2>Корзина</h2>
            <button class="close-cart" onclick="toggleCart()">×</button>
        </div>
        <div class="cart-items" id="cartItems">
            <div class="cart-empty">
                <p>Ваша корзина пуста</p>
            </div>
        </div>
        <div class="cart-footer" id="cartFooter" style="display: none;">
            <div class="cart-subtotal">
                <span>Подытог</span>
                <span id="cartSubtotal">€0</span>
            </div>
            <div class="cart-total">
                <span>Итого</span>
                <span id="cartTotal">€0</span>
            </div>
            <button class="checkout-btn">Оформить заказ</button>
            <span class="continue-shopping" onclick="toggleCart()">Продолжить покупки</span>
        </div>
    </div>

    <!-- Toast -->
    <div class="toast" id="toast">Товар добавлен в корзину</div>

    <script>
        // Корзина
        let cart = [];
        
        function toggleCart() {
            document.getElementById('cartOverlay').classList.toggle('active');
            document.getElementById('cartSidebar').classList.toggle('active');
            document.body.style.overflow = document.getElementById('cartSidebar').classList.contains('active') ? 'hidden' : '';
        }

        function addToCart(name, price, image) {
            const existingItem = cart.find(item => item.name === name);
            
            if (existingItem) {
                existingItem.qty++;
            } else {
                cart.push({ name, price, image, qty: 1 });
            }
            
            updateCart();
            showToast();
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
        }

        function updateQty(index, change) {
            cart[index].qty += change;
            if (cart[index].qty <= 0) {
                removeFromCart(index);
            } else {
                updateCart();
            }
        }

        function updateCart() {
            const cartItems = document.getElementById('cartItems');
            const cartCount = document.getElementById('cartCount');
            const cartFooter = document.getElementById('cartFooter');
            const cartSubtotal = document.getElementById('cartSubtotal');
            const cartTotal = document.getElementById('cartTotal');
            
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            cartCount.textContent = totalItems;
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<div class="cart-empty"><p>Ваша корзина пуста</p></div>';
                cartFooter.style.display = 'none';
            } else {
                cartItems.innerHTML = cart.map((item, index) => `
                    <div class="cart-item">
                        <div class="cart-item-image">
                            <img src="${item.image}" alt="${item.name}">
                        </div>
                        <div class="cart-item-details">
                            <h4>${item.name}</h4>
                            <p>Размер: M</p>
                            <div class="cart-item-qty">
                                <button class="qty-btn" onclick="updateQty(${index}, -1)">−</button>
                                <span>${item.qty}</span>
                                <button class="qty-btn" onclick="updateQty(${index}, 1)">+</button>
                            </div>
                            <button class="remove-item" onclick="removeFromCart(${index})">Удалить</button>
                        </div>
                        <div class="cart-item-price">€${(item.price * item.qty).toLocaleString()}</div>
                    </div>
                `).join('');
                
                const total = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
                cartSubtotal.textContent = `€${total.toLocaleString()}`;
                cartTotal.textContent = `€${total.toLocaleString()}`;
                cartFooter.style.display = 'block';
            }
        }

        function showToast() {
            const toast = document.getElementById('toast');
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2000);
        }

        // Фильтры
        document.querySelectorAll('.filter-btn').forEach(btn => {
            btn.addEventListener('click', function() {
                document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
                this.classList.add('active');
                
                const filter = this.dataset.filter;
                const products = document.querySelectorAll('.product');
                
                products.forEach(product => {
                    if (filter === 'all' || product.dataset.category === filter) {
                        product.style.display = 'block';
                        setTimeout(() => product.style.opacity = '1', 10);
                    } else {
                        product.style.opacity = '0';
                        setTimeout(() => product.style.display = 'none', 300);
                    }
                });
            });
        });

        // Сортировка
        document.querySelector('.sort-select').addEventListener('change', function() {
            const grid = document.getElementById('productsGrid');
            const products = Array.from(grid.children);
            const sortType = this.value;
            
            products.sort((a, b) => {
                const priceA = parseInt(a.dataset.price);
                const priceB = parseInt(b.dataset.price);
                
                if (sortType === 'По цене ↑') return priceA - priceB;
                if (sortType === 'По цене ↓') return priceB - priceA;
                return 0;
            });
            
            products.forEach(product => grid.appendChild(product));
        });

        // Плавная прокрутка
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>

</body>
</html>
