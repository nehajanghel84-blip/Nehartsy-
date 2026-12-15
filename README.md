# Nehartsy-
My handmade paintings 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Painted With Love</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
  body{background:#FFFFFF;padding:20px;padding-bottom:120px}
  .top{text-align:center;font-size:11px;letter-spacing:3px;color:#C00000;margin-top:10px;font-weight:bold}
  h1{text-align:center;font-size:34px;color:#000;margin:8px 0 5px}
  p.sub{text-align:center;color:#555;font-size:14px;margin-bottom:20px}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
  .card{background:#fff;border:1px solid #E5E5E5;border-radius:18px;overflow:hidden;box-shadow:0 4px 12px rgba(0,0,0,0.06)}
  .card img{width:100%;height:170px;object-fit:cover}
  .card-body{padding:12px}
  .card-body h3{font-size:15px;color:#000}
  .card-body p{font-size:13px;color:#888;margin:4px 0 10px}
  .row{display:flex;justify-content:space-between;align-items:center}
  .price{font-weight:bold;color:#C00000}
  .btns{display:flex;align-items:center;gap:8px}
  .btns button{width:28px;height:28px;border-radius:50%;border:1px solid #ddd;background:#fff;font-size:18px;cursor:pointer}
  .btns button.add{background:#C00000;color:#fff;border:none}
  .footer{position:fixed;bottom:0;left:0;right:0;background:#000;padding:16px}
  .total{display:flex;justify-content:space-between;margin-bottom:10px;font-size:14px;color:#fff}
  .total b{font-size:18px;color:#fff}
  .whatsapp{width:100%;background:#C00000;color:white;border:none;padding:15px;border-radius:30px;font-size:16px;font-weight:bold;cursor:pointer}
</style>
</head>
<body>
<div class="top">HANDMADE IN INDIA</div>
<h1>Painted With Love</h1>
<p class="sub">Pick your favourites. We'll make them just for you.</p>
<div class="grid" id="products"></div>
<div class="footer">
  <div class="total"><span id="count">No gifts selected yet</span><b id="total">₹0</b></div>
  <button class="whatsapp" onclick="order()">Order on WhatsApp</button>
</div>
<script>
const products = [
  {name:"Faceless Couple in Red", price:8000, img:"p1.jpg"},
  {name:"The Remarried Empress", price:18000, img:"p2.jpg"},
  {name:"The Ethereal", price:19000, img:"p3.jpg"},
  {name:"Royal Dance", price:15000, img:"p4.jpg"},
  {name:"Dar E Nijat", price:8000, img:"p5.jpg"},
  {name:"Formula 1 - Chasing The Impossible", price:12000, img:"p6.jpg"},
];
let cart = {};
function render(){
  document.getElementById('products').innerHTML = products.map((p,i)=>`
    <div class="card"><img src="${p.img}"><div class="card-body"><h3>${p.name}</h3><p>Handmade • Canvas</p><div class="row"><span class="price">₹${p.price.toLocaleString('en-IN')}</span><div class="btns">${cart[i] ? `<button onclick="change(${i},-1)">-</button><span>${cart[i]}</span>` : ''}<button class="add" onclick="change(${i},1)">+</button></div></div></div></div>`).join('');
  let total=0, count=0; for(let i in cart){ total+=cart[i]*products[i].price; count+=cart[i]; }
  document.getElementById('total').innerText = '₹'+total.toLocaleString('en-IN');
  document.getElementById('count').innerText = count===0 ? 'No gifts selected yet' : count+' items selected';
}
function change(i,d){ cart[i]=(cart[i]||0)+d; if(cart[i]<=0) delete cart[i]; render(); }
function order(){
  let msg = "Hi! I want to order:%0A"; for(let i in cart){ msg += `- ${products[i].name} x ${cart[i]} = ₹${products[i].price*cart[i]}%0A`; }
  let total=0; for(let i in cart) total+=cart[i]*products[i].price; msg += `Total: ₹${total}`;
  window.open(`https://wa.me/917999336019?text=${msg}`, '_blank');
}
render();
</script>
</body>
</html>
