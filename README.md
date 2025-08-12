# Dental-point
For dental 
<!doctype html>
<html lang="ar">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>مخزن المولار - قائمة مواد</title>
  <style>
    /* أبسط ستايل سريع */
    body{font-family: system-ui, "Segoe UI", Roboto, "Noto Kufi Arabic", Arial; direction: rtl; margin:0; background:#f5f7fb; color:#111}
    header{background:#0066a2; color:white; padding:18px 16px}
    .container{max-width:980px;margin:18px auto;padding:0 16px}
    .tabs{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
    .tab{background:#e6eef7;border-radius:8px;padding:8px 12px;cursor:pointer}
    .tab.active{background:#0066a2;color:white}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px;margin-top:12px}
    .card{background:white;border-radius:10px;padding:12px;box-shadow:0 1px 4px rgba(0,0,0,0.06)}
    .card h4{margin:0 0 6px 0}
    .price{font-weight:700;margin-top:8px}
    .controls{display:flex;gap:8px;align-items:center;margin-top:10px}
    input[type=number]{width:68px;padding:6px;border-radius:6px;border:1px solid #ddd}
    button{background:#0066a2;color:white;border:none;padding:8px 10px;border-radius:8px;cursor:pointer}
    .cartbar{position:fixed;left:16px;right:16px;bottom:16px;background:#fff;padding:10px;border-radius:12px;box-shadow:0 6px 20px rgba(0,0,0,0.12);display:flex;justify-content:space-between;align-items:center;gap:12px}
    .hidden{display:none}
    .order-list{max-height:260px;overflow:auto;margin-top:8px}
    .order-item{display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed #eee}
    footer{margin:40px 0 80px 0;color:#666;text-align:center}
    @media (max-width:480px){ .controls{flex-direction:column;align-items:flex-end} input[type=number]{width:100%} }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>مخزن المولار</h1>
      <div style="opacity:.9">قائمة مواد وأدوات - اضغط على الكمية ثم "أضف إلى الطلب"</div>
    </div>
  </header>

  <main class="container">
    <div class="tabs" id="tabs"></div>

    <div id="items" class="grid"></div>

    <div id="empty" style="text-align:center;color:#777;margin-top:18px" class="hidden">لا توجد عناصر في هذه الفئة</div>
  </main>

  <div id="cartbar" class="cartbar hidden">
    <div style="flex:1">
      <div><strong>سعر إجمالي:</strong> <span id="total">0</span> جنيه مصري</div>
      <div class="order-list" id="orderList"></div>
    </div>
    <div style="min-width:160px;text-align:center">
      <button id="sendOrder">إرسال الطلب</button>
      <div style="font-size:12px;margin-top:6px;color:#444">سيتم فتح بريد إلكتروني أو نسخ نص الطلب</div>
    </div>
  </div>

  <footer>
    ملف تجريبي - قابل للتعديل. إن احتجت إضافة صور أو فلاتر أخبرني.
  </footer>

<script>
/* بيانات مثال — عدلها حسب محتوىك */
const data = {
  "2ND":[
    {id: "mat-201", name:"حزمة مواد - 2ND (Composite kit)", price: 1500, desc:"مواد تركيبة أسنان 2ND"}
  ],
  "3RD":[
    {id: "mat-301", name:"حزمة مواد - 3RD (Endo kit)", price: 2100, desc:"مواد علاج جذور / أدوات صغيرة"},
    {id: "rub-01", name:"كيس مطاطي (rubber dam kit)", price: 120, desc:"مجموعة مطاط"}
  ],
  "4TH":[
    {id: "glv", name:"قفازات (100 قطعة)", price: 200, desc:"قفازات طبية حجم M"},
    {id: "bur1", name:"بور متعدد الاستخدام", price: 25, desc:"جهاز حفر - قطعة واحدة"}
  ],
  "5TH":[
    {id: "hand1", name:"ملاقط يدوي", price: 80, desc:"ملقط إكلينيكي"}
  ]
};

/* واجهة وديناميكية */
const tabsEl = document.getElementById('tabs');
const itemsEl = document.getElementById('items');
const emptyEl = document.getElementById('empty');
const cartbar = document.getElementById('cartbar');
const totalEl = document.getElementById('total');
const orderListEl = document.getElementById('orderList');
const sendOrderBtn = document.getElementById('sendOrder');

let activeCategory = Object.keys(data)[0];
let cart = {}; // {id: {item, qty}}

function renderTabs(){
  tabsEl.innerHTML = '';
  Object.keys(data).forEach(cat=>{
    const t = document.createElement('div');
    t.className = 'tab' + (cat===activeCategory? ' active':'');
    t.textContent = cat;
    t.onclick = ()=>{ activeCategory = cat; renderTabs(); renderItems(); };
    tabsEl.appendChild(t);
  });
}

function renderItems(){
  itemsEl.innerHTML = '';
  const list = data[activeCategory] || [];
  if(list.length===0){ emptyEl.classList.remove('hidden'); return; } else emptyEl.classList.add('hidden');

  list.forEach(it=>{
    const c = document.createElement('div'); c.className = 'card';
    c.innerHTML = `
      <h4>${it.name}</h4>
      <div style="color:#666">${it.desc||''}</div>
      <div class="price">${it.price} جنيه</div>
      <div class="controls">
        <input type="number" min="0" value="0" id="q-${it.id}" />
        <button data-id="${it.id}">أضف إلى الطلب</button>
      </div>
    `;
    itemsEl.appendChild(c);
    c.querySelector('button').onclick = ()=>{
      const q = parseInt(document.getElementById('q-'+it.id).value||0);
      if(q>0){ addToCart(it,q); document.getElementById('q-'+it.id).value = 0; }
      else alert('اضبط الكمية قبل الإضافة');
    };
  });
}

function addToCart(item, qty){
  if(cart[item.id]) cart[item.id].qty += qty;
  else cart[item.id] = {item: item, qty: qty};
  updateCartUI();
}

function updateCartUI(){
  const keys = Object.keys(cart);
  if(keys.length===0){ cartbar.classList.add('hidden'); return; } else cartbar.classList.remove('hidden');

  orderListEl.innerHTML = '';
  let total = 0;
  keys.forEach(k=>{
    const o = cart[k];
    const div = document.createElement('div'); div.className='order-item';
    div.innerHTML = `<div>${o.item.name} × ${o.qty}</div><div>${o.item.price*o.qty} جنيه</div>`;
    orderListEl.appendChild(div);
    total += o.item.price*o.qty;
  });
  totalEl.textContent = total;
}

/* إرسال الطلب: نفتح mailto مع نص الطلب (المستخدم يمكن ينسخ النص) */
sendOrderBtn.onclick = ()=>{
  const keys = Object.keys(cart);
  if(keys.length===0){ alert('لا يوجد عناصر في الطلب'); return; }
  let body = 'طلب مواد من مخزن المولار%0A%0A';
  let total = 0;
  keys.forEach(k=>{
    const o = cart[k];
    body += `${o.item.name} x ${o.qty} = ${o.item.price*o.qty} جنيه%0A`;
    total += o.item.price*o.qty;
  });
  body += `%0Aالإجمالي: ${total} جنيه%0A`;
  body += '%0Aالاسم:%0Aالهاتف:%0Aالعنوان:%0A';
  // تعديل البريد المستلم هنا
  const to = 'example@example.com'; // غيّره إلى بريدك
  const subject = encodeURIComponent('طلب مواد - المولار');
  window.location.href = `mailto:${to}?subject=${subject}&body=${body}`;
}

/* بدء */
renderTabs();
renderItems();
</script>
</body>
</html>