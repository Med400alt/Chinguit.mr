<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سوقي لعرض التجارة - منصة التجارة الشاملة</title>
    <style>
        :root {
            --primary: #2c3e50;
            --primary-dark: #1a252f;
            --accent: #e67e22;
            --bg-color: #f4f6f8;
            --text-main: #333;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, sans-serif; }
        body { background-color: var(--bg-color); color: var(--text-main); padding-bottom: 90px; }

        /* الهيدر العصري */
        header { 
            background: linear-gradient(135deg, var(--primary), var(--primary-dark)); 
            color: white; 
            padding: 20px; 
            text-align: center; 
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        header h1 { font-size: 22px; font-weight: bold; margin-bottom: 5px; color: #f39c12; }
        header p { font-size: 13px; opacity: 0.9; }

        .container { padding: 15px; max-width: 600px; margin: auto; }
        
        .section-title { font-size: 18px; font-weight: bold; margin: 15px 0 10px; color: var(--text-main); display: flex; align-items: center; gap: 8px; }

        /* شبكة المنتجات */
        .products-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
        
        /* كرت المنتج بتصميم جذاب */
        .product-card { 
            background: white; 
            border-radius: 12px; 
            overflow: hidden; 
            box-shadow: 0 3px 8px rgba(0,0,0,0.04); 
            display: flex; 
            flex-direction: column; 
            transition: transform 0.2s ease;
        }
        .product-card:active { transform: scale(0.98); }
        
        .image-container { position: relative; width: 100%; height: 130px; background: #eee; }
        .product-image { width: 100%; height: 100%; object-fit: cover; }
        
        .badge { 
            position: absolute; 
            top: 8px; right: 8px; 
            background: var(--accent); 
            color: white; 
            font-size: 10px; 
            padding: 3px 6px; 
            border-radius: 4px; 
            font-weight: bold;
        }

        .product-content { padding: 10px; display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between; }
        .product-info h3 { font-size: 14px; margin-bottom: 2px; color: #333; font-weight: 600; }
        .store-owner { font-size: 11px; color: #7f8c8d; margin-bottom: 6px; }
        .product-price { color: #27ae60; font-weight: bold; font-size: 14px; margin-bottom: 8px; }
        
        .add-btn { 
            background-color: var(--primary); 
            color: white; 
            border: none; 
            padding: 8px; 
            border-radius: 6px; 
            cursor: pointer; 
            font-size: 13px; 
            font-weight: 600;
            width: 100%;
            transition: background 0.2s;
        }
        .add-btn:hover { background-color: var(--primary-dark); }

        /* سلة المشتريات */
        .cart-section { 
            background: white; 
            padding: 15px; 
            margin-top: 25px; 
            border-radius: 12px; 
            box-shadow: 0 -4px 15px rgba(0,0,0,0.05);
            border: 2px solid #e2e8f0;
        }
        .cart-section h2 { font-size: 16px; margin-bottom: 10px; color: var(--primary-dark); }
        
        .cart-items-list { max-height: 150px; overflow-y: auto; margin-bottom: 10px; font-size: 13px; }
        .cart-item-row { display: flex; justify-content: space-between; padding: 5px 0; border-bottom: 1px solid #f0f0f0; }
        
        .total-box { display: flex; justify-content: space-between; font-weight: bold; font-size: 15px; margin-top: 10px; padding-top: 8px; border-top: 2px dashed #eee; }
        
        .checkout-btn { 
            background: linear-gradient(135deg, #25D366, #128C7E); 
            width: 100%; 
            padding: 12px; 
            margin-top: 12px; 
            font-size: 15px; 
            font-weight: bold; 
            border: none; 
            color: white; 
            border-radius: 8px; 
            cursor: pointer; 
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
    </style>
</head>
<body>

    <header>
        <h1>🏛️ سوقي لعرض التجارة</h1>
        <p>بضائع متنوعة ومنتجات مختلفة من شتى التجار في مكان واحد</p>
    </header>

    <div class="container">
        <div class="section-title">🔥 أحدث المعروضات والسلع</div>
        <div class="products-grid" id="products-list">
            <!-- يتم تعبئتها تلقائياً عبر الجافاسكريبت -->
        </div>

        <div class="cart-section">
            <h2>🛒 سلة طلبات الصفقات</h2>
            <div id="cart-items" class="cart-items-list">السلة فارغة حالياً.. تصفح المعروضات</div>
            <div class="total-box">
                <span>المجموع الكلي:</span>
                <span id="total-price" style="color: #27ae60;">0 أوقية</span>
            </div>
            <button class="checkout-btn" onclick="checkout()">
                📲 إرسال الطلب للاستفسار أو الشراء عبر واتساب
            </button>
        </div>
    </div>

    <script>
        // قائمة المنتجات المتنوعة تمثل بضائع من تجار مختلفين
        const products = [
            { id: 1, name: 'أرز ممتاز (5 كغ)', store: 'متجر التيسير الغذائي', price: 1500, image: 'https://images.unsplash.com/photo-1586201375761-83865001e31c?w=300', tag: 'مواد غذائية' },
            { id: 2, name: 'ساعة ذكية عصرية', store: 'معرض التقنية الحديثة', price: 4500, image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=300', tag: 'إلكترونيات' },
            { id: 3, name: 'عطر فاخر للرجال', store: 'محل العطور الشرقية', price: 3000, image: 'https://images.unsplash.com/photo-1523293182086-7651a899d37f?w=300', tag: 'هدايا وعطور' },
            { id: 4, name: 'حقيبة ظهر عملية', store: 'متجر العاصفة للأقمشة', price: 2000, image: 'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=300', tag: 'أزياء ومستلزمات' }
        ];

        let cart = [];

        function renderProducts() {
            const listEl = document.getElementById('products-list');
            listEl.innerHTML = '';
            products.forEach(product => {
                listEl.innerHTML += `
                    <div class="product-card">
                        <div class="image-container">
                            <img src="${product.image}" alt="${product.name}" class="product-image">
                            <span class="badge">${product.tag}</span>
                        </div>
                        <div class="product-content">
                            <div class="product-info">
                                <h3>${product.name}</h3>
                                <div class="store-owner">التاجر: ${product.store}</div>
                                <div class="product-price">${product.price} أوقية</div>
                            </div>
                            <button class="add-btn" onclick="addToCart(${product.id})">+ أطلب السلعة</button>
                        </div>
                    </div>
                `;
            });
        }

        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            cart.push(product);
            updateCart();
        }

        function updateCart() {
            const cartEl = document.getElementById('cart-items');
            const totalEl = document.getElementById('total-price');
            let total = 0;
            
            if (cart.length === 0) {
                cartEl.innerHTML = 'السلة فارغة حالياً.. تصفح المعروضات';
            } else {
                cartEl.innerHTML = cart.map((item, index) => `
                    <div class="cart-item-row">
                        <span>${index + 1}. ${item.name} <small>(${item.store})</small></span>
                        <span style="font-weight: bold;">${item.price} أوقية</span>
                    </div>
                `).join('');
                total = cart.reduce((sum, item) => sum + item.price, 0);
            }
            totalEl.innerHTML = `${total} أوقية`;
        }

        function checkout() {
            if (cart.length === 0) {
                alert('الرجاء اختيار سلعة أو منتج أولاً!');
                return;
            }
            let total = cart.reduce((sum, item) => sum + item.price, 0);
            let message = 'السلام عليكم، أريد الاستفسار أو إتمام صفقة للسلع التالية:%0A' + 
                          cart.map((i, idx) => `${idx + 1}- ${i.name} [من عند: ${i.store}] بسعر ${i.price} أوقية`).join('%0A') + 
                          `%0A%0A*المجموع الكلي المقدر: ${total} أوقية*`;
            
            // استبدل الرقم أدناه برقم الواتساب الخاص بك لتستقبل طلبات التجار والزبائن
            const phoneNumber = '22200000000'; 
            window.open(`https://wa.me/${phoneNumber}?text=${message}`, '_blank');
        }

        renderProducts();
    </script>
</body>
</html>




