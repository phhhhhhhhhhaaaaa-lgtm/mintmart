<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>MintMart — ร้านเครื่องเขียนครบวงจร</title>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f6f9f8; --surface: #ffffff; --primary: #10b981; --primary-dark: #059669;
      --primary-soft: #d1fae5; --seller: #0284c7; --seller-soft: #e0f2fe;
      --warn: #d97706; --warn-soft: #fef3c7; --danger: #dc2626; --danger-soft: #fee2e2;
      --text-main: #0f172a; --text-sub: #64748b; --border: #e2e8f0;
      --shadow: 0 8px 24px -4px rgba(15, 23, 42, 0.06); --radius: 18px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Prompt', sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background-color: var(--bg); color: var(--text-main); padding-bottom: 96px; }
    .login-screen { min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; background: linear-gradient(135deg, #ecfdf5 0%, #e0f2fe 100%); }
    .login-card { width: 100%; max-width: 420px; background: white; border: 1px solid var(--border); border-radius: 24px; padding: 24px; box-shadow: var(--shadow); }
    .navbar { position: sticky; top: 0; z-index: 50; background: rgba(255,255,255,0.96); backdrop-filter: blur(10px); border-bottom: 1px solid var(--border); padding: 10px 14px; }
    .nav-inner { max-width: 680px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .brand { display: flex; align-items: center; gap: 7px; font-weight: 700; font-size: 16px; color: var(--primary-dark); }
    .brand-icon { width: 30px; height: 30px; border-radius: 9px; background: linear-gradient(135deg, #10b981, #059669); color: white; display: flex; align-items: center; justify-content: center; font-size: 16px; }
    .role-pill { font-size: 11px; font-weight: 700; padding: 4px 10px; border-radius: 999px; }
    .role-buyer { background: var(--primary-soft); color: var(--primary-dark); }
    .role-seller { background: var(--seller-soft); color: var(--seller); }
        .container { max-width: 680px; margin: 0 auto; padding: 14px 16px; }
    .user-bar { display: flex; align-items: center; justify-content: space-between; background: white; border: 1px solid var(--border); border-radius: 14px; padding: 9px 12px; margin-bottom: 12px; font-size: 12px; gap: 8px; }
    .promo-banner { background: linear-gradient(135deg, #059669 0%, #0ea5e9 100%); color: white; border-radius: 20px; padding: 14px 16px; margin-bottom: 12px; display: flex; align-items: center; justify-content: space-between; gap: 10px; box-shadow: 0 8px 20px rgba(5,150,105,0.2); }
    .promo-pill { background: #fef08a; color: #854d0e; font-size: 11px; font-weight: 700; padding: 2px 9px; border-radius: 999px; display: inline-block; margin-bottom: 4px; }
    .hero { background: linear-gradient(135deg, #ecfdf5 0%, #e0f2fe 100%); border: 1px solid #a7f3d0; border-radius: 18px; padding: 14px; margin-bottom: 12px; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .hero h1 { font-size: 16px; font-weight: 700; color: #064e3b; margin-bottom: 2px; }
    .hero p { font-size: 12px; color: #334155; }
    .search-box { width: 100%; padding: 11px 14px; border-radius: 14px; border: 1.5px solid var(--border); background: white; font-size: 14px; margin-bottom: 10px; }
    .cat-list { display: flex; gap: 7px; overflow-x: auto; padding-bottom: 6px; margin-bottom: 12px; }
    .cat-pill { padding: 6px 12px; border-radius: 999px; border: 1px solid var(--border); background: white; font-size: 12px; font-weight: 500; color: var(--text-sub); white-space: nowrap; cursor: pointer; }
    .cat-pill.active { background: var(--primary); border-color: var(--primary); color: white; font-weight: 600; }
    .product-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
    .product-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 11px; box-shadow: var(--shadow); display: flex; flex-direction: column; justify-content: space-between; position: relative; }
    .disc-badge { position: absolute; top: 9px; left: 9px; background: #ef4444; color: white; font-size: 10px; font-weight: 700; padding: 2px 7px; border-radius: 999px; z-index: 2; }
    .product-img { width: 100%; height: 102px; border-radius: 13px; background: #f8fafc; display: flex; align-items: center; justify-content: center; margin-bottom: 7px; font-size: 44px; overflow: hidden; }
    .product-img img { width: 100%; height: 100%; object-fit: cover; }
    .product-cat { font-size: 11px; color: var(--primary-dark); font-weight: 600; }
    .product-title { font-size: 13px; font-weight: 600; margin: 2px 0 3px; line-height: 1.3; }
    .rating-row { font-size: 11px; color: #d97706; font-weight: 600; margin-bottom: 5px; cursor: pointer; }
    .stock-tag { display: inline-block; font-size: 10px; font-weight: 600; padding: 2px 7px; border-radius: 999px; margin-bottom: 5px; }
    .stock-ok { background: var(--primary-soft); color: var(--primary-dark); }
    .stock-low { background: var(--warn-soft); color: var(--warn); }
    .stock-out { background: var(--danger-soft); color: var(--danger); }
    .old-price { font-size: 11px; color: #94a3b8; text-decoration: line-through; margin-right: 4px; }
    .product-price { font-size: 14px; font-weight: 700; color: var(--text-main); margin-bottom: 7px; }
    .add-btn { width: 100%; padding: 8px; border: none; border-radius: 11px; background: var(--primary-soft); color: var(--primary-dark); font-size: 12px; font-weight: 600; cursor: pointer; }
    .add-btn:disabled { background: #e2e8f0; color: #94a3b8; cursor: not-allowed; }
    .rev-btn { width: 100%; margin-top: 5px; padding: 6px; border: 1px solid var(--border); border-radius: 10px; background: #fffbeb; color: #b45309; font-size: 11px; font-weight: 600; cursor: pointer; }
        .floating-cart { position: fixed; bottom: 14px; left: 14px; right: 14px; max-width: 648px; margin: 0 auto; background: #0f172a; color: white; padding: 13px 16px; border-radius: 18px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 12px 28px rgba(15,23,42,0.25); cursor: pointer; z-index: 40; }
    .seller-panel { background: white; border: 1.5px solid #bae6fd; border-radius: 20px; padding: 15px; margin-bottom: 12px; box-shadow: var(--shadow); }
    .low-stock-alert { background: var(--warn-soft); border: 1px solid #fcd34d; color: #92400e; border-radius: 14px; padding: 10px 12px; font-size: 12px; margin-bottom: 12px; font-weight: 600; }
    .stats-3 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 10px; }
    .stat-box { background: #f8fafc; border: 1px solid var(--border); border-radius: 13px; padding: 10px; }
    .chart-box { background: #f8fafc; border: 1px solid var(--border); border-radius: 14px; padding: 11px; margin-bottom: 10px; }
    .bar-row { margin-bottom: 8px; }
    .bar-head { display: flex; justify-content: space-between; font-size: 11px; font-weight: 600; margin-bottom: 3px; }
    .bar-track { width: 100%; height: 10px; background: #e2e8f0; border-radius: 999px; overflow: hidden; }
    .bar-fill { height: 100%; background: linear-gradient(90deg, #10b981, #0284c7); border-radius: 999px; min-width: 4%; }
    .bill-card { border: 1.5px solid var(--border); border-radius: 15px; padding: 13px; margin-bottom: 10px; background: #ffffff; }
    .bill-badge { font-size: 10px; font-weight: 700; padding: 2px 8px; border-radius: 999px; }
    .pay-badge { display: inline-block; font-size: 10px; font-weight: 700; padding: 2px 8px; border-radius: 999px; margin-bottom: 5px; }
    .pay-ok { background: var(--primary-soft); color: var(--primary-dark); }
    .pay-wait { background: var(--warn-soft); color: var(--warn); }
    .st-new { background: var(--warn-soft); color: var(--warn); }
    .st-prep { background: var(--seller-soft); color: var(--seller); }
    .st-ship { background: #ede9fe; color: #6d28d9; }
    .st-done { background: var(--primary-soft); color: var(--primary-dark); }
    .st-cancel { background: var(--danger-soft); color: var(--danger); }
    .mini-btn { border: none; border-radius: 9px; padding: 6px 9px; font-size: 11px; font-weight: 600; cursor: pointer; }
    .bank-box { background: #f0fdf4; border: 1.5px solid #86efac; border-radius: 13px; padding: 11px; margin-bottom: 10px; font-size: 12px; }
    .photo-prev { width: 100%; max-height: 150px; object-fit: cover; border-radius: 12px; margin-top: 6px; border: 1px solid var(--border); cursor: pointer; }
    .zoom-img { width: 100%; max-height: 70vh; object-fit: contain; border-radius: 14px; background: #0f172a; }
    .receipt-box { background: #f8fafc; border: 1.5px dashed #94a3b8; border-radius: 16px; padding: 14px; font-size: 12px; line-height: 1.6; }
    .lock-note { background: #fef2f2; border: 1px solid #fecaca; color: #991b1b; border-radius: 12px; padding: 9px 11px; font-size: 12px; margin-bottom: 10px; }
    .modal-backdrop { position: fixed; inset: 0; background: rgba(15,23,42,0.55); backdrop-filter: blur(4px); z-index: 100; display: flex; align-items: flex-end; justify-content: center; }
    .modal-sheet { background: white; width: 100%; max-width: 680px; max-height: 90vh; overflow-y: auto; border-radius: 24px 24px 0 0; padding: 18px; }
    .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; padding-bottom: 9px; border-bottom: 1px solid var(--border); }
    .close-btn { background: #f1f5f9; border: none; width: 30px; height: 30px; border-radius: 50%; font-weight: 700; cursor: pointer; }
    .cart-row { display: flex; align-items: center; justify-content: space-between; padding: 9px 0; border-bottom: 1px solid #f1f5f9; gap: 8px; }
    .qty-box { display: flex; align-items: center; gap: 7px; }
    .qty-btn { width: 26px; height: 26px; border-radius: 8px; border: 1px solid var(--border); background: white; font-weight: 700; cursor: pointer; }
    .input-field { width: 100%; padding: 10px 12px; border-radius: 12px; border: 1.5px solid var(--border); font-size: 13px; margin-bottom: 9px; background: white; }
    .btn-primary { width: 100%; padding: 12px; border: none; border-radius: 14px; background: linear-gradient(135deg, #10b981, #059669); color: white; font-size: 14px; font-weight: 600; cursor: pointer; }
    .hidden { display: none !important; }
    .toast { position: fixed; top: 66px; left: 50%; transform: translateX(-50%); background: #0f172a; color: white; padding: 8px 16px; border-radius: 999px; font-size: 12px; z-index: 200; white-space: nowrap; }
  </style>
</head>
<body>
  <div id="loginScreen" class="login-screen">
    <div class="login-card">
      <div style="text-align:center; margin-bottom:16px;">
        <div style="font-size:38px; margin-bottom:6px;">✏️</div>
        <h2 style="font-size:20px; font-weight:700; color:#064e3b;">MintMart เข้าสู่ระบบ</h2>
        <p style="font-size:12px; color:var(--text-sub); margin-top:3px;">ล็อกอินด้วยอีเมล ระบบแยกสิทธิ์ลูกค้าและผู้ขายชัดเจน</p>
      </div>
      <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px;">อีเมลผู้ใช้งาน</label>
      <input type="email" id="loginEmail" class="input-field" placeholder="เช่น buyer@gmail.com หรือ seller@mintmart.th" />
      <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px;">ชื่อที่ใช้แสดง</label>
      <input type="text" id="loginName" class="input-field" placeholder="เช่น ภาสวรรธน์" />
      <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px;">ประเภทบัญชี</label>
      <select id="loginRole" class="input-field" onchange="toggleSellerKeyField()">
        <option value="buyer">🛒 บัญชีลูกค้า (เลือกซื้อ / โอนเงิน / รีวิวเฉพาะของที่ซื้อ)</option>
        <option value="seller">📦 บัญชีผู้ขาย (รับบิล / กราฟยอดขาย / จัดการสต็อก)</option>
      </select>
      <div id="sellerPinWrap" class="hidden">
        <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px; color:#0369a1;">รหัสผ่านผู้ขาย (ค่าเริ่มต้น: 1234)</label>
        <input type="password" id="loginSellerPin" class="input-field" placeholder="กรอกรหัสผู้ขาย เช่น 1234" />
      </div>
      <button class="btn-primary" onclick="handleLogin()">เข้าใช้งานระบบ</button>
    </div>
  </div>

  <div id="mainApp" class="hidden">
    <nav class="navbar">
      <div class="nav-inner">
        <div class="brand"><div class="brand-icon">✏️</div><span>MintMart</span></div>
        <span id="headerRoleBadge" class="role-pill role-buyer">🛒 บัญชีลูกค้า</span>
      </div>
    </nav>
    <div id="toast" class="toast hidden">สำเร็จ</div>

    <div id="buyerView" class="container">
      <div class="user-bar">
        <div>บัญชีลูกค้า: <b id="activeUserLabel">-</b></div>
        <button class="mini-btn" style="background:#f1f5f9;" onclick="logoutAccount()">สลับบัญชี</button>
      </div>
      <div class="promo-banner">
        <div>
          <span class="promo-pill">🔥 โปรโมชันพิเศษ</span>
          <div style="font-size: 15px; font-weight: 700;">ลด 10% เฉพาะ "ปากกา" ทุกรุ่น!</div>
          <div style="font-size: 11px; opacity: 0.92;">คำนวณส่วนลดให้อัตโนมัติ • รีวิวได้เฉพาะสินค้าที่เคยสั่งซื้อ</div>
        </div>
        <div style="font-size: 32px;">🖊️</div>
      </div>
      <div class="hero">
        <div><h1>ปากกา ดินสอ สมุด ทิชชู</h1><p>โอนกสิกรแนบสลิปหรือจ่ายตอนรับของก็ได้</p></div>
        <button class="mini-btn" style="background:white; color:var(--primary-dark); border:1px solid #a7f3d0; padding:8px 11px;" onclick="openModal('buyerTrackModal')">🚚 บิลของฉัน</button>
      </div>
      <input type="text" id="searchInput" class="search-box" placeholder="🔍 ค้นหาปากกา ดินสอ สมุด ทิชชู..." oninput="debouncedRenderProducts()" />
      <div class="cat-list">
        <button class="cat-pill active" onclick="setCategory('ทั้งหมด', this)">ทั้งหมด</button>
        <button class="cat-pill" onclick="setCategory('ปากกา', this)">🖊️ ปากกา (-10%)</button>
        <button class="cat-pill" onclick="setCategory('ดินสอ', this)">✏️ ดินสอ</button>
        <button class="cat-pill" onclick="setCategory('สมุด', this)">📒 สมุด</button>
        <button class="cat-pill" onclick="setCategory('ทิชชู', this)">🧻 ทิชชู</button>
      </div>
      <div class="product-grid" id="productGrid"></div>
    </div>
        <div id="sellerView" class="container hidden">
      <div class="user-bar">
        <div>ผู้ขาย: <b id="sellerUserLabel">-</b></div>
        <div style="display:flex; gap:5px;">
          <button class="mini-btn" style="background:#fef3c7;color:#92400e;" onclick="resetDemoData()">รีเซ็ตระบบ</button>
          <button class="mini-btn" style="background:#f1f5f9;" onclick="logoutAccount()">สลับบัญชี</button>
        </div>
      </div>
      <div id="lowStockAlert" class="low-stock-alert hidden"></div>
      <div class="seller-panel">
        <div style="font-size:15px; font-weight:700; color:#0369a1; margin-bottom:10px;">📊 สรุปยอดขาย & กราฟแต่ละเดือน</div>
        <div class="stats-3">
          <div class="stat-box">
            <div style="font-size:11px; color:var(--text-sub);">ยอดขายวันนี้</div>
            <div style="font-size:16px; font-weight:700; color:var(--primary-dark);" id="salesToday">0 บาท</div>
          </div>
          <div class="stat-box">
            <div style="font-size:11px; color:var(--text-sub);">ยอดขายเดือนนี้</div>
            <div style="font-size:16px; font-weight:700; color:#0369a1;" id="salesMonth">0 บาท</div>
          </div>
        </div>
        <div class="chart-box">
          <div style="font-size:12px; font-weight:700; color:#0f172a; margin-bottom:8px;">📈 กราฟยอดขายแต่ละเดือน</div>
          <div id="monthlySalesChart"></div>
        </div>
        <div style="font-size:12px; font-weight:700; margin-bottom:6px; color:#334155;">ยอดขายแยกรายสินค้า (เดือนนี้)</div>
        <div id="productSalesReport" style="font-size:12px;"></div>
      </div>
      <div class="seller-panel">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; gap:6px;">
          <div style="font-size:15px; font-weight:700; color:#0369a1;">📋 บิลสั่งซื้อที่เข้ามา</div>
          <div style="display:flex; gap:5px;">
            <button class="mini-btn" style="background:var(--danger-soft);color:var(--danger);" onclick="clearAllBills()">ล้างบิล</button>
            <button class="mini-btn" style="background:var(--seller-soft);color:var(--seller);" onclick="openModal('addProductModal')">+ เพิ่มสินค้า</button>
          </div>
        </div>
        <div class="cat-list" style="margin-bottom:10px;">
          <button class="cat-pill active" onclick="setBillFilter('ทั้งหมด', this)">ทั้งหมด</button>
          <button class="cat-pill" onclick="setBillFilter('รอรับบิล', this)">รอรับบิล</button>
          <button class="cat-pill" onclick="setBillFilter('กำลังจัดของ', this)">กำลังจัดของ</button>
          <button class="cat-pill" onclick="setBillFilter('จัดส่งแล้ว (มีรูป)', this)">จัดส่งแล้ว</button>
          <button class="cat-pill" onclick="setBillFilter('เสร็จสิ้น', this)">เสร็จสิ้น</button>
        </div>
        <div id="sellerBillsContainer"></div>
      </div>
      <div class="seller-panel">
        <div style="font-size:15px; font-weight:700; margin-bottom:8px;">🛠️ แก้ราคา / เปลี่ยนรูป / จัดการสต็อก</div>
        <div id="sellerStockContainer"></div>
      </div>
    </div>
  </div>
    <div id="floatingCart" class="floating-cart hidden" onclick="openModal('cartModal')">
    <div>
      <div style="font-size: 11px; color: #94a3b8;">ตะกร้า (<span id="floatCount">0</span> ชิ้น)</div>
      <div style="font-size: 15px; font-weight: 700;" id="floatTotal">0 บาท</div>
    </div>
    <div style="background: #10b981; padding: 8px 13px; border-radius: 12px; font-size: 12px; font-weight: 600;">ดูตะกร้า →</div>
  </div>

  <div id="cartModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'cartModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>🛒 ตะกร้าสินค้า</h3><button class="close-btn" onclick="closeModal('cartModal')">✕</button></div>
      <div id="cartItemsContainer"></div>
      <div id="checkoutForm" class="hidden" style="margin-top: 12px;">
        <div style="display:flex; justify-content:space-between; font-size:16px; font-weight:700; margin-bottom:10px; padding-top:8px; border-top:1px dashed var(--border);">
          <span>ยอดชำระสุทธิ</span><span style="color: var(--primary-dark);" id="modalTotalPrice">0 บาท</span>
        </div>
        <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px;">วิธีชำระเงิน</label>
        <select id="payMethod" class="input-field" onchange="toggleBankBox()">
          <option value="จ่ายตอนรับของ / ปลายทาง">🤝 ยังไม่โอนก่อน (จ่ายตอนรับของ / ปลายทาง)</option>
          <option value="โอนเงินกสิกรไทย (1933384760)">🏦 โอนเงินเข้าบัญชีผู้ขาย (กสิกรไทย)</option>
        </select>
        <div id="bankInfoBox" class="bank-box hidden">
          <div style="display:flex; justify-content:space-between; align-items:center;">
            <div style="font-weight:700; color:#065f46;">ธนาคารกสิกรไทย (KBANK)</div>
            <button class="mini-btn" style="background:#10b981; color:white;" onclick="copyAccountNo()">คัดลอกเลขบัญชี</button>
          </div>
          <div>เลขที่บัญชี: <b style="font-size:14px;">1933384760</b></div>
          <div>ชื่อบัญชี: <b>นายธนากร บุราคร</b></div>
          <label style="font-size:11px; font-weight:600; display:block; margin-top:8px; margin-bottom:3px;">แนบรูปสลิปจากคลังภาพในเครื่อง</label>
          <input type="file" id="slipFileInput" accept="image/*" class="input-field" style="margin-bottom:0;" onchange="previewSlip()" />
          <img id="slipPreviewImg" class="photo-prev hidden" alt="ตัวอย่างสลิป" onclick="openImageViewer(this.src, 'ตัวอย่างสลิปโอนเงิน')" />
        </div>
        <label style="font-size:12px; font-weight:600; display:block; margin-bottom:4px;">ช่องทางติดต่อ (กรณีของหมดกระทันหัน / จองของ)</label>
        <input type="text" id="customerContact" class="input-field" placeholder="เช่น เบอร์โทร / IG / Line / ชื่อเล่น" />
        <input type="text" id="customerNote" class="input-field" placeholder="ห้องเรียน / ที่อยู่จัดส่ง" />
        <button class="btn-primary" onclick="confirmOrder()">ยืนยันสั่งซื้อและส่งบิล</button>
      </div>
    </div>
  </div>

  <div id="buyerTrackModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'buyerTrackModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>🚚 บิลของฉัน & สถานะจัดส่ง</h3><button class="close-btn" onclick="closeModal('buyerTrackModal')">✕</button></div>
      <div id="buyerTrackContainer"></div>
    </div>
  </div>

  <div id="receiptModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'receiptModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>🧾 ใบเสร็จรับเงิน / สรุปบิล</h3><button class="close-btn" onclick="closeModal('receiptModal')">✕</button></div>
      <div id="receiptContainer" class="receipt-box"></div>
    </div>
  </div>

  <div id="imageViewerModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'imageViewerModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3 id="imageViewerTitle">🖼️ ดูรูปภาพ</h3><button class="close-btn" onclick="closeModal('imageViewerModal')">✕</button></div>
      <img id="imageViewerSrc" class="zoom-img" alt="รูปขยาย" />
    </div>
  </div>
    <div id="addProductModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'addProductModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>➕ เพิ่มสินค้าใหม่</h3><button class="close-btn" onclick="closeModal('addProductModal')">✕</button></div>
      <select id="newProdCat" class="input-field">
        <option value="ปากกา">ปากกา (ลด 10% อัตโนมัติ)</option><option value="ดินสอ">ดินสอ</option>
        <option value="สมุด">สมุด</option><option value="ทิชชู">ทิชชู</option>
      </select>
      <input type="text" id="newProdName" class="input-field" placeholder="ชื่อสินค้า" />
      <input type="number" step="0.5" id="newProdPrice" class="input-field" placeholder="ตั้งราคาขาย (บาท)" />
      <input type="number" id="newProdStock" class="input-field" placeholder="จำนวนสต็อก (ชิ้น)" value="10" />
      <input type="file" id="newProdFile" accept="image/*" class="input-field" />
      <input type="text" id="newProdEmoji" class="input-field" placeholder="ไอคอนสำรอง" value="🖊️" />
      <button class="btn-primary" onclick="handleAddProduct()">บันทึกสินค้า</button>
    </div>
  </div>

  <div id="editProductModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'editProductModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>✏️ แก้ไขราคาและรูปสินค้า</h3><button class="close-btn" onclick="closeModal('editProductModal')">✕</button></div>
      <input type="hidden" id="editProdIndex" />
      <div id="editProdTitle" style="font-weight:700; margin-bottom:8px;"></div>
      <input type="number" step="0.5" id="editProdPrice" class="input-field" placeholder="ราคาขายใหม่ (บาท)" />
      <input type="file" id="editProdFile" accept="image/*" class="input-field" />
      <input type="text" id="editProdEmoji" class="input-field" placeholder="ไอคอนสำรอง" />
      <button class="btn-primary" onclick="saveEditProduct()">บันทึกราคาและรูปใหม่</button>
    </div>
  </div>

  <div id="shipPhotoModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'shipPhotoModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>📸 ถ่ายรูป / แนบรูปจัดส่งให้ลูกค้า</h3><button class="close-btn" onclick="closeModal('shipPhotoModal')">✕</button></div>
      <input type="hidden" id="shipBillIndex" />
      <input type="file" id="shipPhotoFile" accept="image/*" capture="environment" class="input-field" />
      <button class="btn-primary" onclick="saveShipPhoto()">ยืนยันส่งรูปและอัปเดตสถานะ</button>
    </div>
  </div>

  <div id="reviewModal" class="modal-backdrop hidden" onclick="closeOnBackdrop(event, 'reviewModal')">
    <div class="modal-sheet">
      <div class="modal-header"><h3>⭐ รีวิวสินค้า</h3><button class="close-btn" onclick="closeModal('reviewModal')">✕</button></div>
      <input type="hidden" id="reviewProdId" />
      <div id="reviewProdHeader" style="font-weight:700; margin-bottom:8px;"></div>
      <div id="reviewListContainer" style="margin-bottom:12px;"></div>
      <div id="reviewLockedBox" class="lock-note hidden">🔒 ต้องสั่งซื้อสินค้าชิ้นนี้ก่อนถึงจะให้ดาวและรีวิวได้ครับ</div>
      <div id="reviewFormBox">
        <select id="reviewStar" class="input-field">
          <option value="5">★★★★★ (5 ดาว)</option><option value="4">★★★★☆ (4 ดาว)</option>
          <option value="3">★★★☆☆ (3 ดาว)</option><option value="2">★★☆☆☆ (2 ดาว)</option>
          <option value="1">★☆☆☆☆ (1 ดาว)</option>
        </select>
        <input type="text" id="reviewText" class="input-field" placeholder="เขียนรีวิวสั้นๆ เช่น หมึกเขียนลื่นมาก" />
        <button class="btn-primary" onclick="submitReview()">ส่งรีวิวสินค้า</button>
      </div>
    </div>
  </div>
    <script>
    const SELLER_PIN = "1234";
    const defaultProducts = [
      { id: 1, name: "ปากกาน้ำเงิน 0.5mm", price: 15, stock: 20, category: "ปากกา", emoji: "🖊️", imageUrl: "", bg: "#eff6ff" },
      { id: 2, name: "ปากกาแดง 0.5mm", price: 15, stock: 15, category: "ปากกา", emoji: "🖍️", bg: "#fef2f2" },
      { id: 3, name: "ดินสอกด / ดินสอไม้ 2B", price: 12, stock: 18, category: "ดินสอ", emoji: "✏️", bg: "#fefce8" },
      { id: 4, name: "สมุดจดบันทึกมีเส้น", price: 25, stock: 10, category: "สมุด", emoji: "📒", bg: "#ecfdf5" },
      { id: 5, name: "ทิชชูเปียก / กระดาษทิชชู", price: 20, stock: 12, category: "ทิชชู", emoji: "🧻", bg: "#f8fafc" }
    ];
    let products = JSON.parse(localStorage.getItem("mintmart_v3_products")) || defaultProducts;
    let orders = JSON.parse(localStorage.getItem("mintmart_v3_orders")) || [];
    let reviews = JSON.parse(localStorage.getItem("mintmart_v3_reviews")) || {};
    let currentUser = JSON.parse(localStorage.getItem("mintmart_v3_session")) || null;
    let cart = [], currentCategory = "ทั้งหมด", currentBillFilter = "ทั้งหมด", tempSlipData = "", searchTimer = null;

    function formatTHB(amount) {
      const n = Number(amount) || 0, dec = n % 1 !== 0;
      return n.toLocaleString("th-TH", { minimumFractionDigits: dec ? 2 : 0, maximumFractionDigits: 2 }) + " บาท";
    }
    function loadUserCart() { cart = (currentUser && currentUser.role === "buyer") ? (JSON.parse(localStorage.getItem("mintmart_v3_cart_" + currentUser.email)) || []) : []; }
    function saveState() {
      try {
        localStorage.setItem("mintmart_v3_products", JSON.stringify(products));
        localStorage.setItem("mintmart_v3_orders", JSON.stringify(orders));
        localStorage.setItem("mintmart_v3_reviews", JSON.stringify(reviews));
        if (currentUser) {
          localStorage.setItem("mintmart_v3_session", JSON.stringify(currentUser));
          if (currentUser.role === "buyer") localStorage.setItem("mintmart_v3_cart_" + currentUser.email, JSON.stringify(cart));
        }
      } catch (e) { showToast("พื้นที่เก็บในเบราว์เซอร์เต็ม ลองลบบิลเก่าหรือใช้รูปเล็กลง"); }
    }
    function showToast(text) {
      const el = document.getElementById("toast");
      el.textContent = text; el.classList.remove("hidden");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => el.classList.add("hidden"), 1800);
    }
    function toggleSellerKeyField() {
      document.getElementById("sellerPinWrap").classList.toggle("hidden", document.getElementById("loginRole").value !== "seller");
    }
    function handleLogin() {
      const email = document.getElementById("loginEmail").value.trim().toLowerCase();
      if (!email || !email.includes("@")) { alert("กรุณากรอกอีเมลให้ถูกต้อง"); return; }
      const name = document.getElementById("loginName").value.trim() || email.split("@")[0];
      const role = document.getElementById("loginRole").value;
      if (role === "seller") {
        const pin = document.getElementById("loginSellerPin").value.trim();
        if (pin !== SELLER_PIN) { alert("รหัสผ่านผู้ขายไม่ถูกต้อง (รหัสเริ่มต้นคือ 1234)"); return; }
      }
      currentUser = { email, name, role };
      loadUserCart(); saveState(); applySessionView();
    }
    function applySessionView() {
      document.getElementById("loginScreen").classList.add("hidden");
      document.getElementById("mainApp").classList.remove("hidden");
      const isSeller = currentUser.role === "seller";
      const badge = document.getElementById("headerRoleBadge");
      badge.textContent = isSeller ? "📦 บัญชีผู้ขาย" : "🛒 บัญชีลูกค้า";
      badge.className = "role-pill " + (isSeller ? "role-seller" : "role-buyer");
      document.getElementById("buyerView").classList.toggle("hidden", isSeller);
      document.getElementById("sellerView").classList.toggle("hidden", !isSeller);
      if (isSeller) {
        document.getElementById("sellerUserLabel").textContent = `${currentUser.name} (${currentUser.email})`;
        document.getElementById("floatingCart").classList.add("hidden");
        renderSellerView();
      } else {
        document.getElementById("activeUserLabel").textContent = `${currentUser.name} (${currentUser.email})`;
        updateCartUI(); renderProducts();
      }
    }
    function logoutAccount() {
      currentUser = null; cart = [];
      localStorage.removeItem("mintmart_v3_session");
      document.getElementById("mainApp").classList.add("hidden");
      document.getElementById("floatingCart").classList.add("hidden");
      document.getElementById("loginScreen").classList.remove("hidden");
    }
    function compressImageFile(input, maxWidth = 640) {
      return new Promise((res) => {
        const f = input.files && input.files[0]; if (!f) return res(null);
        const reader = new FileReader();
        reader.onload = () => {
          const img = new Image();
          img.onload = () => {
            const scale = img.width > maxWidth ? maxWidth / img.width : 1;
            const cvs = document.createElement("canvas");
            cvs.width = Math.round(img.width * scale); cvs.height = Math.round(img.height * scale);
            cvs.getContext("2d").drawImage(img, 0, 0, cvs.width, cvs.height);
            res(cvs.toDataURL("image/jpeg", 0.72));
          };
          img.src = reader.result;
        };
        reader.readAsDataURL(f);
      });
    }
    function openImageViewer(src, title = "ดูรูปภาพ") {
      if (!src) return;
      document.getElementById("imageViewerTitle").textContent = title;
      document.getElementById("imageViewerSrc").src = src;
      openModal("imageViewerModal");
    }
    async function previewSlip() {
      tempSlipData = (await compressImageFile(document.getElementById("slipFileInput"), 640)) || "";
      const img = document.getElementById("slipPreviewImg");
      if (tempSlipData) { img.src = tempSlipData; img.classList.remove("hidden"); } else img.classList.add("hidden");
    }
    function hasPurchasedProduct(prodId) {
      if (!currentUser || currentUser.role !== "buyer") return false;
      return orders.some(o => o.buyerEmail === currentUser.email && o.status !== "ยกเลิกแล้ว" && o.items.some(i => i.id === prodId));
    }
    function getAvgRating(prodId) {
      const list = reviews[prodId] || [];
      if (!list.length) return `☆ ยังไม่มีรีวิว`;
      return `★ ${(list.reduce((s, r) => s + r.star, 0) / list.length).toFixed(1)} (${list.length} รีวิว)`;
    }
    function debouncedRenderProducts() {
      clearTimeout(searchTimer);
      searchTimer = setTimeout(renderProducts, 120);
    }
    function setCategory(cat, btn) {
      currentCategory = cat;
      document.querySelectorAll("#buyerView .cat-pill").forEach(p => p.classList.remove("active"));
      btn.classList.add("active"); renderProducts();
    }
    function setBillFilter(st, btn) {
      currentBillFilter = st;
      document.querySelectorAll("#sellerView .cat-pill").forEach(p => p.classList.remove("active"));
      btn.classList.add("active"); renderSellerView();
    }
    function getUnitPrice(prod) { return prod.category === "ปากกา" ? Math.round(prod.price * 0.9 * 100) / 100 : prod.price; }
    function renderProdVisual(prod) { return prod.imageUrl ? `<img src="${prod.imageUrl}" alt="${prod.name}" loading="lazy" />` : (prod.emoji || "📦"); }
    function getStockBadge(stock) {
      if (stock <= 0) return `<span class="stock-tag stock-out">หมด (0 ชิ้น)</span>`;
      if (stock <= 3) return `<span class="stock-tag stock-low">เหลือน้อย: ${stock} ชิ้น</span>`;
      return `<span class="stock-tag stock-ok">เหลือ ${stock} ชิ้น</span>`;
    }
    function renderProducts() {
      const kw = document.getElementById("searchInput").value.trim().toLowerCase();
      const list = products.filter(p => (currentCategory === "ทั้งหมด" || p.category === currentCategory) && (p.name.toLowerCase().includes(kw) || p.category.toLowerCase().includes(kw)));
      const grid = document.getElementById("productGrid");
      if (!list.length) { grid.innerHTML = `<p style="grid-column:1/-1;text-align:center;color:#64748b;padding:30px 0;">ไม่พบสินค้า</p>`; return; }
      grid.innerHTML = list.map(p => {
        const isPen = p.category === "ปากกา", finalPrice = getUnitPrice(p), canRev = hasPurchasedProduct(p.id);
        return `<div class="product-card">${isPen ? `<span class="disc-badge">-10%</span>` : ""}<div><div class="product-img" style="background:${p.bg || '#f8fafc'}">${renderProdVisual(p)}</div><div class="product-cat">${p.category}</div><div class="product-title">${p.name}</div><div class="rating-row" onclick="openReviewModal(${p.id})">${getAvgRating(p.id)}</div>${getStockBadge(p.stock)}</div><div><div class="product-price">${isPen ? `<span class="old-price">${formatTHB(p.price)}</span>` : ""}${formatTHB(finalPrice)}</div><button class="add-btn" ${p.stock <= 0 ? "disabled" : ""} onclick="addToCart(${p.id})">${p.stock <= 0 ? "สินค้าหมด" : "+ ใส่ตะกร้า"}</button><button class="rev-btn" onclick="openReviewModal(${p.id})">${canRev ? "⭐ ให้ดาว / รีวิว" : "🔒 ดูรีวิว (ต้องซื้อก่อน)"}</button></div></div>`;
      }).join("");
    }
  </script>
    <script>
    function copyAccountNo() {
      if (navigator.clipboard) navigator.clipboard.writeText("1933384760").catch(() => {});
      showToast("คัดลอกเลขบัญชี 1933384760 แล้ว!");
    }
    function addToCart(id) {
      const prod = products.find(p => p.id === id); if (!prod || prod.stock <= 0) return;
      const ex = cart.find(i => i.id === id);
      if ((ex ? ex.qty : 0) >= prod.stock) { showToast(`มีเหลือแค่ ${prod.stock} ชิ้นครับ`); return; }
      const uPrice = getUnitPrice(prod);
      if (ex) { ex.qty += 1; ex.price = uPrice; } else cart.push({ id: prod.id, name: prod.name, price: uPrice, emoji: prod.emoji, qty: 1 });
      saveState(); updateCartUI(); showToast(`เพิ่ม "${prod.name}" แล้ว`);
    }
    function reorderBill(orderId) {
      const ord = orders.find(o => o.orderId === orderId); if (!ord) return;
      let added = 0;
      ord.items.forEach(item => {
        const prod = products.find(p => p.id === item.id);
        if (prod && prod.stock > 0) {
          const ex = cart.find(c => c.id === prod.id), uPrice = getUnitPrice(prod);
          const want = Math.min(item.qty, prod.stock - (ex ? ex.qty : 0));
          if (want > 0) {
            if (ex) { ex.qty += want; ex.price = uPrice; }
            else cart.push({ id: prod.id, name: prod.name, price: uPrice, emoji: prod.emoji, qty: want });
            added += want;
          }
        }
      });
      saveState(); updateCartUI(); closeModal("buyerTrackModal");
      showToast(added > 0 ? `ดึงสินค้าลงตะกร้าเพิ่ม ${added} ชิ้นแล้ว` : "สินค้าในบิลนี้หมดสต็อกครับ");
    }
    function cancelBuyerBill(orderId) {
      const idx = orders.findIndex(o => o.orderId === orderId && o.buyerEmail === currentUser.email);
      if (idx === -1 || orders[idx].status !== "รอรับบิล") return;
      if (!confirm(`ยกเลิกบิล #${orderId}?`)) return;
      orders[idx].items.forEach(item => { const p = products.find(x => x.id === item.id); if (p) p.stock += item.qty; });
      orders[idx].status = "ยกเลิกแล้ว";
      saveState(); updateCartUI(); renderProducts(); renderBuyerTrack();
      showToast(`ยกเลิกบิล #${orderId} และคืนสต็อกแล้ว`);
    }
    function changeQty(id, d) {
      const prod = products.find(p => p.id === id), idx = cart.findIndex(i => i.id === id);
      if (idx === -1 || !prod) return;
      const next = cart[idx].qty + d;
      if (d > 0 && next > prod.stock) { showToast(`สต็อกสูงสุด ${prod.stock} ชิ้นครับ`); return; }
      cart[idx].qty = next; if (cart[idx].qty <= 0) cart.splice(idx, 1);
      saveState(); updateCartUI(); renderCartModal();
    }
    function updateCartUI() {
      const qty = cart.reduce((s, i) => s + i.qty, 0), price = cart.reduce((s, i) => s + i.price * i.qty, 0);
      document.getElementById("floatCount").textContent = qty; document.getElementById("floatTotal").textContent = formatTHB(price);
      document.getElementById("floatingCart").classList.toggle("hidden", !(currentUser && currentUser.role === "buyer" && qty > 0));
    }
    function toggleBankBox() { document.getElementById("bankInfoBox").classList.toggle("hidden", !document.getElementById("payMethod").value.includes("โอนเงิน")); }
    function renderCartModal() {
      const c = document.getElementById("cartItemsContainer"), f = document.getElementById("checkoutForm");
      if (!cart.length) { c.innerHTML = `<p style="text-align:center;color:#64748b;padding:24px 0;">ยังไม่มีสินค้าในตะกร้า</p>`; f.classList.add("hidden"); return; }
      f.classList.remove("hidden");
      document.getElementById("modalTotalPrice").textContent = formatTHB(cart.reduce((s, i) => s + i.price * i.qty, 0));
      c.innerHTML = cart.map(i => `<div class="cart-row"><div><div style="font-weight:600;font-size:13px;">${i.emoji} ${i.name}</div><div style="font-size:11px;color:#64748b;">${formatTHB(i.price)} x ${i.qty} = ${formatTHB(i.price * i.qty)}</div></div><div class="qty-box"><button class="qty-btn" onclick="changeQty(${i.id}, -1)">-</button><span style="font-weight:600;min-width:16px;text-align:center;">${i.qty}</span><button class="qty-btn" onclick="changeQty(${i.id}, 1)">+</button></div></div>`).join("");
      tempSlipData = ""; document.getElementById("slipFileInput").value = ""; document.getElementById("slipPreviewImg").classList.add("hidden");
      toggleBankBox();
    }
    function confirmOrder() {
      const contact = document.getElementById("customerContact").value.trim();
      if (!contact) { alert("กรุณากรอกช่องทางติดต่อ (เบอร์โทร / IG / Line) เผื่อจองหรือแจ้งของหมดกระทันหันครับ"); return; }
      for (const i of cart) { const p = products.find(x => x.id === i.id); if (!p || p.stock < i.qty) { alert(`สต็อก "${i.name}" ไม่พอ`); return; } }
      cart.forEach(i => { const p = products.find(x => x.id === i.id); if (p) p.stock -= i.qty; });
      const note = document.getElementById("customerNote").value.trim() || "รับของที่ร้าน";
      const payMethod = document.getElementById("payMethod").value;
      const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
      const now = new Date();
      const ord = {
        orderId: "BILL-" + Math.floor(1000 + Math.random() * 9000),
        buyerEmail: currentUser.email, buyerName: currentUser.name, contact, note, payMethod,
        slipPhoto: payMethod.includes("โอนเงิน") ? tempSlipData : "",
        items: [...cart], total, status: "รอรับบิล", shipPhoto: "",
        createdAt: now.toISOString(), time: now.toLocaleString("th-TH", { dateStyle: "short", timeStyle: "short" })
      };
      orders.unshift(ord); cart = []; document.getElementById("customerContact").value = "";
      saveState(); updateCartUI(); renderProducts(); closeModal("cartModal");
      showToast(`ส่งบิล ${ord.orderId} แล้ว!`);
    }
    function renderSalesSummary() {
      const now = new Date(), y = now.getFullYear(), m = now.getMonth(), d = now.getDate();
      let todaySum = 0, monthSum = 0; const byProd = {}, byMonth = {};
      orders.filter(o => o.status !== "ยกเลิกแล้ว").forEach(o => {
        const dt = o.createdAt ? new Date(o.createdAt) : now;
        const mKey = `${dt.getFullYear()}-${String(dt.getMonth() + 1).padStart(2, "0")}`;
        byMonth[mKey] = (byMonth[mKey] || 0) + o.total;
        const sameM = dt.getFullYear() === y && dt.getMonth() === m, sameD = sameM && dt.getDate() === d;
        if (sameD) todaySum += o.total;
        if (sameM) {
          monthSum += o.total;
          o.items.forEach(i => {
            if (!byProd[i.name]) byProd[i.name] = { qty: 0, money: 0 };
            byProd[i.name].qty += i.qty; byProd[i.name].money += i.price * i.qty;
          });
        }
      });
      document.getElementById("salesToday").textContent = formatTHB(todaySum);
      document.getElementById("salesMonth").textContent = formatTHB(monthSum);
      const mKeys = Object.keys(byMonth).sort();
      const maxVal = Math.max(1, ...mKeys.map(k => byMonth[k]));
      document.getElementById("monthlySalesChart").innerHTML = !mKeys.length
        ? `<div style="font-size:12px;color:var(--text-sub);">ยังไม่มีข้อมูลยอดขายรายเดือน</div>`
        : mKeys.map(k => {
            const pct = Math.round((byMonth[k] / maxVal) * 100);
            return `<div class="bar-row"><div class="bar-head"><span>เดือน ${k}</span><span>${formatTHB(byMonth[k])}</span></div><div class="bar-track"><div class="bar-fill" style="width:${pct}%"></div></div></div>`;
          }).join("");
      const pKeys = Object.keys(byProd);
      document.getElementById("productSalesReport").innerHTML = !pKeys.length
        ? `<div style="color:var(--text-sub);">ยังไม่มีรายการขายในเดือนนี้</div>`
        : pKeys.map(k => `<div style="display:flex;justify-content:space-between;padding:5px 0;border-bottom:1px dashed #e2e8f0;"><span>${k}</span><b>${byProd[k].qty} ชิ้น • ${formatTHB(byProd[k].money)}</b></div>`).join("");
    }
  </script>
    <script>
    function getStatusClass(st) {
      if (st === "ยกเลิกแล้ว") return "st-cancel";
      if (st === "เสร็จสิ้น") return "st-done";
      if (st === "จัดส่งแล้ว (มีรูป)") return "st-ship";
      if (st === "กำลังจัดของ") return "st-prep";
      return "st-new";
    }
    function getPayBadge(o) {
      if (o.payMethod.includes("โอนเงิน")) {
        return o.slipPhoto
          ? `<span class="pay-badge pay-ok">✓ แนบสลิปโอนกสิกรแล้ว</span>`
          : `<span class="pay-badge pay-wait">โอนกสิกร (ยังไม่แนบสลิป)</span>`;
      }
      return `<span class="pay-badge pay-wait">จ่ายตอนรับของ / ปลายทาง</span>`;
    }
    function renderLowStockAlert() {
      const low = products.filter(p => p.stock < 3);
      const el = document.getElementById("lowStockAlert");
      if (!low.length) { el.classList.add("hidden"); return; }
      el.classList.remove("hidden");
      el.textContent = `⚠️ สต็อกใกล้หมด/หมด: ${low.map(p => `${p.name} (${p.stock} ชิ้น)`).join(", ")}`;
    }
    function renderSellerView() {
      renderLowStockAlert();
      renderSalesSummary();
      const bEl = document.getElementById("sellerBillsContainer");
      const list = currentBillFilter === "ทั้งหมด" ? orders : orders.filter(o => o.status === currentBillFilter);
      if (!list.length) {
        bEl.innerHTML = `<p style="text-align:center;color:#64748b;padding:16px 0;">ไม่มีบิลในหมวดนี้</p>`;
      } else {
        bEl.innerHTML = list.map(o => {
          const idx = orders.findIndex(x => x.orderId === o.orderId);
          return `<div class="bill-card"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;"><span style="font-weight:700;color:#0369a1;">#${o.orderId} • ${formatTHB(o.total)}</span><span class="bill-badge ${getStatusClass(o.status)}">${o.status}</span></div>${getPayBadge(o)}<div style="font-size:12px;color:#475569;margin-bottom:4px;">ลูกค้า: <b>${o.buyerName}</b> (${o.buyerEmail}) • ${o.note} • ${o.time}</div><div style="font-size:12px;color:#0284c7;font-weight:600;margin-bottom:7px;">ช่องทางติดต่อ: ${o.contact || "-"}</div><div style="font-size:12px;background:#f8fafc;padding:8px 10px;border-radius:10px;margin-bottom:6px;">${o.items.map(i => `<div>• ${i.emoji} ${i.name} × ${i.qty} (${formatTHB(i.price * i.qty)})</div>`).join("")}</div>${o.slipPhoto ? `<div style="font-size:11px;color:#059669;font-weight:600;margin-top:6px;">สลิปโอนเงิน (กดที่รูปเพื่อดูขยาย):</div><img src="${o.slipPhoto}" class="photo-prev" alt="สลิป" onclick="openImageViewer(this.src, 'สลิปบิล #${o.orderId}')" />` : ""}${o.shipPhoto ? `<div style="font-size:11px;color:#6d28d9;font-weight:600;margin-top:6px;">รูปจัดส่ง (กดที่รูปเพื่อดูขยาย):</div><img src="${o.shipPhoto}" class="photo-prev" alt="รูปส่งของ" onclick="openImageViewer(this.src, 'รูปจัดส่งบิล #${o.orderId}')" />` : ""}<div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:8px;"><button class="mini-btn" style="background:#f1f5f9;" onclick="openReceipt('${o.orderId}')">🧾 ใบเสร็จ</button><button class="mini-btn" style="background:var(--seller-soft);color:var(--seller);" onclick="setBillStatus(${idx}, 'กำลังจัดของ')">กำลังจัดของ</button><button class="mini-btn" style="background:#ede9fe;color:#6d28d9;" onclick="openShipPhotoModal(${idx})">📸 ถ่ายรูปส่งของ</button><button class="mini-btn" style="background:var(--primary-soft);color:var(--primary-dark);" onclick="setBillStatus(${idx}, 'เสร็จสิ้น')">เสร็จสิ้น</button></div></div>`;
        }).join("");
      }
      document.getElementById("sellerStockContainer").innerHTML = products.map((p, idx) => `<div style="display:flex;align-items:center;justify-content:space-between;padding:8px 0;border-bottom:1px solid #f1f5f9;gap:6px;"><div style="font-size:12px;font-weight:600;flex:1;">${p.emoji} ${p.name}<br><span style="color:var(--primary-dark);">${formatTHB(p.price)}</span> <span style="color:var(--text-sub);font-weight:400;">(${p.stock} ชิ้น)</span></div><div style="display:flex;align-items:center;gap:4px;flex-wrap:wrap;justify-content:flex-end;"><button class="mini-btn" style="background:#fef3c7;color:#92400e;" onclick="quickEditPrice(${idx})">แก้ราคา</button><button class="mini-btn" style="background:#f1f5f9;" onclick="openEditProduct(${idx})">รูป</button><button class="qty-btn" onclick="adjustStock(${idx}, -1)">-</button><button class="qty-btn" onclick="adjustStock(${idx}, 1)">+</button><button class="mini-btn" style="background:var(--danger-soft);color:var(--danger);" onclick="deleteProduct(${idx})">ลบ</button></div></div>`).join("");
    }
    function renderBuyerTrack() {
      const el = document.getElementById("buyerTrackContainer");
      const myOrders = orders.filter(o => o.buyerEmail === currentUser.email);
      if (!myOrders.length) {
        el.innerHTML = `<p style="text-align:center;color:#64748b;padding:20px 0;">บัญชีนี้ยังไม่มีบิลสั่งซื้อ</p>`;
        return;
      }
      el.innerHTML = myOrders.map(o => `<div class="bill-card"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;"><span style="font-weight:700;">#${o.orderId} • ${formatTHB(o.total)}</span><span class="bill-badge ${getStatusClass(o.status)}">${o.status}</span></div><div style="font-size:12px;color:#475569;margin-bottom:4px;">${o.payMethod} • ติดต่อ: ${o.contact || "-"} • ${o.time}</div><div style="font-size:12px;color:#334155;">${o.items.map(i => `${i.emoji} ${i.name} ×${i.qty} (${formatTHB(i.price * i.qty)})`).join(", ")}</div>${o.slipPhoto ? `<div style="margin-top:8px;"><div style="font-size:11px;font-weight:600;color:#059669;">สลิปที่แนบไว้ (กดเพื่อดูขยาย):</div><img src="${o.slipPhoto}" class="photo-prev" alt="สลิป" onclick="openImageViewer(this.src, 'สลิปบิล #${o.orderId}')" /></div>` : ""}${o.shipPhoto ? `<div style="margin-top:8px;"><div style="font-size:12px;font-weight:600;color:#6d28d9;">รูปหลักฐานการจัดส่ง (กดเพื่อดูขยาย):</div><img src="${o.shipPhoto}" class="photo-prev" alt="รูปจัดส่ง" onclick="openImageViewer(this.src, 'รูปจัดส่งบิล #${o.orderId}')" /></div>` : `<div style="font-size:11px;color:#94a3b8;margin-top:6px;">รอคนขายอัปเดตหรือแนบรูปจัดส่ง</div>`}<div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:8px;"><button class="mini-btn" style="background:#f1f5f9;" onclick="openReceipt('${o.orderId}')">🧾 ใบเสร็จ</button><button class="mini-btn" style="background:var(--primary-soft);color:var(--primary-dark);" onclick="reorderBill('${o.orderId}')">🔁 สั่งซื้อซ้ำ</button>${o.status === "รอรับบิล" ? `<button class="mini-btn" style="background:var(--danger-soft);color:var(--danger);" onclick="cancelBuyerBill('${o.orderId}')">ยกเลิกบิล</button>` : ""}</div></div>`).join("");
    }
    function openReceipt(orderId) {
      const o = orders.find(x => x.orderId === orderId);
      if (!o) return;
      document.getElementById("receiptContainer").innerHTML = `<div style="text-align:center;font-weight:700;font-size:15px;margin-bottom:6px;">MintMart — ใบเสร็จรับเงิน</div><div>เลขที่บิล: <b>#${o.orderId}</b></div><div>วันที่/เวลา: ${o.time}</div><div>ผู้สั่งซื้อ: ${o.buyerName} (${o.buyerEmail})</div><div>ช่องทางติดต่อ: <b>${o.contact || "-"}</b></div><div>จัดส่ง: ${o.note}</div><div>การชำระ: ${o.payMethod}</div><div>สถานะ: <b>${o.status}</b></div><hr style="margin:8px 0;border:none;border-top:1px dashed #cbd5e1;">${o.items.map(i => `<div style="display:flex;justify-content:space-between;"><span>${i.name} ×${i.qty}</span><b>${formatTHB(i.price * i.qty)}</b></div>`).join("")}<hr style="margin:8px 0;border:none;border-top:1px dashed #cbd5e1;"><div style="display:flex;justify-content:space-between;font-size:14px;font-weight:700;color:#059669;"><span>ยอดรวมสุทธิ</span><span>${formatTHB(o.total)}</span></div>`;
      openModal("receiptModal");
    }
    function openReviewModal(prodId) {
      const p = products.find(x => x.id === prodId);
      if (!p) return;
      document.getElementById("reviewProdId").value = prodId;
      document.getElementById("reviewProdHeader").textContent = `${p.emoji || "📦"} ${p.name} — ${getAvgRating(prodId)}`;
      const list = reviews[prodId] || [];
      document.getElementById("reviewListContainer").innerHTML = !list.length
        ? `<div style="font-size:12px;color:var(--text-sub);padding:8px 0;">ยังไม่มีรีวิวสำหรับสินค้านี้</div>`
        : list.map(r => `<div style="background:#f8fafc;border-radius:10px;padding:8px 10px;margin-bottom:6px;font-size:12px;"><b>${"★".repeat(r.star)}</b> โดย <b>${r.userName}</b>: ${r.comment || "-"}</div>`).join("");
      const eligible = hasPurchasedProduct(prodId);
      document.getElementById("reviewLockedBox").classList.toggle("hidden", eligible);
      document.getElementById("reviewFormBox").classList.toggle("hidden", !eligible);
      document.getElementById("reviewText").value = "";
      openModal("reviewModal");
    }
    function submitReview() {
      const prodId = Number(document.getElementById("reviewProdId").value);
      if (!hasPurchasedProduct(prodId)) { alert("ต้องสั่งซื้อสินค้าชิ้นนี้ก่อนถึงจะให้ดาวและรีวิวได้ครับ"); return; }
      const star = Number(document.getElementById("reviewStar").value);
      const comment = document.getElementById("reviewText").value.trim() || "ใช้งานดีครับ";
      if (!reviews[prodId]) reviews[prodId] = [];
      reviews[prodId].unshift({ userName: currentUser.name, userEmail: currentUser.email, star, comment });
      saveState();
      renderProducts();
      openReviewModal(prodId);
      showToast("บันทึกรีวิวแล้ว!");
    }
    function quickEditPrice(idx) {
      const val = Number(prompt(`ตั้งราคาใหม่สำหรับ "${products[idx].name}" (บาท):`, products[idx].price));
      if (!val || val <= 0) return;
      products[idx].price = val;
      saveState();
      renderSellerView();
      showToast(`แก้ราคาเป็น ${formatTHB(val)} แล้ว`);
    }
    function deleteProduct(idx) {
      if (!confirm(`ลบสินค้า "${products[idx].name}"?`)) return;
      products.splice(idx, 1);
      saveState();
      renderSellerView();
      showToast("ลบสินค้าแล้ว");
    }
    function clearAllBills() {
      if (!orders.length || !confirm("ล้างบิลสั่งซื้อทั้งหมด?")) return;
      orders = [];
      saveState();
      renderSellerView();
      showToast("ล้างบิลทั้งหมดแล้ว");
    }
    function resetDemoData() {
      if (!confirm("รีเซ็ตสินค้าเริ่มต้นและล้างบิลทดสอบทั้งหมด?")) return;
      products = JSON.parse(JSON.stringify(defaultProducts));
      orders = [];
      cart = [];
      saveState();
      renderSellerView();
      showToast("รีเซ็ตข้อมูลเริ่มต้นเรียบร้อย");
    }
    function setBillStatus(idx, st) {
      orders[idx].status = st;
      saveState();
      renderSellerView();
      showToast(`สถานะ: ${st}`);
    }
    function adjustStock(idx, d) {
      products[idx].stock = Math.max(0, products[idx].stock + d);
      saveState();
      renderSellerView();
    }
    function openShipPhotoModal(idx) {
      document.getElementById("shipBillIndex").value = idx;
      document.getElementById("shipPhotoFile").value = "";
      openModal("shipPhotoModal");
    }
    async function saveShipPhoto() {
      const idx = Number(document.getElementById("shipBillIndex").value);
      const img = await compressImageFile(document.getElementById("shipPhotoFile"), 640);
      if (!img) { alert("กรุณาถ่ายรูปหรือเลือกรูปจัดส่งก่อนครับ"); return; }
      orders[idx].shipPhoto = img;
      orders[idx].status = "จัดส่งแล้ว (มีรูป)";
      saveState();
      renderSellerView();
      closeModal("shipPhotoModal");
      showToast("ส่งรูปจัดส่งให้ลูกค้าแล้ว!");
    }
    async function handleAddProduct() {
      const category = document.getElementById("newProdCat").value;
      const name = document.getElementById("newProdName").value.trim();
      const price = Number(document.getElementById("newProdPrice").value);
      const stock = Math.max(0, Number(document.getElementById("newProdStock").value) || 0);
      const emoji = document.getElementById("newProdEmoji").value.trim() || "📦";
      const imageUrl = (await compressImageFile(document.getElementById("newProdFile"), 600)) || "";
      if (!name || !price || price <= 0) { alert("กรุณากรอกชื่อสินค้าและราคาให้ถูกต้อง"); return; }
      products.unshift({ id: Date.now(), name, price, stock, category, emoji, imageUrl, bg: "#f0fdf4" });
      saveState();
      renderSellerView();
      document.getElementById("newProdName").value = "";
      document.getElementById("newProdPrice").value = "";
      document.getElementById("newProdFile").value = "";
      closeModal("addProductModal");
      showToast(`เพิ่ม "${name}" แล้ว`);
    }
    function openEditProduct(idx) {
      const p = products[idx];
      document.getElementById("editProdIndex").value = idx;
      document.getElementById("editProdTitle").textContent = `${p.name} (${p.category})`;
      document.getElementById("editProdPrice").value = p.price;
      document.getElementById("editProdEmoji").value = p.emoji || "";
      document.getElementById("editProdFile").value = "";
      openModal("editProductModal");
    }
    async function saveEditProduct() {
      const idx = Number(document.getElementById("editProdIndex").value);
      const price = Number(document.getElementById("editProdPrice").value);
      const emoji = document.getElementById("editProdEmoji").value.trim() || products[idx].emoji;
      const newImg = await compressImageFile(document.getElementById("editProdFile"), 600);
      if (!price || price <= 0) { alert("กรุณาระบุราคาให้ถูกต้อง"); return; }
      products[idx].price = price;
      products[idx].emoji = emoji;
      if (newImg) products[idx].imageUrl = newImg;
      saveState();
      renderSellerView();
      closeModal("editProductModal");
      showToast("อัปเดตราคา/รูปแล้ว!");
    }
    function openModal(id) {
      if (id === "cartModal") renderCartModal();
      if (id === "buyerTrackModal") renderBuyerTrack();
      document.getElementById(id).classList.remove("hidden");
    }
    function closeModal(id) {
      document.getElementById(id).classList.add("hidden");
    }
    function closeOnBackdrop(e, id) {
      if (e.target.id === id) closeModal(id);
    }

    if (currentUser) {
      loadUserCart();
      applySessionView();
    }
  </script>
</body>
</html>
