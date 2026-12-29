# batta-store
# batta-store
<!DOCTYPE html>
<html lang="en" dir="ltr" id="html-root">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Store Management Suite</title>
    <style>
        :root {
            --bg-color: #090d16;
            --sidebar-bg: #020617;
            --text-color: #cbd5e1;
            --card-bg: #1e293b;
            --border-color: #334155;
            --accent: #d4af37; /* Luxury Gold */
            --accent-hover: #f3e5ab;
        }

        body {
            margin: 0;
            font-family: system-ui, -apple-system, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            min-height: 100vh;
        }

        aside {
            width: 280px;
            background-color: var(--sidebar-bg);
            border-right: 1px solid var(--border-color);
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* Automatically flip border sides when RTL Arabic is active */
        [dir="rtl"] aside {
            border-right: none;
            border-left: 1px solid var(--border-color);
        }

        aside h2 {
            font-size: 1.3rem;
            color: var(--accent);
            margin: 0 0 10px 0;
        }

        aside nav a {
            color: #94a3b8;
            text-decoration: none;
            padding: 10px;
            border-radius: 6px;
            display: block;
            transition: 0.2s;
            font-size: 0.95rem;
        }

        aside nav a:hover, aside nav a.active {
            background-color: #334155;
            color: white;
        }

        main {
            flex: 1;
            padding: 30px;
            overflow-y: auto;
        }

        .header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--card-bg);
            padding: 15px 25px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            margin-bottom: 25px;
        }

        .section-box {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 25px;
        }

        h3 {
            color: var(--accent);
            margin-top: 0;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-size: 0.9rem;
            color: #f8fafc;
        }

        input[type="text"], input[type="number"], select, textarea {
            width: 100%;
            padding: 10px;
            background: #0f172a;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            color: white;
            box-sizing: border-box;
        }

        .btn {
            background: var(--accent);
            color: #0f172a;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        .btn:hover {
            background: var(--accent-hover);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            text-align: left;
            padding: 12px;
            border-bottom: 1px solid var(--border-color);
            font-size: 0.9rem;
        }

        /* Automatically flip table text alignment in Arabic RTL mode */
        [dir="rtl"] th, [dir="rtl"] td {
            text-align: right;
        }

        th {
            color: var(--accent);
        }

        .badge-processing { color: #38bdf8; background: rgba(56, 189, 248, 0.1); padding: 4px 8px; border-radius: 4px; }
        .badge-shipped { color: #facc15; background: rgba(250, 204, 21, 0.1); padding: 4px 8px; border-radius: 4px; }
        
        @media(max-width: 768px) {
            body { flex-direction: column; }
            aside { width: 100%; height: auto; }
        }
    </style>
</head>
<body>

    <!-- SIDEBAR NAVIGATION -->
    <aside>
        <h2 data-i18n="store_name">Zayn Batta</h2>
        <nav>
            <a href="#products" class="active" data-i18n="nav_products">📦 Products & Inventory</a>
            <a href="#orders" data-i18n="nav_orders">📋 Orders & Invoices</a>
            <a href="#marketing" data-i18n="nav_marketing">⚡ Flash Sales & Coupons</a>
            <a href="#shipping" data-i18n="nav_shipping">🚚 Shipping & Payments</a>
        </nav>
        <div style="margin-top: 20px;">
            <button class="btn" onclick="toggleLanguage()" style="width: 100%;" id="lang-btn">🌐 العربية (Arabic)</button>
        </div>
    </aside>

    <!-- MAIN DASHBOARD CONTENT -->
    <main>
        <div class="header-bar">
            <h1 style="margin:0; font-size: 1.4rem;" data-i18n="dashboard_title">Store Management Suite</h1>
            <span>Status: <strong style="color: #22c55e;" data-i18n="status_live">Live</strong></span>
        </div>

        <!-- 1. PRODUCTS & INVENTORY MANAGEMENT -->
        <section id="products" class="section-box">
            <h3 data-i18n="prod_heading">Add / Edit Product & Inventory</h3>
            <form onsubmit="event.preventDefault(); alert(currentLang === 'ar' ? 'تم حفظ المنتج بنجاح!' : 'Product saved successfully!');">
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                    <div class="form-group">
                        <label data-i18n="label_title">Product Title (EN / AR)</label>
                        <input type="text" placeholder="e.g., Anime Graphic Tee / قميص أنمي">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_category">Category</label>
                        <select>
                            <option data-i18n="cat_arrivals">Shop Arrivals</option>
                            <option data-i18n="cat_sunflowers">Sunflowers</option>
                            <option data-i18n="cat_pants">Black Pants</option>
                            <option data-i18n="cat_roses">Red Roses</option>
                            <option data-i18n="cat_shirts">White Shirts</option>
                            <option data-i18n="cat_jeans">Blue Jeans</option>
                        </select>
                    </div>
                </div>

                <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 15px;">
                    <div class="form-group">
                        <label data-i18n="label_price">Price ($)</label>
                        <input type="number" placeholder="45.00">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_stock">Stock Quantity</label>
                        <input type="number" value="12">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_options">Sizes / Colors Options</label>
                        <input type="text" placeholder="S, M, L / Red, Black">
                    </div>
                </div>

                <div class="form-group">
                    <label data-i18n="label_images">Upload Multiple Product Images</label>
                    <input type="file" multiple accept="image/*" style="color: #cbd5e1;">
                </div>

                <div class="form-group">
                    <label data-i18n="label_seo">SEO Meta Description</label>
                    <input type="text" placeholder="Shop the luxury custom collection at Batta...">
                </div>

                <button type="submit" class="btn" data-i18n="btn_save">Save Product</button>
            </form>
        </section>

        <!-- 2. ORDERS & INVOICES -->
        <section id="orders" class="section-box">
            <h3 data-i18n="orders_heading">Customer Orders & Status Management</h3>
            <table>
                <thead>
                    <tr>
                        <th data-i18n="th_id">Order ID</th>
                        <th data-i18n="th_customer">Customer</th>
                        <th data-i18n="th_total">Total</th>
                        <th data-i18n="th_status">Status</th>
                        <th data-i18n="th_actions">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>#BAT-1004</td>
                        <td>Sarah Jenkins</td>
                        <td>$125.00</td>
                        <td><span class="badge-processing" data-i18n="status_processing">Processing</span></td>
                        <td>
                            <select onchange="alert(currentLang === 'ar' ? 'تم تحديث الحالة!' : 'Status updated!')" style="padding: 4px; font-size: 0.8rem; width: auto;">
                                <option data-i18n="status_processing">Processing</option>
                                <option data-i18n="status_shipped">Shipped</option>
                                <option data-i18n="status_delivered">Delivered</option>
                            </select>
                            <button class="btn" style="padding: 4px 8px; font-size: 0.8rem;" onclick="window.print()" data-i18n="btn_invoice">Invoice</button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </section>
    </main>

    <!-- CLEAN JAVASCRIPT LANGUAGE TRANSLATOR DICTIONARY -->
    <script>
        let currentLang = 'en';

        const translations = {
            en: {
                store_name: "Zayn Batta",
                nav_products: "📦 Products & Inventory",
                nav_orders: "📋 Orders & Invoices",
                nav_marketing: "⚡ Flash Sales & Coupons",
                nav_shipping: "🚚 Shipping & Payments",
                dashboard_title: "Store Management Suite",
                status_live: "Live",
                prod_heading: "Add / Edit Product & Inventory",
                label_title: "Product Title (EN / AR)",
                label_category: "Category",
                cat_arrivals: "shop arrivals",
                cat_sunflowers: "sunflowers",
                cat_pants: "black pants",
                cat_roses: "red roses",
                cat_shirts: "white shirts",
                cat_jeans: "blue Jeans",
                label_price: "Price ($)",
                label_stock: "Stock Quantity",
                label_options: "Sizes / Colors Options",
                label_images: "Upload Multiple Product Images",
                label_seo: "SEO Meta Description",
                btn_save: "Save Product",
                orders_heading: "Customer Orders & Status Management",
                th_id: "Order ID",
                th_customer: "Customer",
                th_total: "Total",
                th_status: "Status",
                th_actions: "Actions",
                status_processing: "Processing",
                status_shipped: "Shipped",
                status_delivered: "Delivered",
                btn_invoice: "Invoice",
                lang_toggle: "🌐 العربية (Arabic)"
            },
            ar: {
                store_name: "زين باتا",
                nav_products: "📦 المنتجات والمخزون",
                nav_orders: "📋 الطلبات والفواتير",
                nav_marketing: "⚡ العروض السريعة والكوبونات",
                nav_shipping: "🚚 الشحن وطرق الدفع",
                dashboard_title: "لوحة تحكم المتجر",
                status_live: "مباشر",
                prod_heading: "إضافة / تعديل المنتجات والمخزون",
                label_title: "عنوان المنتج (إنجليزي / عربي)",
                label_category: "التصنيف",
                cat_arrivals: "وصل حديثاً",
                cat_sunflowers: "تباع الشمس",
                cat_pants: "بنطلون أسود",
                cat_roses: "ورود حمراء",
                cat_shirts: "قمصان بيضاء",
                cat_jeans: "بنطلون جينز أزرق",
                label_price: "السعر ($)",
                label_stock: "كمية المخزون",
                label_options: "خيارات المقاسات / الألوان",
                label_images: "رفع صور متعددة للمنتج",
                label_seo: "وصف محركات البحث (SEO)",
                btn_save: "حفظ المنتج",
                orders_heading: "طلبات العملاء وإدارة الحالات",
                th_id: "رقم الطلب",
                th_customer: "العميل",
                th_total: "المجموع",
                th_status: "الحالة",
                th_actions: "الإجراءات",
                status_processing: "قيد المعالجة",
                status_shipped: "تم الشحن",
                status_delivered: "تم التوصيل",
                btn_invoice: "فاتورة",
                lang_toggle: "🌐 English (إنجليزي)"
            }
        };

        function toggleLanguage() {
            const root = document.getElementById('html-root');
            const langBtn = document.getElementById('lang-btn');
            
            if (currentLang === 'en') {
                currentLang = 'ar';
                root.setAttribute('dir', 'rtl');
                root.setAttribute('lang', 'ar');
            } else {
                currentLang = 'en';
                root.setAttribute('dir', 'ltr');
                root.setAttribute('lang', 'en');
            }

            document.querySelectorAll('[data-i18n]').forEach(element => {
                const key = element.getAttribute('data-i18n');
                if (translations[currentLang][key]) {
                    element.innerText = translations[currentLang][key];
                }
            });

            langBtn.innerText = translations[currentLang]['lang_toggle'];
        }
    </script>
    <!DOCTYPE html>
<html lang="en" dir="ltr" id="html-root">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Secure Admin Dashboard</title>
    <style>
        :root {
            --bg-color: #090d16;
            --sidebar-bg: #020617;
            --text-color: #cbd5e1;
            --card-bg: #1e293b;
            --border-color: #334155;
            --accent: #d4af37; /* Luxury Gold */
            --accent-hover: #f3e5ab;
        }

        body {
            margin: 0;
            font-family: system-ui, -apple-system, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            min-height: 100vh;
        }

        aside {
            width: 280px;
            background-color: var(--sidebar-bg);
            border-right: 1px solid var(--border-color);
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        /* Automatically flip border sides when RTL is active */
        [dir="rtl"] aside {
            border-right: none;
            border-left: 1px solid var(--border-color);
        }

        aside h2 {
            font-size: 1.3rem;
            color: var(--accent);
            margin: 0 0 10px 0;
        }

        aside nav a {
            color: #94a3b8;
            text-decoration: none;
            padding: 10px;
            border-radius: 6px;
            display: block;
            transition: 0.2s;
            font-size: 0.95rem;
        }

        aside nav a:hover, aside nav a.active {
            background-color: #334155;
            color: white;
        }

        main {
            flex: 1;
            padding: 30px;
            overflow-y: auto;
        }

        .header-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--card-bg);
            padding: 15px 25px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            margin-bottom: 25px;
        }

        .section-box {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 25px;
        }

        h3 {
            color: var(--accent);
            margin-top: 0;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-size: 0.9rem;
            color: #f8fafc;
        }

        input[type="text"], input[type="number"], select, textarea {
            width: 100%;
            padding: 10px;
            background: #0f172a;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            color: white;
            box-sizing: border-box;
        }

        .btn {
            background: var(--accent);
            color: #0f172a;
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }

        .btn:hover {
            background: var(--accent-hover);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            text-align: left;
            padding: 12px;
            border-bottom: 1px solid var(--border-color);
            font-size: 0.9rem;
        }

        /* Automatically flip table text alignment in Arabic mode */
        [dir="rtl"] th, [dir="rtl"] td {
            text-align: right;
        }

        th {
            color: var(--accent);
        }

        .badge-processing { color: #38bdf8; background: rgba(56, 189, 248, 0.1); padding: 4px 8px; border-radius: 4px; }
        .badge-shipped { color: #facc15; background: rgba(250, 204, 21, 0.1); padding: 4px 8px; border-radius: 4px; }
        .badge-delivered { color: #22c55e; background: rgba(34, 197, 94, 0.1); padding: 4px 8px; border-radius: 4px; }

        @media(max-width: 768px) {
            body { flex-direction: column; }
            aside { width: 100%; height: auto; }
        }
    </style>
</head>
<body>

    <!-- SIDEBAR NAVIGATION -->
    <aside>
        <h2 data-i18n="store_name">Zayn Batta</h2>
        <nav>
            <a href="#products" class="active" data-i18n="nav_products">📦 Products & Inventory</a>
            <a href="#orders" data-i18n="nav_orders">📋 Orders & Invoices</a>
            <a href="#marketing" data-i18n="nav_marketing">⚡ Flash Sales & Coupons</a>
            <a href="#shipping" data-i18n="nav_shipping">🚚 Shipping & Payments</a>
        </nav>
        <div style="margin-top: 20px;">
            <button class="btn" onclick="toggleLanguage()" style="width: 100%;" id="lang-btn">🌐 العربية (Arabic)</button>
        </div>
    </aside>

    <!-- MAIN DASHBOARD CONTENT -->
    <main>
        <div class="header-bar">
            <h1 style="margin:0; font-size: 1.4rem;" data-i18n="dashboard_title">Store Management Suite</h1>
            <span>Status: <strong style="color: #22c55e;" data-i18n="status_live">Live</strong></span>
        </div>

        <!-- 1. PRODUCTS & INVENTORY MANAGEMENT -->
        <section id="products" class="section-box">
            <h3 data-i18n="prod_heading">Add / Edit Product & Inventory</h3>
            <form onsubmit="event.preventDefault(); alert(currentLang === 'ar' ? 'تم حفظ المنتج بنجاح!' : 'Product saved successfully!');">
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                    <div class="form-group">
                        <label data-i18n="label_title">Product Title (EN / AR)</label>
                        <input type="text" placeholder="e.g., Anime Tee / قميص أنمي">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_category">Category</label>
                        <select>
                            <option data-i18n="cat_arrivals">Shop Arrivals / وصل حديثاً</option>
                            <option data-i18n="cat_shirts">Shirts / قمصان</option>
                            <option data-i18n="cat_pants">Black Pants / بنطلون أسود</option>
                            <option data-i18n="cat_roses">Red Roses / ورود حمراء</option>
                        </select>
                    </div>
                </div>

                <div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 15px;">
                    <div class="form-group">
                        <label data-i18n="label_price">Price ($)</label>
                        <input type="number" placeholder="45.00">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_stock">Stock Quantity</label>
                        <input type="number" value="12">
                    </div>
                    <div class="form-group">
                        <label data-i18n="label_options">Sizes / Colors</label>
                        <input type="text" placeholder="S, M, L / Red, Black">
                    </div>
                </div>

                <div class="form-group">
                    <label data-i18n="label_images">Upload Multiple Product Images</label>
                    <input type="file" multiple accept="image/*" style="color: #cbd5e1;">
                </div>

                <div class="form-group">
                    <label data-i18n="label_seo">SEO Meta Description</label>
                    <input type="text" placeholder="Shop luxury custom anime apparel at Zayn Batta...">
                </div>

                <button type="submit" class="btn" data-i18n="btn_save">Save Product</button>
            </form>
        </section>

        <!-- 2. ORDERS & INVOICES -->
        <section id="orders" class="section-box">
            <h3 data-i18n="orders_heading">Customer Orders & Status Management</h3>
            <table>
                <thead>
                    <tr>
                        <th data-i18n="th_id">Order ID</th>
                        <th data-i18n="th_customer">Customer</th>
                        <th data-i18n="th_total">Total</th>
                        <th data-i18n="th_status">Status</th>
                        <th data-i18n="th_actions">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>#BAT-1004</td>
                        <td>Sarah Jenkins</td>
                        <td>$125.00</td>
                        <td><span class="badge-processing" data-i18n="status_processing">Processing</span></td>
                        <td>
                            <select onchange="alert(currentLang === 'ar' ? 'تم تحديث الحالة!' : 'Status updated!')" style="padding: 4px; font-size: 0.8rem; width: auto;">
                                <option data-i18n="status_processing">Processing</option>
                                <option data-i18n="status_shipped">Shipped</option>
                                <option data-i18n="status_delivered">Delivered</option>
                            </select>
                            <button class="btn" style="padding: 4px 8px; font-size: 0.8rem;" onclick="window.print()" data-i18n="btn_invoice">Invoice</button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </section>
    </main>

    <!-- AUTOMATED LANGUAGE TOGGLE SCRIPT -->
    <script>
        let currentLang = 'en';

        const translations = {
            en: {
                store_name: "Zayn Batta",
                nav_products: "📦 Products & Inventory",
                nav_orders: "📋 Orders & Invoices",
                nav_marketing: "⚡ Flash Sales & Coupons",
                nav_shipping: "🚚 Shipping & Payments",
                dashboard_title: "Store Management Suite",
                status_live: "Live",
                prod_heading: "Add / Edit Product & Inventory",
                label_title: "Product Title (EN / AR)",
                label_category: "Category",
                cat_arrivals: "Shop Arrivals",
                cat_shirts: "Shirts",
                cat_pants: "Black Pants",
                cat_roses: "Red Roses",
                label_price: "Price ($)",
                label_stock: "Stock Quantity",
                label_options: "Sizes / Colors",
                label_images: "Upload Multiple Product Images",
                label_seo: "SEO Meta Description",
                btn_save: "Save Product",
                orders_heading: "Customer Orders & Status Management",
                th_id: "Order ID",
                th_customer: "Customer",
                th_total: "Total",
                th_status: "Status",
                th_actions: "Actions",
                status_processing: "Processing",
                status_shipped: "Shipped",
                status_delivered: "Delivered",
                btn_invoice: "Invoice",
                lang_toggle: "🌐 العربية (Arabic)"
            },
            ar: {
                store_name: "زين باتا",
                nav_products: "📦 المنتجات والمخزون",
                nav_orders: "📋 الطلبات والفواتير",
                nav_marketing: "⚡ العروض السريعة والكوبونات",
                nav_shipping: "🚚 الشحن وطرق الدفع",
                dashboard_title: "لوحة تحكم المتجر",
                status_live: "مباشر",
                prod_heading: "إضافة / تعديل المنتجات والمخزون",
                label_title: "عنوان المنتج (إنجليزي / عربي)",
                label_category: "التصنيف",
                cat_arrivals: "وصل حديثاً",
                cat_shirts: "قمصان",
                cat_pants: "بنطلون أسود",
                cat_roses: "ورود حمراء",
                label_price: "السعر ($)",
                label_stock: "كمية المخزون",
                label_options: "المقاسات / الألوان",
                label_images: "رفع صور متعددة للمنتج",
                label_seo: "وصف محركات البحث (SEO)",
                btn_save: "حفظ المنتج",
                orders_heading: "طلبات العملاء وإدارة الحالات",
                th_id: "رقم الطلب",
                th_customer: "العميل",
                th_total: "المجموع",
                th_status: "الحالة",
                th_actions: "الإجراءات",
                status_processing: "قيد المعالجة",
                status_shipped: "تم الشحن",
                status_delivered: "تم التوصيل",
                btn_invoice: "فاتورة",
                lang_toggle: "🌐 English (إنجليزي)"
            }
        };

        function toggleLanguage() {
            const root = document.getElementById('html-root');
            const langBtn = document.getElementById('lang-btn');
            
            if (currentLang === 'en') {
                currentLang = 'ar';
                root.setAttribute('dir', 'rtl');
                root.setAttribute('lang', 'ar');
            } else {
                currentLang = 'en';
                root.setAttribute('dir', 'ltr');
                root.setAttribute('lang', 'en');
            }

            document.querySelectorAll('[data-i18n]').forEach(element => {
                const key = element.getAttribute('data-i18n');
                if (translations[currentLang][key]) {
                    element.innerText = translations[currentLang][key];
                }
            });

            langBtn.innerText = translations[currentLang]['lang_toggle'];
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Secure Enterprise Admin Dashboard</title>
    <style>
        :root {
            --bg-color: #0d0d0d;
            --sidebar-bg: #141414;
            --card-bg: #1a1a1a;
            --border-color: #2a2a2a;
            --gold: #d4af37;
            --champagne: #f3e5ab;
            --text-main: #fff;
            --text-muted: #888;
            --accent-green: #2ecc71;
            --accent-red: #e74c3c;
            --accent-orange: #f39c12;
            --transition-speed: 0.3s;
        }

        /* Light Mode Variables */
        body.light-mode {
            --bg-color: #f4f4f4;
            --sidebar-bg: #ffffff;
            --card-bg: #ffffff;
            --border-color: #ddd;
            --text-main: #111;
            --text-muted: #666;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            min-height: 100vh;
            transition: background-color var(--transition-speed), color var(--transition-speed);
        }

        /* Sidebar Navigation */
        aside {
            width: 260px;
            background-color: var(--sidebar-bg);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: fixed;
            height: 100vh;
            z-index: 100;
            transition: transform 0.3s ease;
        }

        .brand-box {
            padding: 20px;
            text-align: center;
            border-bottom: 1px solid var(--border-color);
        }

        .brand-box h2 {
            color: var(--gold);
            font-size: 1.3rem;
            letter-spacing: 1px;
        }

        .brand-box p {
            font-size: 0.75rem;
            color: var(--text-muted);
            margin-top: 4px;
        }

        .nav-links {
            list-style: none;
            padding: 20px 10px;
            overflow-y: auto;
            flex-grow: 1;
        }

        .nav-links li {
            margin-bottom: 5px;
        }

        .nav-links a {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 15px;
            color: var(--text-muted);
            text-decoration: none;
            border-radius: 6px;
            font-size: 0.9rem;
            transition: all 0.2s;
        }

        .nav-links a:hover, .nav-links a.active {
            background-color: rgba(212, 175, 55, 0.1);
            color: var(--gold);
        }

        .sidebar-footer {
            padding: 15px;
            border-top: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        /* Main Content Area */
        main {
            margin-left: 260px;
            flex-grow: 1;
            padding: 30px;
            max-width: calc(100vw - 260px);
        }

        /* Top Header Bar */
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 15px 25px;
            border-radius: 8px;
            margin-bottom: 30px;
        }

        .top-bar-controls {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        /* Buttons & Inputs */
        button, .btn {
            background-color: var(--gold);
            color: #111;
            border: none;
            padding: 10px 18px;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: opacity 0.2s;
            text-decoration: none;
            display: inline-block;
            text-align: center;
        }

        button:hover, .btn:hover {
            opacity: 0.85;
        }

        .btn-secondary {
            background-color: transparent;
            color: var(--gold);
            border: 1px solid var(--gold);
        }

        .btn-danger {
            background-color: var(--accent-red);
            color: #fff;
        }

        input, select, textarea {
            width: 100%;
            padding: 10px 14px;
            background-color: var(--bg-color);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            border-radius: 6px;
            font-size: 0.9rem;
            margin-top: 6px;
            margin-bottom: 15px;
        }

        label {
            font-size: 0.85rem;
            color: var(--text-muted);
            font-weight: 600;
        }

        /* Dashboard Overview Cards Grid */
        .metrics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .metric-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 20px;
            border-radius: 8px;
            position: relative;
            overflow: hidden;
        }

        .metric-card h3 {
            font-size: 0.85rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .metric-card .value {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--gold);
            margin-top: 8px;
        }

        .metric-card .trend {
            font-size: 0.75rem;
            color: var(--accent-green);
            margin-top: 5px;
        }

        /* Section Layout Containers */
        .section-panel {
            display: none; /* Controlled via JS tab switching */
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 25px;
            border-radius: 8px;
            margin-bottom: 30px;
        }

        .section-panel.active {
            display: block;
        }

        .section-panel h2 {
            color: var(--gold);
            font-size: 1.25rem;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        /* Tables */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 0.9rem;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid var(--border-color);
        }

        th {
            color: var(--gold);
            font-weight: 600;
            background-color: rgba(255,255,255,0.02);
        }

        tr:hover {
            background-color: rgba(255,255,255,0.01);
        }

        /* Badges & Status */
        .badge {
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 0.75rem;
            font-weight: bold;
        }
        .badge.green { background: rgba(46, 204, 113, 0.15); color: var(--accent-green); }
        .badge.orange { background: rgba(243, 156, 18, 0.15); color: var(--accent-orange); }
        .badge.red { background: rgba(231, 76, 60, 0.15); color: var(--accent-red); }

        /* Privacy Masking Utility */
        .masked {
            filter: blur(5px);
            cursor: pointer;
            transition: filter 0.2s;
        }
        .masked.revealed {
            filter: none;
        }

        /* Responsive */
        @media (max-width: 900px) {
            aside { transform: translateX(-260px); }
            aside.mobile-open { transform: translateX(0); }
            main { margin-left: 0; max-width: 100vw; padding: 15px; }
        }
    </style>
</head>
<body>

    <!-- SIDEBAR NAVIGATION -->
    <aside id="sidebar">
        <div class="brand-box">
            <h2>ZAYN BATTA</h2>
            <p>Enterprise Admin Suite</p>
        </div>
        <ul class="nav-links">
            <li><a href="#" class="nav-item active" onclick="switchTab('overview', this)">📊 Overview & Stats</a></li>
            <li><a href="#" class="nav-item" onclick="switchTab('security', this)">🔐 Auth & Security Logs</a></li>
            <li><a href="#" class="nav-item" onclick="switchTab('editor', this)">🎨 Site Content & Design</a></li>
            <li><a href="#" class="nav-item" onclick="switchTab('analytics', this)">📈 Product & Site Analytics</a></li>
            <li><a href="#" class="nav-item" onclick="switchTab('crm', this)">👥 Customers (CRM)</a></li>
        </ul>
        <div class="sidebar-footer">
            <button class="btn-secondary" onclick="toggleLanguage()">🌐 EN / AR (RTL)</button>
            <button class="btn-secondary" onclick="toggleTheme()">☀️ / 🌙 Theme</button>
        </div>
    </aside>

    <!-- MAIN DASHBOARD CONTENT -->
    <main>
        <!-- TOP HEADER BAR -->
        <div class="top-bar">
            <div>
                <h1 id="page-title" style="font-size: 1.3rem; color: var(--gold);">Dashboard Overview</h1>
                <p style="font-size: 0.8rem; color: var(--text-muted);">Logged in as: <span id="current-role-badge" style="color:var(--gold)">Owner (Full Access)</span></p>
            </div>
            <div class="top-bar-controls">
                <span id="live-clock" style="font-size: 0.85rem; color: var(--text-muted);"></span>
                <button class="btn-danger" onclick="alert('Session Terminated. Redirecting to Login.')">Secure Logout</button>
            </div>
        </div>

        <!-- 1. OVERVIEW SECTION -->
        <section id="overview" class="section-panel active">
            <h2>Live Key Performance Metrics</h2>
            <div class="metrics-grid">
                <div class="metric-card">
                    <h3>Today's Visits</h3>
                    <div class="value">1,428</div>
                    <div class="trend">↑ 12% vs yesterday</div>
                </div>
                <div class="metric-card">
                    <h3>Today's Orders</h3>
                    <div class="value">38</div>
                    <div class="trend">↑ 5 new in last hour</div>
                </div>
                <div class="metric-card">
                    <h3>Daily Revenue</h3>
                    <div class="value">$4,850</div>
                    <div class="trend">↑ High conversion rate</div>
                </div>
                <div class="metric-card">
                    <h3>New Customers</h3>
                    <div class="value">24</div>
                    <div class="trend">Organic & Direct</div>
                </div>
            </div>

            <h2>Top 5 Products Performance</h2>
            <table>
                <thead>
                    <tr>
                        <th>Product Name</th>
                        <th>Views</th>
                        <th>Add-to-Cart</th>
                        <th>Purchases</th>
                        <th>Conversion Rate</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Signature Red Anime Hoodie</td>
                        <td>4,210</td>
                        <td>612</td>
                        <td>145</td>
                        <td><span class="badge green">3.44%</span></td>
                    </tr>
                    <tr>
                        <td>Luxury Black Silk Pants</td>
                        <td>3,890</td>
                        <td>480</td>
                        <td>98</td>
                        <td><span class="badge green">2.51%</span></td>
                    </tr>
                    <tr>
                        <td>Handmade Crimson Red Roses</td>
                        <td>2,540</td>
                        <td>310</td>
                        <td>84</td>
                        <td><span class="badge green">3.30%</span></td>
                    </tr>
                    <tr>
                        <td>Minimalist White Tee</td>
                        <td>1,920</td>
                        <td>195</td>
                        <td>42</td>
                        <td><span class="badge orange">2.18%</span></td>
                    </tr>
                    <tr>
                        <td>Zayn Custom Denim Jacket</td>
                        <td>1,450</td>
                        <td>140</td>
                        <td>31</td>
                        <td><span class="badge orange">2.13%</span></td>
                    </tr>
                </tbody>
            </table>
        </section>

        <!-- 2. AUTH & SECURITY SECTION -->
        <section id="security" class="section-panel">
            <h2>Authentication & Granular Role Permissions</h2>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:20px; margin-bottom: 25px;">
                <div>
                    <label>Active Admin Session Settings</label>
                    <input type="text" value="admin@zaynbatta.com" readonly>
                    <label>Assigned Role</label>
                    <select id="role-selector" onchange="updateRoleDisplay(this.value)">
                        <option value="Owner">Owner (Full Access)</option>
                        <option value="Editor">Editor (Content & Design Only)</option>
                        <option value="Support">Support (Customers Only)</option>
                    </select>
                    <label>Session Timeout Configuration</label>
                    <select>
                        <option>30 Minutes of Inactivity</option>
                        <option>1 Hour</option>
                        <option>End of Browser Session</option>
                    </select>
                    <button style="margin-top:10px;">Save Security Profile</button>
                </div>
                <div>
                    <label>Rate Limiting & 2FA Security</label>
                    <div style="background:var(--bg-color); padding:15px; border-radius:6px; border:1px solid var(--border-color); margin-top:6px;">
                        <p style="font-size:0.85rem; margin-bottom:10px; color:var(--text-muted);">Brute-force protection: Active (Max 5 failed attempts before 15m IP lockout).</p>
                        <label><input type="checkbox" checked> Require TOTP Google Authenticator 2FA</label>
                        <label style="display:block; margin-top:10px;"><input type="checkbox" checked> Enforce HTTPS Secure Cookies Only</label>
                    </div>
                </div>
            </div>

            <h2>Immutable Admin Audit Trail Log</h2>
            <table>
                <thead>
                    <tr>
                        <th>Timestamp</th>
                        <th>Admin User</th>
                        <th>Role</th>
                        <th>Action Performed</th>
                        <th>IP Address</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>2026-11-07 10:14:02</td>
                        <td>zayn@zaynbatta.com</td>
                        <td>Owner</td>
                        <td>Published Site Version v4.2 (Updated Arabic Banners)</td>
                        <td>192.168.1.45</td>
                    </tr>
                    <tr>
                        <td>2026-11-07 09:42:18</td>
                        <td>editor@zaynbatta.com</td>
                        <td>Editor</td>
                        <td>Modified Product Price: Signature Red Hoodie ($120 → $125)</td>
                        <td>172.16.0.12</td>
                    </tr>
                    <tr>
                        <td>2026-11-07 08:30:11</td>
                        <td>support@zaynbatta.com</td>
                        <td>Support</td>
                        <td>Sent Email Broadcast to Segment: VIP Customers</td>
                        <td>10.0.0.88</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <!-- 3. SITE CONTENT & DESIGN EDITOR -->
        <section id="editor" class="section-panel">
            <h2>Visual Design & Bilingual Content CMS</h2>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:20px;">
                <div>
                    <label>Site Brand Name (English)</label>
                    <input type="text" value="Zayn Batta Luxury">
                    <label>اسم المتجر (Arabic - العربية)</label>
                    <input type="text" dir="rtl" value="زين باتا للأزياء الفاخرة">

                    <label>Hero Announcement Banner (EN)</label>
                    <input type="text" value="Exclusive Drop: Free Global Shipping over $150">
                    <label>إعلان الشريط العلوي (AR)</label>
                    <input type="text" dir="rtl" value="إصدار حصري: شحن دولي مجاني للطلبات فوق 150 دولار">

                    <label>Primary Brand Color Accent</label>
                    <input type="color" value="#d4af37" style="height:40px; padding:2px;">
                </div>
                <div>
                    <label>Homepage Section Order (Drag & Drop Mock)</label>
                    <select multiple style="height: 135px;">
                        <option>1. Hero Banner Carousel</option>
                        <option>2. Featured Anime Arrivals</option>
                        <option>3. Red Roses & Signature Collection</option>
                        <option>4. Customer Testimonials & Reviews</option>
                    </select>
                    <div style="display:flex; gap:10px; margin-top:15px;">
                        <button class="btn-secondary" style="flex:1;">Save Draft</button>
                        <button style="flex:1;">Publish Live</button>
                    </div>
                    <button class="btn-secondary" style="width:100%; margin-top:10px;" onclick="alert('Restored version v4.1 successfully.')">Version History (One-Click Restore)</button>
                </div>
            </div>
        </section>

        <!-- 4. ANALYTICS SECTION -->
        <section id="analytics" class="section-panel">
            <h2>Detailed Site & Product Traffic Analytics</h2>
            <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                <div style="display:flex; gap:10px;">
                    <button class="btn-secondary" style="padding:6px 12px;">Today</button>
                    <button style="padding:6px 12px;">Last 7 Days</button>
                    <button class="btn-secondary" style="padding:6px 12px;">Last 30 Days</button>
                </div>
                <button class="btn-secondary" onclick="alert('Exporting analytics data to CSV format...')">📥 Export CSV Report</button>
            </div>
            <table>
                <thead>
                    <tr>
                        <th>Page / Path</th>
                        <th>Total Visits</th>
                        <th>Unique Visitors</th>
                        <th>Avg. Time on Page</th>
                        <th>Bounce Rate</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>/index.html (Homepage)</td>
                        <td>8,420</td>
                        <td>6,100</td>
                        <td>2m 14s</td>
                        <td>34.2%</td>
                    </tr>
                    <tr>
                        <td>/shop/red-hoodie</td>
                        <td>3,120</td>
                        <td>2,840</td>
                        <td>3m 45s</td>
                        <td>22.5%</td>
                    </tr>
                    <tr>
                        <td>/collection/roses</td>
                        <td>1,890</td>
                        <td>1,450</td>
                        <td>1m 50s</td>
                        <td>41.0%</td>
                    </tr>
                </tbody>
            </table>
        </section>

        <!-- 5. CUSTOMERS (CRM) SECTION -->
        <section id="crm" class="section-panel">
            <h2>Customer Relationship Management (CRM)</h2>
            <div style="display:flex; justify-content:space-between; margin-bottom:15px;">
                <input type="text" placeholder="Search by name, phone, email, or city..." style="max-width:350px; margin:0;">
                <button onclick="alert('Opening Broadcast Email Modal to Selected Segment...')">✉️ Bulk Email Segment</button>
            </div>
            <table>
                <thead>
                    <tr>
                        <th>Customer Name</th>
                        <th>Phone & Email (Privacy Masked)</th>
                        <th>City</th>
                        <th>Orders</th>
                        <th>Total Spent</th>
                        <th>Direct Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Tariq Al-Mansoor</td>
                        <td>
                            <span class="masked" onclick="this.classList.toggle('revealed')" title="Click to reveal sensitive data">+971 50 123 4567</span><br>
                            <span class="masked" onclick="this.classList.toggle('revealed')" title="Click to reveal sensitive data">tariq@luxury-client.ae</span>
                        </td>
                        <td>Dubai, UAE</td>
                        <td>7</td>
                        <td>$2,450.00</td>
                        <td>
                            <a href="https://wa.me/971501234567" target="_blank" class="btn" style="padding:4px 8px; font-size:0.75rem;">💬 WhatsApp</a>
                            <a href="mailto:tariq@luxury-client.ae" class="btn btn-secondary" style="padding:4px 8px; font-size:0.75rem;">✉️ Email</a>
                        </td>
                    </tr>
                    <tr>
                        <td>Sarah Jenkins</td>
                        <td>
                            <span class="masked" onclick="this.classList.toggle('revealed')" title="Click to reveal sensitive data">+1 (555) 382-9102</span><br>
                            <span class="masked" onclick="this.classList.toggle('revealed')" title="Click to reveal sensitive data">s.jenkins@gmail.com</span>
                        </td>
                        <td>New York, USA</td>
                        <td>3</td>
                        <td>$890.00</td>
                        <td>
                            <a href="https://wa.me/15553829102" target="_blank" class="btn" style="padding:4px 8px; font-size:0.75rem;">💬 WhatsApp</a>
                            <a href="mailto:s.jenkins@gmail.com" class="btn btn-secondary" style="padding:4px 8px; font-size:0.75rem;">✉️ Email</a>
                        </td>
                    </tr>
                </tbody>
            </table>
        </section>
    </main>

    <!-- INTERACTIVE DASHBOARD SCRIPT LOGIC -->
    <script>
        // Tab Switcher Logic
        function switchTab(tabId, element) {
            document.querySelectorAll('.section-panel').forEach(panel => {
                panel.classList.remove('active');
            });
            document.querySelectorAll('.nav-item').forEach(item => {
                item.classList.remove('active');
            });
            document.getElementById(tabId).classList.add('active');
            element.classList.add('active');
            document.getElementById('page-title').innerText = element.innerText.replace(/^[^\w\s]+/, '').trim();
        }

        // Live Clock Generator
        setInterval(() => {
            const now = new Date();
            document.getElementById('live-clock').innerText = now.toLocaleDateString() + ' ' + now.toLocaleTimeString();
        }, 1000);

        // Theme Toggle (Dark / Light)
        function toggleTheme() {
            document.body.classList.toggle('light-mode');
        }

        // Language & RTL Toggle (English / Arabic)
        let isArabic = false;
        function toggleLanguage() {
            isArabic = !isArabic;
            const htmlTag = document.documentElement;
            if (isArabic) {
                htmlTag.setAttribute('dir', 'rtl');
                htmlTag.setAttribute('lang', 'ar');
                alert('Switched to Arabic RTL mode interface.');
            } else {
                htmlTag.setAttribute('dir', 'ltr');
                htmlTag.setAttribute('lang', 'en');
                alert('Switched to English LTR mode interface.');
            }
        }

        // Role Selector Display Badge Updater
        function updateRoleDisplay(roleName) {
            const badge = document.getElementById('current-role-badge');
            if (roleName === 'Owner') badge.innerText = 'Owner (Full Access)';
            else if (roleName === 'Editor') badge.innerText = 'Editor (Content & Design Only)';
            else if (roleName === 'Support') badge.innerText = 'Support (Customers Only)';
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Store Management & Admin Controls</title>
    <style>
        :root {
            --bg-color: #111;
            --card-bg: #1a1a1a;
            --border-color: #333;
            --gold: #d4af37;
            --champagne: #f3e5ab;
            --text-main: #fff;
            --text-muted: #aaa;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 20px;
            border-bottom: 1px solid var(--border-color);
            margin-bottom: 20px;
        }

        h1 {
            color: var(--gold);
            margin-bottom: 5px;
        }

        p {
            color: var(--champagne);
        }

        .dashboard-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-width: 650px;
            margin: 0 auto;
        }

        .admin-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 20px;
            border-radius: 8px;
        }

        .admin-card h2 {
            color: var(--gold);
            font-size: 1.2rem;
            margin-top: 0;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
        }

        label {
            display: block;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-top: 10px;
            margin-bottom: 5px;
        }

        input[type="text"],
        input[type="number"],
        input[type="password"],
        select,
        textarea {
            width: 100%;
            padding: 10px;
            background-color: #222;
            border: 1px solid var(--border-color);
            color: var(--text-main);
            border-radius: 4px;
            box-sizing: border-box;
        }

        .checkbox-group {
            display: flex;
            gap: 15px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .checkbox-group label {
            display: inline;
            color: var(--text-main);
            cursor: pointer;
        }

        button {
            background-color: var(--gold);
            color: #111;
            border: none;
            padding: 12px 20px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            margin-top: 15px;
            width: 100%;
        }

        button:hover {
            background-color: var(--champagne);
        }

        .secondary-btn {
            background-color: #333;
            color: var(--gold);
            border: 1px solid var(--gold);
            margin-top: 10px;
        }

        .danger-btn {
            background-color: #4a1515;
            color: #ff9999;
            border: 1px solid #8a2222;
            margin-top: 10px;
        }

        .alert-box {
            background-color: #2a1a1a;
            border: 1px solid #5a2222;
            padding: 10px;
            border-radius: 4px;
            color: #ff9999;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .order-row {
            background-color: #222;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 10px;
            border: 1px solid var(--border-color);
        }
    </style>
</head>
<body>

    <header>
        <h1>Zayn Batta Store Management</h1>
        <p>Complete Control Dashboard & Admin Center</p>
        <!-- Language Selector Widget Integration -->
        <div id="google_translate_element" style="margin-top: 15px;"></div>
    </header>

    <div class="dashboard-grid">

        <!-- 0. ADMIN CONTROLS & SECURITY SECTION (NEW) -->
        <div class="admin-card" style="border: 1px solid var(--gold);">
            <h2>🔐 Admin Controls & Permissions</h2>
            
            <label for="admin-username">Admin Master Username</label>
            <input type="text" id="admin-username" value="zayn_admin">

            <label for="admin-password">Change Master Password</label>
            <input type="password" id="admin-password" placeholder="Enter new secure password">

            <label>Store Operational Status</label>
            <div class="checkbox-group">
                <label><input type="checkbox" checked> Store Online (Active)</label>
                <label><input type="checkbox"> Maintenance Mode</label>
            </div>

            <label for="staff-access">Staff Role Permissions</label>
            <select id="staff-access">
                <option value="full">Full Admin (Zayn & Client)</option>
                <option value="editor">Product Editor Only</option>
                <option value="fulfillment">Shipping & Orders Only</option>
            </select>

            <button class="secondary-btn">Save Admin Security Settings</button>
            <button class="danger-btn">Log Out of Admin Session</button>
        </div>

        <!-- 1. Inventory & Stock Status -->
        <div class="admin-card">
            <h2>Inventory & Stock Tracking</h2>
            <div class="alert-box">⚠️ Out-of-Stock / Low Stock Alert: Signature Red Shirt (Only 2 left!)</div>
            <label for="stock-level">Update Stock Quantity</label>
            <input type="number" id="stock-level" value="2">
            <button class="secondary-btn">Update Inventory Level</button>
        </div>

        <!-- 2. Product Management (Add, Edit, Images, Sizes, Colors, SEO) -->
        <div class="admin-card">
            <h2>Product Management (Add / Edit)</h2>
            
            <label for="product-name">Product Name</label>
            <input type="text" id="product-name" placeholder="e.g., Anime Graphic Tee / Red Roses">

            <label for="product-category">Category</label>
            <select id="product-category">
                <option value="shop-arrivals">Shop Arrivals</option>
                <option value="red-shirts">Red Shirts</option>
                <option value="black-pants">Black Pants</option>
                <option value="red-roses">Red Roses</option>
                <option value="white-shirts">White Shirts</option>
                <option value="blue-jeans">Blue Jeans</option>
            </select>

            <label for="product-price">Price ($)</label>
            <input type="number" id="product-price" placeholder="45.00">

            <label>Available Sizes</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> S</label>
                <label><input type="checkbox"> M</label>
                <label><input type="checkbox"> L</label>
                <label><input type="checkbox"> XL</label>
            </div>

            <label for="product-colors">Color Options</label>
            <input type="text" id="product-colors" placeholder="e.g., Crimson Red, Jet Black, Pure White">

            <label for="product-images">Image Upload URLs (Multiple)</label>
            <input type="text" id="product-images" placeholder="Paste image links separated by commas">

            <label for="seo-tags">SEO / Search Optimization Tags</label>
            <input type="text" id="seo-tags" placeholder="e.g., zayn, luxury streetwear, anime clothing">

            <button>Save Product to Store</button>
        </div>

        <!-- 3. Orders, Invoices, Shipping Labels, Returns -->
        <div class="admin-card">
            <h2>Orders & Fulfillment</h2>
            
            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1001:</strong> Black Pants - $80.00</p>
                <label for="status-1001" style="margin-top:0;">Change Order Status</label>
                <select id="status-1001">
                    <option value="processing">Processing</option>
                    <option value="shipped" selected>Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1002:</strong> Signature Red Shirt - $120.00</p>
                <label for="status-1002" style="margin-top:0;">Change Order Status</label>
                <select id="status-1002">
                    <option value="processing" selected>Processing</option>
                    <option value="shipped">Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <button class="secondary-btn">Print Selected Invoice & Shipping Label</button>
        </div>

        <!-- 4. Coupons, Discounts & Flash Sales -->
        <div class="admin-card">
            <h2>Coupons & Flash Sale Settings</h2>
            
            <label for="flash-banner">Flash Sale Banner Text</label>
            <input type="text" id="flash-banner" value="Exclusive Drop: Free shipping & 15% off with code ZAYN15">

            <label for="coupon-code">Create / Modify Discount Code</label>
            <input type="text" id="coupon-code" placeholder="e.g., LUXURY20">

            <button class="secondary-btn">Apply Flash Sale & Coupons</button>
        </div>

        <!-- 5. Payment & Shipping Methods -->
        <div class="admin-card">
            <h2>Payment & Shipping Setup</h2>
            
            <label for="payment-gateway">Payment Gateway Integration</label>
            <select id="payment-gateway">
                <option value="stripe">Stripe (Business Account Connected)</option>
                <option value="paypal">PayPal Business</option>
            </select>

            <label for="shipping-zone">Delivery Areas & Pricing</label>
            <select id="shipping-zone">
                <option value="domestic">Domestic US Standard ($5.00)</option>
                <option value="international">International Shipping ($25.00)</option>
            </select>

            <button>Update Store Settings</button>
        </div>

    </div>

    <!-- Google Translate Script -->
    <script type="text/javascript">
      function googleTranslateElementInit() {
        new google.translate.TranslateElement({
          pageLanguage: 'en',
          includedLanguages: 'en,ar',
          layout: google.translate.TranslateElement.InlineLayout.SIMPLE
        }, 'google_translate_element');
      }
    </script>
    <script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Advanced Store Management</title>
    <style>
        :root {
            --bg-color: #111;
            --card-bg: #1a1a1a;
            --border-color: #333;
            --gold: #d4af37;
            --champagne: #f3e5ab;
            --text-main: #fff;
            --text-muted: #aaa;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 20px;
            border-bottom: 1px solid var(--border-color);
            margin-bottom: 20px;
        }

        h1 {
            color: var(--gold);
            margin-bottom: 5px;
        }

        p {
            color: var(--champagne);
        }

        .dashboard-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-width: 650px;
            margin: 0 auto;
        }

        .admin-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 20px;
            border-radius: 8px;
        }

        .admin-card h2 {
            color: var(--gold);
            font-size: 1.2rem;
            margin-top: 0;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
        }

        label {
            display: block;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-top: 10px;
            margin-bottom: 5px;
        }

        input[type="text"],
        input[type="number"],
        select,
        textarea {
            width: 100%;
            padding: 10px;
            background-color: #222;
            border: 1px solid var(--border-color);
            color: var(--text-main);
            border-radius: 4px;
            box-sizing: border-box;
        }

        .checkbox-group, .radio-group {
            display: flex;
            gap: 15px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .checkbox-group label, .radio-group label {
            display: inline;
            color: var(--text-main);
            cursor: pointer;
        }

        button {
            background-color: var(--gold);
            color: #111;
            border: none;
            padding: 12px 20px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            margin-top: 15px;
            width: 100%;
        }

        button:hover {
            background-color: var(--champagne);
        }

        .secondary-btn {
            background-color: #333;
            color: var(--gold);
            border: 1px solid var(--gold);
            margin-top: 10px;
        }

        .alert-box {
            background-color: #2a1a1a;
            border: 1px solid #5a2222;
            padding: 10px;
            border-radius: 4px;
            color: #ff9999;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .order-row {
            background-color: #222;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 10px;
            border: 1px solid var(--border-color);
        }
    </style>
</head>
<body>

    <header>
        <h1>Zayn Batta Store Management</h1>
        <p>Complete Control Dashboard</p>
        <!-- Language Selector Widget Integration -->
        <div id="google_translate_element" style="margin-top: 15px;"></div>
    </header>

    <div class="dashboard-grid">

        <!-- 1. Inventory & Stock Status -->
        <div class="admin-card">
            <h2>Inventory & Stock Tracking</h2>
            <div class="alert-box">⚠️ Out-of-Stock / Low Stock Alert: Signature Red Shirt (Only 2 left!)</div>
            <label for="stock-level">Update Stock Quantity</label>
            <input type="number" id="stock-level" value="2">
            <button class="secondary-btn">Update Inventory Level</button>
        </div>

        <!-- 2. Product Management (Add, Edit, Images, Sizes, Colors, SEO) -->
        <div class="admin-card">
            <h2>Product Management (Add / Edit)</h2>
            
            <label for="product-name">Product Name</label>
            <input type="text" id="product-name" placeholder="e.g., Anime Graphic Tee / Red Roses">

            <label for="product-category">Category</label>
            <select id="product-category">
                <option value="shop-arrivals">Shop Arrivals</option>
                <option value="red-shirts">Red Shirts</option>
                <option value="black-pants">Black Pants</option>
                <option value="red-roses">Red Roses</option>
                <option value="white-shirts">White Shirts</option>
                <option value="blue-jeans">Blue Jeans</option>
            </select>

            <label for="product-price">Price ($)</label>
            <input type="number" id="product-price" placeholder="45.00">

            <label>Available Sizes</label>
            <div class="checkbox-group">
                <label><input type="checkbox"> S</label>
                <label><input type="checkbox"> M</label>
                <label><input type="checkbox"> L</label>
                <label><input type="checkbox"> XL</label>
            </div>

            <label for="product-colors">Color Options</label>
            <input type="text" id="product-colors" placeholder="e.g., Crimson Red, Jet Black, Pure White">

            <label for="product-images">Image Upload URLs (Multiple)</label>
            <input type="text" id="product-images" placeholder="Paste image links separated by commas">

            <label for="seo-tags">SEO / Search Optimization Tags</label>
            <input type="text" id="seo-tags" placeholder="e.g., zayn, luxury streetwear, anime clothing">

            <button>Save Product to Store</button>
        </div>

        <!-- 3. Orders, Invoices, Shipping Labels, Returns -->
        <div class="admin-card">
            <h2>Orders & Fulfillment</h2>
            
            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1001:</strong> Black Pants - $80.00</p>
                <label for="status-1001" style="margin-top:0;">Change Order Status</label>
                <select id="status-1001">
                    <option value="processing">Processing</option>
                    <option value="shipped" selected>Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1002:</strong> Signature Red Shirt - $120.00</p>
                <label for="status-1002" style="margin-top:0;">Change Order Status</label>
                <select id="status-1002">
                    <option value="processing" selected>Processing</option>
                    <option value="shipped">Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <button class="secondary-btn">Print Selected Invoice & Shipping Label</button>
        </div>

        <!-- 4. Coupons, Discounts & Flash Sales -->
        <div class="admin-card">
            <h2>Coupons & Flash Sale Settings</h2>
            
            <label for="flash-banner">Flash Sale Banner Text</label>
            <input type="text" id="flash-banner" value="Exclusive Drop: Free shipping & 15% off with code ZAYN15">

            <label for="coupon-code">Create / Modify Discount Code</label>
            <input type="text" id="coupon-code" placeholder="e.g., LUXURY20">

            <button class="secondary-btn">Apply Flash Sale & Coupons</button>
        </div>

        <!-- 5. Payment & Shipping Methods -->
        <div class="admin-card">
            <h2>Payment & Shipping Setup</h2>
            
            <label for="payment-gateway">Payment Gateway Integration</label>
            <select id="payment-gateway">
                <option value="stripe">Stripe (Business Account Connected)</option>
                <option value="paypal">PayPal Business</option>
            </select>

            <label for="shipping-zone">Delivery Areas & Pricing</label>
            <select id="shipping-zone">
                <option value="domestic">Domestic US Standard ($5.00)</option>
                <option value="international">International Shipping ($25.00)</option>
            </select>

            <button>Update Store Settings</button>
        </div>

    </div>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zayn Batta - Store Management & Admin Controls</title>
    <style>
        :root {
            --bg-color: #111;
            --card-bg: #1a1a1a;
            --border-color: #333;
            --gold: #d4af37;
            --champagne: #f3e5ab;
            --text-main: #fff;
            --text-muted: #aaa;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 20px;
            border-bottom: 1px solid var(--border-color);
            margin-bottom: 20px;
        }

        h1 {
            color: var(--gold);
            margin-bottom: 5px;
        }

        p {
            color: var(--champagne);
        }

        .dashboard-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
            max-width: 650px;
            margin: 0 auto;
        }

        .admin-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 20px;
            border-radius: 8px;
        }

        .admin-card h2 {
            color: var(--gold);
            font-size: 1.2rem;
            margin-top: 0;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
        }

        label {
            display: block;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-top: 10px;
            margin-bottom: 5px;
        }

        input[type="text"],
        input[type="number"],
        input[type="password"],
        select,
        textarea {
            width: 100%;
            padding: 10px;
            background-color: #222;
            border: 1px solid var(--border-color);
            color: var(--text-main);
            border-radius: 4px;
            box-sizing: border-box;
        }

        .checkbox-group {
            display: flex;
            gap: 15px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .checkbox-group label {
            display: inline;
            color: var(--text-main);
            cursor: pointer;
        }

        button {
            background-color: var(--gold);
            color: #111;
            border: none;
            padding: 12px 20px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 4px;
            margin-top: 15px;
            width: 100%;
        }

        button:hover {
            background-color: var(--champagne);
        }

        .secondary-btn {
            background-color: #333;
            color: var(--gold);
            border: 1px solid var(--gold);
            margin-top: 10px;
        }

        .danger-btn {
            background-color: #4a1515;
            color: #ff9999;
            border: 1px solid #8a2222;
            margin-top: 10px;
        }

        .alert-box {
            background-color: #2a1a1a;
            border: 1px solid #5a2222;
            padding: 10px;
            border-radius: 4px;
            color: #ff9999;
            font-size: 0.9rem;
            margin-bottom: 10px;
        }

        .order-row {
            background-color: #222;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 10px;
            border: 1px solid var(--border-color);
        }
    </style>
</head>
<body>

    <header>
        <h1>Zayn Batta Store Management</h1>
        <p>Complete Control Dashboard & Admin Center</p>
        <!-- Language Selector Widget Integration -->
        <div id="google_translate_element" style="margin-top: 15px;"></div>
    </header>

    <div class="dashboard-grid">

        <!-- 0. ADMIN CONTROLS & SECURITY SECTION (NEW) -->
        <div class="admin-card" style="border: 1px solid var(--gold);">
            <h2>🔐 Admin Controls & Permissions</h2>
            
            <label for="admin-username">Admin Master Username</label>
            <input type="text" id="admin-username" value="zayn_admin">

            <label for="admin-password">Change Master Password</label>
            <input type="password" id="admin-password" placeholder="Enter new secure password">

            <label>Store Operational Status</label>
            <div class="checkbox-group">
                <label><input type="checkbox" checked> Store Online (Active)</label>
                <label><input type="checkbox"> Maintenance Mode</label>
            </div>

            <label for="staff-access">Staff Role Permissions</label>
            <select id="staff-access">
                <option value="full">Full Admin (Zayn & Client)</option>
                <option value="editor">Product Editor Only</option>
                <option value="fulfillment">Shipping & Orders Only</option>
            </select>

            <button class="secondary-btn">Save Admin Security Settings</button>
            <button class="danger-btn">Log Out of Admin Session</button>
        </div>

        <!-- 1. Inventory & Stock Status -->
        <div class="admin-card">
            <h2>Inventory & Stock Tracking</h2>
            <div class="alert-box">⚠️ Out-of-Stock / Low Stock Alert: Signature Red Shirt (Only 2 left!)</div>
            <label for="stock-level">Update Stock Quantity</label>
            <input type="number" id="stock-level" value="2">
            <button class="secondary-btn">Update Inventory Level</button>
        </div>

        <!-- 2. Product Management (Add, Edit, Images, Sizes, Colors, SEO) -->
        <div class="admin-card">
            <h2>Product Management (Add / Edit)</h2>
            
            <label for="product-name">Product Name</label>
            <input type="text" id="product-name" placeholder="e.g., Anime Graphic Tee / Red Roses">

            <label for="product-category">Category</label>
            <select id="product-category">
                <option value="shop-arrivals">Shop Arrivals</option>
                <option value="red-shirts">Red Shirts</option>
                <option value="black-pants">Black Pants</option>
                <option value="red-roses">Red Roses</option>
                <option value="white-shirts">White Shirts</option>
                <option value="blue-jeans">Blue Jeans</option>
            </select>

            <label for="product-price">Price ($)</label>
            <input type="number" id="product-price" placeholder="45.00">

            <label>Available Sizes</label>
            <div class="checkbox-group">
                 <label><input type="checkbox">XS</label>
                <label><input type="checkbox"> S</label>
                <label><input type="checkbox"> M</label>
                <label><input type="checkbox"> L</label>
                <label><input type="checkbox"> XL</label>
                 <label><input type="checkbox">XXL</label>
                 <label><input type="checkbox">XXL</label>
            </div>

            <label for="product-colors">Color Options</label>
            <input type="text" id="product-colors" placeholder="e.g., Crimson Red, Jet Black, Pure White">

            <label for="product-images">Image Upload URLs (Multiple)</label>
            <input type="text" id="product-images" placeholder="Paste image links separated by commas">

            <label for="seo-tags">SEO / Search Optimization Tags</label>
            <input type="text" id="seo-tags" placeholder="e.g., zayn, luxury streetwear, anime clothing">

            <button>Save Product to Store</button>
        </div>

        <!-- 3. Orders, Invoices, Shipping Labels, Returns -->
        <div class="admin-card">
            <h2>Orders & Fulfillment</h2>
            
            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1001:</strong> Black Pants - $80.00</p>
                <label for="status-1001" style="margin-top:0;">Change Order Status</label>
                <select id="status-1001">
                    <option value="processing">Processing</option>
                    <option value="shipped" selected>Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <div class="order-row">
                <p style="margin: 0 0 8px 0;"><strong>Order #1002:</strong> Signature Red Shirt - $120.00</p>
                <label for="status-1002" style="margin-top:0;">Change Order Status</label>
                <select id="status-1002">
                    <option value="processing" selected>Processing</option>
                    <option value="shipped">Shipped</option>
                    <option value="delivered">Delivered</option>
                    <option value="cancelled">Cancelled / Return</option>
                </select>
            </div>

            <button class="secondary-btn">Print Selected Invoice & Shipping Label</button>
        </div>

        <!-- 4. Coupons, Discounts & Flash Sales -->
        <div class="admin-card">
            <h2>Coupons & Flash Sale Settings</h2>
            
            <label for="flash-banner">Flash Sale Banner Text</label>
            <input type="text" id="flash-banner" value="Exclusive Drop: Free shipping & 15% off with code ZAYN15">

            <label for="coupon-code">Create / Modify Discount Code</label>
            <input type="text" id="coupon-code" placeholder="e.g., LUXURY20">

            <button class="secondary-btn">Apply Flash Sale & Coupons</button>
        </div>

        <!-- 5. Payment & Shipping Methods -->
        <div class="admin-card">
            <h2>Payment & Shipping Setup</h2>
            
            <label for="payment-gateway">Payment Gateway Integration</label>
            <select id="payment-gateway">
                <option value="stripe">Stripe (Business Account Connected)</option>
                <option value="paypal">PayPal Business</option>
            </select>

            <label for="shipping-zone">Delivery Areas & Pricing</label>
            <select id="shipping-zone">
                <option value="domestic">Domestic US Standard ($5.00)</option>
                <option value="international">International Shipping ($25.00)</option>
            </select>

            <button>Update Store Settings</button>
        </div>
<header>
    <h1>Zayn batta</h1>
    <p>luxury zayn</p>
    <nav>
        <a href="#">shop arrivals</a>
        <a href="#">red shirts</a>
        <a href="#">black pants</a>
        <a href="#">red roses</a>
        <a href="#">white shirts</a>
        <a href="#">blue Jeans</a>
    </nav>

    <!-- Auto-Translation Widget Dropdown -->
    <div id="google_translate_element" style="margin-top: 15px;"></div>
</header>

<style>
    body {
        background-color: #111;
        margin: 0;
        font-family: sans-serif;
    }
    header {
        text-align: center;
        padding: 20px;
    }
    h1 {
        color: #d4af37; /* Rich gold color for the store name */
    }
    p {
        color: #f3e5ab; /* Soft champagne gold for the subtitle */
    }
    nav a {
        color: #d4af37; 
        margin: 0 5px;
        text-decoration: none;
    }
</style>

<!-- Google Translate Script at the bottom of your file (before closing body) -->
<script type="text/javascript">
  function googleTranslateElementInit() {
    new google.translate.TranslateElement(
      {pageLanguage: 'en'}, 
      'google_translate_element'
    );
  }
</script>
<script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

    </div>
</body>
</html>

</body>
</html>

git init
git add 
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
