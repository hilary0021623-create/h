
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>紅棗桂圓茶登記</title>
<style>
:root{--bg:#fff;--ink:#2b1a14;--red:#8e2a22;--line:#c9b3a8;color-scheme:light}
@media (prefers-color-scheme:dark){:root{--bg:#1d1411;--ink:#f3e7df;--red:#c4574a;--line:#6b5148;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--ink);font:18px/1.6 system-ui,"Noto Sans TC",sans-serif}
main{max-width:26rem;margin:auto;padding:24px}
h1{font-family:"Noto Serif TC",serif;color:var(--red);border-bottom:4px double var(--red)}
label{display:block;margin-top:16px}
input,button{box-sizing:border-box;width:100%;font:inherit;padding:10px;border:1px solid var(--line);border-radius:6px;background:var(--bg);color:var(--ink)}
button{margin-top:20px;background:var(--red);color:#fff;border:0}
#no{font-size:3rem;color:var(--red);margin:0}
</style>
</head>
<body>
<main>
<h1>紅棗桂圓茶</h1>
<p>一包 30 元。登記後請等開單，繳費完成再取貨。</p>
<form id="f">
<label>姓名<input name="name" required maxlength="20"></label>
<label>電話<input name="phone" type="tel" required pattern="[0-9\-]{8,15}"></label>
<label>數量（包）<input name="qty" type="number" min="1" max="50" value="1" required></label>
<label>取貨日期<input name="date" type="date" required></label>
<p>合計 <b id="sum">30</b> 元</p>
<p><small>姓名與電話只用於本次訂茶聯絡。</small></p>
<button>送出登記</button>
<p id="msg" role="alert"></p>
</form>
<section id="done" hidden>
<p>登記完成，您的取貨號碼</p>
<p id="no"></p>
<p id="info"></p>
<p>請截圖保存。下一步：開單、繳費、取貨。</p>
</section>
</main>
<script>
const API = 'https://script.google.com/macros/s/AKfycbwAF1nSIjE_JDVOc9R59YWjBug3de-8MCv_K7AXGxQHR6vhS-ZqdCTKRSLaH3D8aYRv6w/exec';
const today = new Date().toLocaleDateString('sv-SE', {timeZone:'Asia/Taipei'});
f.date.value = f.date.min = today;
f.qty.oninput = () => sum.textContent = (Number(f.qty.value) || 0) * 30;
f.onsubmit = async e => {
  e.preventDefault();
  const b = f.querySelector('button');
  b.disabled = true; msg.textContent = '送出中…';
  try {
    const r = await (await fetch(API, {method:'POST', body:new URLSearchParams(new FormData(f))})).json();
    if (!r.ok) throw new Error();
    no.textContent = r.no;
    info.textContent = `${f.date.value} 取貨，${f.qty.value} 包，${f.qty.value * 30} 元`;
    f.hidden = true; done.hidden = false;
  } catch {
    msg.textContent = '沒有收到完成回覆。請先向工作人員確認是否已登記，再重新送出。';
    b.disabled = false;
  }
};
</script>
</body>
</html>
