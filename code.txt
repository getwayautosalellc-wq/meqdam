<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GETWAY AUTO SERVICE</title>
<style>
  body { font-family: Arial, sans-serif; background: #eef2f6; margin: 0; padding: 20px; }
  .box { max-width: 650px; margin: 0 auto 20px; background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
  h2 { background: #1f4e78; color: #fff; padding: 12px; margin: -20px -20px 15px; border-radius: 8px 8px 0 0; text-align: center; font-size: 18px; }
  label { display: block; font-weight: bold; margin: 12px 0 5px; font-size: 14px; }
  input, select { width: 100%; padding: 10px; border: 1px solid #999; border-radius: 5px; box-sizing: border-box; font-size: 15px; }
  .rules { background: #fff8e1; border: 1px solid #ffd54f; padding: 12px; font-size: 13px; margin: 15px 0; border-radius: 5px; line-height: 1.6; }
  canvas { border: 2px solid #1f4e78; background: #ffffff; width: 100%; height: 150px; touch-action: none; display: block; cursor: crosshair; }
  button { width: 100%; padding: 14px; background: #1f4e78; color: #fff; border: none; border-radius: 5px; font-size: 16px; font-weight: bold; margin-top: 12px; cursor: pointer; }
  .btn-clear { background: #555; padding: 8px; font-size: 13px; margin-top: 6px; width: auto; }
  .calc { background: #e3f2fd; padding: 12px; border-radius: 5px; margin-top: 12px; font-weight: bold; color: #0d47a1; font-size: 14px; }
</style>
</head>
<body>

<div class="box">
  <h2>GETWAY AUTO CAR SERVICE & TIRE LLC<br><small style="font-size:12px;">1541 Walcutt Rd, Columbus, OH 43228 | 614-742-7037</small></h2>
  <button type="button" onclick="toggleLang()" style="background:#00897b; margin-top:0;">Switch Language / تغيير اللغة (عربي - EN)</button>
</div>

<div class="box">
  <h2 id="t_title">Customer Check-In & Authorization / تسجيل وموافقة</h2>
  
  <label id="l_type">Service Type / نوع المعاملة:</label>
  <select id="s_type" onchange="calc()">
    <option value="Check-In">1. Vehicle Check-In / تسجيل دخول سيارة</option>
    <option value="Repair Approval">2. Repair Approval / موافقة على تصليح</option>
    <option value="Parts Deposit (50%)">3. Parts Order 50% Deposit / طلب قطعة ديبوزت 50%</option>
  </select>

  <label id="l_name">Customer Name / اسم الكاستمر *</label>
  <input type="text" id="c_name">

  <label id="l_phone">Phone Number / رقم الهاتف *</label>
  <input type="tel" id="c_phone">

  <label id="l_car">Vehicle & VIN / نوع السيارة ورقم الشاصي *</label>
  <input type="text" id="c_car">

  <label id="l_amt">Amount Before Tax ($) / المبلغ قبل الضريبة:</label>
  <input type="number" id="c_amt" value="0" oninput="calc()">

  <label id="l_pay">Payment Method / طريقة الدفع:</label>
  <select id="c_pay" onchange="calc()">
    <option value="Cash">Cash ($0 Fee) / كاش بدون عمولة</option>
    <option value="Card/Zelle">Card / Zelle / Check (+4% Fee) / بطاقة أو تحويل (+4%)</option>
  </select>

  <div class="calc" id="calc_out">Tax (8%): $0.00 | Fee (4%): $0.00 | Final Total: $0.00 | 50% Deposit: $0.00</div>

  <div class="rules">
    <strong>Shop Policies / قوانين الورشة:</strong><br>
    • Diagnostic / Teardown: <b>$150/hr</b> + 8% Tax.<br>
    • Payment: <b>Cash = $0 fee</b>. <b>4% fee</b> on ALL non-cash payments.<br>
    • Parts Order: <b>50% min deposit</b>; bring car within <b>3 business days</b> (20% restocking fee).<br>
    • Storage: <b>$60/day</b> after <b>1 business day</b>. Warranty: <b>30 days</b> labor.
  </div>

  <label><input type="checkbox" id="c_agree" style="width:auto;"> <span id="l_agree">I agree to all terms above / أوافق على جميع الشروط أعلاه *</span></label>

  <label id="l_sig">Customer Signature / توقيع الكاستمر بالماوس أو الإصبع هنا *</label>
  <canvas id="sigPad" width="600" height="150"></canvas>
  <button type="button" class="btn-clear" onclick="clearPad()">Clear Signature / مسح التوقيع</button>

  <button type="button" onclick="saveAndPrint()" style="background:#2e7d32;">Submit, Email & Print / إرسال وطباعة الإيصال</button>
</div>

<div class="box" id="receiptBox" style="display:none; border:2px solid #000;">
  <h2>RECEIPT / إيصال رسمي</h2>
  <div id="receiptContent"></div>
  <img id="receiptSig" style="max-width:100%; border:1px solid #ccc; margin-top:10px;">
  <button type="button" onclick="window.print()">Print / طباعة PDF</button>
</div>

<script>
var canvas = document.getElementById('sigPad');
var ctx = canvas.getContext('2d');
var isDrawing = false;
var hasSigned = false;
var ar = false;

ctx.lineWidth = 3;
ctx.lineCap = 'round';
ctx.strokeStyle = '#000000';

function getXY(e) {
  var rect = canvas.getBoundingClientRect();
  var cx = e.clientX;
  var cy = e.clientY;
  if (e.touches && e.touches.length > 0) {
    cx = e.touches[0].clientX;
    cy = e.touches[0].clientY;
  }
  return {
    x: (cx - rect.left) * (canvas.width / rect.width),
    y: (cy - rect.top) * (canvas.height / rect.height)
  };
}

function startSign(e) {
  if (e.cancelable) e.preventDefault();
  isDrawing = true;
  hasSigned = true;
  var p = getXY(e);
  ctx.beginPath();
  ctx.moveTo(p.x, p.y);
  ctx.lineTo(p.x + 0.1, p.y + 0.1);
  ctx.stroke();
}

function moveSign(e) {
  if (!isDrawing) return;
  if (e.cancelable) e.preventDefault();
  var p = getXY(e);
  ctx.lineTo(p.x, p.y);
  ctx.stroke();
}

function endSign() {
  isDrawing = false;
}

canvas.addEventListener('mousedown', startSign);
canvas.addEventListener('mousemove', moveSign);
window.addEventListener('mouseup', endSign);

canvas.addEventListener('touchstart', startSign, { passive: false });
canvas.addEventListener('touchmove', moveSign, { passive: false });
window.addEventListener('touchend', endSign);

function clearPad() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  hasSigned = false;
}

function calc() {
  var amt = parseFloat(document.getElementById('c_amt').value) || 0;
  var tax = amt * 0.08;
  var withTax = amt + tax;
  var isCard = document.getElementById('c_pay').value !== 'Cash';
  var fee = isCard ? (withTax * 0.04) : 0;
  var finalTotal = withTax + fee;
  var dep50 = withTax * 0.50;
  document.getElementById('calc_out').innerHTML =
    'Tax (8%): $' + tax.toFixed(2) + ' | Fee (4%): $' + fee.toFixed(2) +
    '<br>Final Total: $' + finalTotal.toFixed(2) + ' | 50% Deposit: $' + dep50.toFixed(2);
}

function toggleLang() {
  ar = !ar;
  document.body.dir = ar ? 'rtl' : 'ltr';
  document.getElementById('l_name').innerText = ar ? 'اسم الكاستمر *' : 'Customer Name *';
  document.getElementById('l_phone').innerText = ar ? 'رقم الهاتف *' : 'Phone Number *';
  document.getElementById('l_car').innerText = ar ? 'نوع السيارة ورقم الشاصي *' : 'Vehicle & VIN *';
  document.getElementById('l_amt').innerText = ar ? 'المبلغ قبل الضريبة ($)' : 'Amount Before Tax ($)';
  document.getElementById('l_pay').innerText = ar ? 'طريقة الدفع' : 'Payment Method';
  document.getElementById('l_sig').innerText = ar ? 'توقيع الكاستمر هنا *' : 'Customer Signature *';
}

function saveAndPrint() {
  var name = document.getElementById('c_name').value;
  var phone = document.getElementById('c_phone').value;
  var car = document.getElementById('c_car').value;
  var agree = document.getElementById('c_agree').checked;

  if (!name || !phone || !car) { alert('Please fill Name, Phone, and Car / يرجى ملء الاسم والهاتف والسيارة'); return; }
  if (!agree) { alert('Please check Agree / يرجى وضع علامة الموافقة'); return; }
  if (!hasSigned) { alert('Please Sign / يرجى التوقيع في المربع'); return; }

  var type = document.getElementById('s_type').value;
  var calcText = document.getElementById('calc_out').innerText;
  var sigImg = canvas.toDataURL();
  var dateStr = new Date().toLocaleString();

  var summary = 'Date: ' + dateStr + '\nType: ' + type + '\nName: ' + name + '\nPhone: ' + phone + '\nCar: ' + car + '\n' + calcText;

  document.getElementById('receiptContent').innerHTML = summary.replace(/\n/g, '<br>');
  document.getElementById('receiptSig').src = sigImg;
  document.getElementById('receiptBox').style.display = 'block';

  fetch('https://formsubmit.co', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ _subject: type + ' - ' + name, message: summary })
  }).catch(function(){});

  alert('Saved! Scroll down to print / تم الحفظ! انزل للأسفل للطباعة');
}
</script>
</body>
</html>
