<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>فلزبان | محاسبات فلزات</title>
<style>
body{font-family:Tahoma,Arial;background:#101827;color:white;margin:0;padding:20px}
main{max-width:650px;margin:auto}
header{background:#1d3557;padding:22px;border-radius:14px;text-align:center}
section{background:#1e293b;padding:18px;border-radius:14px;margin-top:18px}
input,select,button{box-sizing:border-box;width:100%;padding:13px;margin:7px 0;border-radius:8px;border:0;font-size:16px}
button{background:#16a085;color:white;font-weight:bold}
.result{color:#65e6bd;font-size:20px}
</style>
</head>
<body>
<main>
<header>
<h1>فلزبان</h1>
<p>دستیار هوشمند محاسبات و اطلاعات فلزات</p>
</header>
<section>
<h2>محاسبه وزن قطعه مکعبی</h2>
<input id="a" type="number" placeholder="طول (میلی‌متر)">
<input id="b" type="number" placeholder="عرض (میلی‌متر)">
<input id="c" type="number" placeholder="ضخامت (میلی‌متر)">
<select id="metal">
<option value="7850">آهن و فولاد</option>
<option value="8000">استیل</option>
<option value="2700">آلومینیوم</option>
<option value="8900">مس</option>
<option value="7140">روی</option>
</select>
<button onclick="calc()">محاسبه وزن</button>
<p class="result" id="result">وزن قطعه اینجا نمایش داده می‌شود.</p>
</section>
<section>
<h2>قیمت فلزات</h2>
<p>قیمت‌ها باید به‌صورت روزانه به‌روزرسانی شوند. این بخش هنوز به منبع قیمت زنده متصل نیست.</p>
</section>
<section>
<h2>درباره فلزبان</h2>
<p>فلزبان برای محاسبات، شناخت و مدیریت اطلاعات فلزات طراحی شده است.</p>
</section>
</main>
<script>
function calc(){
let a=Number(document.getElementById('a').value);
let b=Number(document.getElementById('b').value);
let c=Number(document.getElementById('c').value);
let d=Number(document.getElementById('metal').value);
if(!a||!b||!c){alert('لطفاً هر سه اندازه را وارد کنید');return;}
let w=a*b*c*d/1000000;
document.getElementById('result').innerText='وزن تقریبی: '+w.toFixed(3)+' کیلوگرم';
}
</script>
</body>
</html>