# index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TAMAXYY STORE</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:#0b0f14;
    color:white;
}

.header{
    text-align:center;
    padding:20px;
    background:linear-gradient(90deg,red,black);
    font-size:20px;
    font-weight:bold;
}

.container{
    max-width:900px;
    margin:auto;
    padding:20px;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:15px;
}

.card{
    background:#121826;
    padding:18px;
    border-radius:14px;
    cursor:pointer;
    transition:0.3s;
    border:1px solid rgba(255,255,255,0.05);
}

.card:hover{
    transform:scale(1.03);
    border-color:red;
}

.title{
    color:#ff3b5c;
    font-weight:bold;
}

.price{
    margin-top:10px;
    color:white;
}

/* MODAL */
.modal{
    display:none;
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.8);
    justify-content:center;
    align-items:center;
}

.modal-content{
    background:#151515;
    padding:20px;
    border-radius:12px;
    text-align:center;
    width:90%;
    max-width:300px;
    box-shadow:0 0 20px red;
}

.btn{
    display:block;
    margin:10px 0;
    padding:12px;
    border-radius:10px;
    text-decoration:none;
    color:white;
    background:red;
}

.close{
    background:gray;
}
</style>
</head>

<body>

<div class="header">
TAMAXYY STORE • PRICE LIST
</div>

<div class="container">

<div class="card" onclick="openBuy('DRIP GLOBAL','200')">
<div class="title">DRIP CLANT GLOBAL</div>
<div class="price">1 DAY - 200</div>
</div>

<div class="card" onclick="openBuy('HIKARI MOD','550')">
<div class="title">HIKARI MOD ROOT</div>
<div class="price">7 DAY - 550</div>
</div>

<div class="card" onclick="openBuy('PRIME HOOK','150')">
<div class="title">PRIME HOOK NON ROOT</div>
<div class="price">1 DAY - 150</div>
</div>

</div>

<!-- MODAL -->
<div class="modal" id="modal">
<div class="modal-content">

<h3 id="productName"></h3>
<p id="productPrice"></p>

<!-- CALL -->
<a class="btn" href="tel:9703809374">📞 CALL 9703809374</a>

<!-- WHATSAPP -->
<a class="btn" href="https://wa.me/9779703809374" target="_blank">💬 WHATSAPP</a>

<button class="btn close" onclick="closeBuy()">CLOSE</button>

</div>
</div>

<script>
function openBuy(name, price){
    document.getElementById("modal").style.display="flex";
    document.getElementById("productName").innerText=name;
    document.getElementById("productPrice").innerText="RS " + price;
}

function closeBuy(){
    document.getElementById("modal").style.display="none";
}
</script>

</body>
</html>
