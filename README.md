# A
We provide original product only 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Shopen — India ka Apna Store</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;1,400&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
:root{
  --pk:#2874f0;--pk-dark:#1a5dc8;--pk-light:#e8f0fe;
  --orange:#ff6161;--orange2:#fb641b;
  --yellow:#ffe500;--green:#26a541;--red:#ff6161;
  --bg:#f1f3f6;--white:#fff;--text:#212121;--muted:#878787;
  --border:#e0e0e0;--shadow:0 2px 8px rgba(0,0,0,.12);
  --font:'Plus Jakarta Sans',sans-serif;
}
html{scroll-behavior:smooth;}
body{font-family:var(--font);background:var(--bg);color:var(--text);min-height:100vh;font-size:14px;}

/* ══ TOPBAR ══ */
.topbar{background:#172337;color:#ccc;font-size:.72rem;padding:.3rem 1.5rem;display:flex;justify-content:flex-end;gap:1.5rem;}
.topbar a{color:#ccc;text-decoration:none;}.topbar a:hover{color:#fff;}

/* ══ NAVBAR ══ */
nav{background:var(--pk);padding:0 1.5rem;height:56px;display:flex;align-items:center;gap:1rem;position:sticky;top:0;z-index:500;box-shadow:0 1px 8px rgba(0,0,0,.2);}
.nav-logo{display:flex;flex-direction:column;align-items:flex-start;text-decoration:none;flex-shrink:0;}
.nav-logo-text{font-size:1.3rem;font-weight:800;color:#fff;letter-spacing:-.02em;line-height:1;}
.nav-logo-sub{font-size:.6rem;color:var(--yellow);font-style:italic;letter-spacing:.02em;}

/* Search */
.nav-search{flex:1;max-width:580px;display:flex;border-radius:3px;overflow:hidden;height:36px;}
.nav-search input{flex:1;padding:0 1rem;border:none;outline:none;font-size:.88rem;font-family:var(--font);}
.nav-search button{width:48px;background:var(--yellow);border:none;cursor:pointer;font-size:1rem;display:flex;align-items:center;justify-content:center;transition:background .2s;}
.nav-search button:hover{background:#f0d800;}

/* Nav right */
.nav-right{display:flex;align-items:center;gap:.25rem;margin-left:auto;}
.nav-item{color:#fff;text-decoration:none;padding:.4rem .7rem;border-radius:3px;font-size:.82rem;font-weight:600;cursor:pointer;white-space:nowrap;transition:background .15s;border:none;background:transparent;display:flex;align-items:center;gap:.3rem;}
.nav-item:hover{background:rgba(255,255,255,.15);}
.nav-item-icon{font-size:.95rem;}
.cart-wrap{position:relative;}
.cart-badge{position:absolute;top:-4px;right:-2px;background:var(--orange);color:#fff;font-size:.55rem;font-weight:800;border-radius:50%;width:16px;height:16px;display:flex;align-items:center;justify-content:center;}
.nav-login{background:var(--white);color:var(--pk);padding:.35rem 1rem;border-radius:3px;font-weight:700;font-size:.82rem;cursor:pointer;border:none;transition:opacity .2s;}
.nav-login:hover{opacity:.9;}

/* ══ NAV2 ══ */
.nav2{background:var(--white);border-bottom:1px solid var(--border);display:flex;align-items:center;overflow-x:auto;scrollbar-width:none;box-shadow:0 1px 4px rgba(0,0,0,.06);}
.nav2::-webkit-scrollbar{display:none;}
.nav2-link{padding:.7rem 1.1rem;font-size:.8rem;font-weight:600;color:var(--text);text-decoration:none;white-space:nowrap;border-bottom:2px solid transparent;transition:all .15s;display:flex;align-items:center;gap:.3rem;}
.nav2-link:hover,.nav2-link.active{color:var(--pk);border-bottom-color:var(--pk);}

/* ══ LAYOUT ══ */
.page-wrap{max-width:1300px;margin:0 auto;padding:0 1rem;}

/* ══ HERO SLIDER ══ */
.hero-section{display:grid;grid-template-columns:200px 1fr 200px;gap:.5rem;margin:1rem 0 .5rem;}
.side-menu{background:var(--white);border-radius:3px;box-shadow:var(--shadow);overflow:hidden;}
.side-menu-item{padding:.65rem 1rem;font-size:.78rem;font-weight:500;cursor:pointer;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #f5f5f5;transition:background .15s;}
.side-menu-item:hover{background:var(--pk-light);color:var(--pk);}
.side-menu-item .arr{color:var(--muted);font-size:.7rem;}
.slider{position:relative;border-radius:3px;overflow:hidden;background:var(--white);box-shadow:var(--shadow);}
.slide{display:none;width:100%;height:280px;align-items:center;justify-content:space-between;padding:2rem 3rem;position:relative;overflow:hidden;}
.slide.active{display:flex;}
.slide-text{z-index:1;}
.slide-badge{display:inline-block;background:var(--orange);color:#fff;font-size:.65rem;font-weight:700;padding:.2rem .6rem;border-radius:2px;margin-bottom:.75rem;letter-spacing:.05em;text-transform:uppercase;}
.slide h1{font-size:2rem;font-weight:800;line-height:1.15;color:#fff;margin-bottom:.5rem;}
.slide p{font-size:.85rem;color:rgba(255,255,255,.8);margin-bottom:1.25rem;max-width:300px;}
.slide-btn{background:var(--white);color:var(--pk);padding:.5rem 1.4rem;border-radius:3px;font-weight:700;font-size:.82rem;border:none;cursor:pointer;transition:all .2s;}
.slide-btn:hover{background:var(--yellow);color:#000;}
.slide-img{font-size:7rem;opacity:.9;z-index:1;}
.slide-dots{position:absolute;bottom:.75rem;left:50%;transform:translateX(-50%);display:flex;gap:.4rem;}
.slide-dot{width:8px;height:8px;border-radius:50%;background:rgba(255,255,255,.4);cursor:pointer;transition:all .2s;}
.slide-dot.active{background:#fff;width:20px;border-radius:4px;}
.slide-arr{position:absolute;top:50%;transform:translateY(-50%);background:rgba(255,255,255,.3);border:none;color:#fff;width:32px;height:32px;border-radius:50%;cursor:pointer;font-size:.9rem;display:flex;align-items:center;justify-content:center;transition:background .2s;z-index:2;}
.slide-arr:hover{background:rgba(255,255,255,.5);}
.slide-arr.prev{left:.75rem;}.slide-arr.next{right:.75rem;}
.s1{background:linear-gradient(135deg,#0f3460,#16213e);}
.s2{background:linear-gradient(135deg,#7b2d8b,#c2185b);}
.s3{background:linear-gradient(135deg,#1b5e20,#388e3c);}
.s4{background:linear-gradient(135deg,#e65100,#bf360c);}
.side-ads{display:flex;flex-direction:column;gap:.5rem;}
.side-ad{border-radius:3px;overflow:hidden;flex:1;display:flex;align-items:center;justify-content:center;font-size:3rem;cursor:pointer;transition:opacity .2s;}
.side-ad:hover{opacity:.85;}
.sa1{background:linear-gradient(135deg,#ff9a9e,#fecfef);}.sa2{background:linear-gradient(135deg,#a1c4fd,#c2e9fb);}

/* ══ DEAL CARDS ══ */
.deal-strip{display:grid;grid-template-columns:repeat(4,1fr);gap:.5rem;margin:.5rem 0;}
.deal-card{background:var(--white);border-radius:3px;padding:1.25rem 1rem;text-align:center;cursor:pointer;box-shadow:var(--shadow);transition:box-shadow .2s;border-bottom:3px solid transparent;overflow:hidden;position:relative;}
.deal-card:hover{box-shadow:0 4px 18px rgba(0,0,0,.15);}
.dc1{border-bottom-color:#ff9f43;}.dc2{border-bottom-color:#ee5a24;}.dc3{border-bottom-color:#0652dd;}.dc4{border-bottom-color:#6c5ce7;}
.deal-card h3{font-size:.9rem;font-weight:800;margin-bottom:.2rem;}
.deal-card .sub{font-size:.72rem;color:var(--muted);margin-bottom:.75rem;}
.deal-icons{display:flex;justify-content:center;gap:.3rem;font-size:1.6rem;margin-bottom:.5rem;}
.deal-cta{font-size:.72rem;font-weight:700;color:var(--pk);display:flex;align-items:center;justify-content:center;gap:.2rem;}

/* ══ SECTION ══ */
.section{background:var(--white);border-radius:3px;box-shadow:var(--shadow);margin:.5rem 0;padding:1.25rem;}
.sec-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:1rem;padding-bottom:.75rem;border-bottom:1px solid var(--border);}
.sec-title{font-size:1.1rem;font-weight:800;color:var(--text);}
.sec-title small{display:block;font-size:.72rem;color:var(--muted);font-weight:400;margin-top:.1rem;}
.see-all-btn{background:var(--white);border:1.5px solid var(--pk);color:var(--pk);padding:.35rem 1rem;border-radius:3px;font-size:.75rem;font-weight:700;cursor:pointer;transition:all .2s;}
.see-all-btn:hover{background:var(--pk);color:#fff;}

/* ══ PRODUCT ROWS ══ */
.prod-row{display:flex;gap:0;overflow-x:auto;scrollbar-width:none;margin:0 -1.25rem;padding:0 1.25rem;}
.prod-row::-webkit-scrollbar{display:none;}
.prod-card{flex-shrink:0;width:180px;padding:1rem .75rem;cursor:pointer;transition:box-shadow .2s;text-align:center;border-right:1px solid var(--border);position:relative;}
.prod-card:hover{box-shadow:0 4px 20px rgba(0,0,0,.15);z-index:1;}
.prod-card:last-child{border-right:none;}
.pc-img{width:100%;aspect-ratio:1;object-fit:cover;display:flex;align-items:center;justify-content:center;font-size:3.5rem;background:#f9f9f9;border-radius:4px;margin-bottom:.6rem;}
.pc-name{font-size:.78rem;font-weight:500;color:var(--text);margin-bottom:.2rem;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;line-height:1.35;min-height:2em;}
.pc-off{font-size:.72rem;color:var(--green);font-weight:700;}
.pc-price{font-size:.9rem;font-weight:800;color:var(--text);}
.pc-orig{font-size:.7rem;color:var(--muted);text-decoration:line-through;}
.pc-rating{display:inline-flex;align-items:center;gap:.2rem;background:var(--green);color:#fff;font-size:.6rem;font-weight:700;padding:.1rem .3rem;border-radius:2px;margin-bottom:.25rem;}
.wish-btn{position:absolute;top:.5rem;right:.5rem;background:rgba(255,255,255,.9);border:1px solid #eee;border-radius:50%;width:24px;height:24px;font-size:.7rem;cursor:pointer;display:flex;align-items:center;justify-content:center;opacity:0;transition:opacity .2s;}
.prod-card:hover .wish-btn{opacity:1;}
.flash-badge{position:absolute;top:.5rem;left:.5rem;background:var(--orange);color:#fff;font-size:.55rem;font-weight:700;padding:.15rem .35rem;border-radius:2px;}

/* ══ GRID PRODUCTS ══ */
.prod-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(175px,1fr));gap:0;border:1px solid var(--border);}
.grid-card{padding:1.25rem .75rem;cursor:pointer;text-align:center;border-right:1px solid var(--border);border-bottom:1px solid var(--border);position:relative;background:#fff;transition:box-shadow .2s;}
.grid-card:hover{box-shadow:0 4px 20px rgba(0,0,0,.15);z-index:2;}

/* ══ FLASH SALE ══ */
.flash-header{display:flex;align-items:center;gap:1rem;flex-wrap:wrap;}
.flash-title{font-size:1.1rem;font-weight:800;color:#ff6161;display:flex;align-items:center;gap:.4rem;}
.countdown{display:flex;gap:.3rem;align-items:center;}
.cblock{background:#212121;color:#fff;font-size:.75rem;font-weight:700;padding:.2rem .45rem;border-radius:3px;min-width:28px;text-align:center;font-variant-numeric:tabular-nums;}
.csep{font-weight:800;color:#212121;}

/* ══ CATEGORY CARDS ══ */
.cat-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(110px,1fr));gap:1rem;}
.cat-card{text-align:center;cursor:pointer;padding:.75rem .5rem;border-radius:4px;transition:background .15s;text-decoration:none;color:var(--text);}
.cat-card:hover{background:var(--pk-light);}
.cat-emoji{font-size:2.2rem;margin-bottom:.4rem;display:block;}
.cat-label{font-size:.72rem;font-weight:600;line-height:1.3;}

/* ══ PRODUCT DETAIL MODAL ══ */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:900;display:none;align-items:center;justify-content:center;padding:1rem;}
.modal-overlay.open{display:flex;}
.modal{background:#fff;border-radius:4px;max-width:900px;width:100%;max-height:92vh;overflow-y:auto;display:grid;grid-template-columns:1fr 1fr;box-shadow:0 8px 60px rgba(0,0,0,.3);}
.modal-left{padding:2rem;display:flex;flex-direction:column;align-items:center;border-right:1px solid var(--border);}
.modal-img{font-size:8rem;margin-bottom:1.5rem;}
.modal-thumbs{display:flex;gap:.5rem;}
.thumb{width:48px;height:48px;border:2px solid var(--border);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:1.4rem;cursor:pointer;transition:border-color .2s;}
.thumb:hover,.thumb.active{border-color:var(--pk);}
.modal-right{padding:2rem;}
.modal-brand{font-size:.72rem;color:var(--pk);font-weight:700;text-transform:uppercase;letter-spacing:.08em;}
.modal-name{font-size:1.1rem;font-weight:700;margin:.3rem 0 .5rem;line-height:1.4;}
.modal-rating{display:flex;align-items:center;gap:.5rem;margin-bottom.75rem;}
.modal-stars{background:var(--green);color:#fff;font-size:.72rem;font-weight:700;padding:.2rem .4rem;border-radius:2px;display:inline-flex;gap:.2rem;}
.modal-rcount{font-size:.78rem;color:var(--pk);}
.modal-divider{border:none;border-top:1px solid var(--border);margin:.75rem 0;}
.modal-price{display:flex;align-items:baseline;gap:.75rem;flex-wrap:wrap;}
.mp-now{font-size:1.6rem;font-weight:800;}
.mp-off{font-size:.85rem;color:var(--green);font-weight:700;}
.mp-orig{font-size:.88rem;color:var(--muted);text-decoration:line-through;}
.modal-offers{background:#f9f9f9;border-radius:3px;padding:.75rem;margin:.75rem 0;}
.modal-offers h4{font-size:.75rem;font-weight:700;margin-bottom:.4rem;}
.offer-item{font-size:.72rem;color:var(--text);display:flex;gap:.4rem;margin:.25rem 0;align-items:flex-start;}
.offer-item::before{content:"✦";color:var(--pk);flex-shrink:0;}
.modal-qty{display:flex;align-items:center;gap:.75rem;margin:.75rem 0;}
.modal-qty label{font-size:.78rem;font-weight:700;}
.qty-ctrl{display:flex;align-items:center;gap:0;border:1px solid var(--border);border-radius:3px;overflow:hidden;}
.qty-ctrl button{width:32px;height:32px;border:none;background:#f5f5f5;cursor:pointer;font-size:1rem;font-weight:700;transition:background .15s;}
.qty-ctrl button:hover{background:var(--pk-light);}
.qty-ctrl span{padding:0 .75rem;font-size:.88rem;font-weight:700;min-width:36px;text-align:center;}
.modal-actions{display:flex;gap:.75rem;margin-top:1rem;}
.btn-cart{flex:1;padding:.75rem;background:var(--orange2);color:#fff;border:none;border-radius:3px;font-weight:800;font-size:.88rem;cursor:pointer;transition:background .2s;display:flex;align-items:center;justify-content:center;gap:.4rem;}
.btn-cart:hover{background:#e5591a;}
.btn-buy{flex:1;padding:.75rem;background:var(--yellow);color:#000;border:none;border-radius:3px;font-weight:800;font-size:.88rem;cursor:pointer;transition:background .2s;}
.btn-buy:hover{background:#f0d800;}
.modal-close{position:absolute;top:1rem;right:1rem;background:none;border:none;font-size:1.4rem;cursor:pointer;color:var(--muted);z-index:1;}
.modal-spec{margin-top:.75rem;}
.modal-spec h4{font-size:.75rem;font-weight:700;margin-bottom:.4rem;}
.spec-row{display:flex;font-size:.75rem;padding:.3rem 0;border-bottom:1px solid #f5f5f5;}
.spec-key{width:120px;color:var(--muted);flex-shrink:0;}
.spec-val{color:var(--text);font-weight:500;}

/* ══ CART PANEL ══ */
.cart-panel{position:fixed;right:0;top:0;bottom:0;width:400px;background:#fff;z-index:600;transform:translateX(100%);transition:transform .3s cubic-bezier(.4,0,.2,1);box-shadow:-4px 0 30px rgba(0,0,0,.15);display:flex;flex-direction:column;}
.cart-panel.open{transform:translateX(0);}
.cart-bg{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:599;display:none;}
.cart-bg.open{display:block;}
.cp-header{padding:1rem 1.25rem;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;background:var(--pk);}
.cp-header h2{color:#fff;font-size:1rem;font-weight:800;}
.cp-close{background:none;border:none;color:#fff;font-size:1.2rem;cursor:pointer;}
.cp-items{flex:1;overflow-y:auto;padding:1rem 1.25rem;display:flex;flex-direction:column;gap:.75rem;}
.cp-empty{text-align:center;padding:3rem;color:var(--muted);}
.cp-empty .ei{font-size:3rem;margin-bottom:.75rem;display:block;}
.cp-item{display:flex;gap:.75rem;padding:.75rem;border:1px solid var(--border);border-radius:3px;}
.cpi-img{width:70px;height:70px;background:#f9f9f9;border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:2rem;flex-shrink:0;}
.cpi-info{flex:1;min-width:0;}
.cpi-name{font-size:.78rem;font-weight:600;line-height:1.3;margin-bottom:.25rem;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;}
.cpi-brand{font-size:.65rem;color:var(--muted);margin-bottom:.3rem;}
.cpi-price{font-size:.92rem;font-weight:800;color:var(--text);}
.cpi-qty{display:flex;align-items:center;gap:.35rem;margin-top:.35rem;}
.cq-btn{width:22px;height:22px;border:1px solid var(--border);background:#fff;border-radius:2px;cursor:pointer;font-weight:800;font-size:.8rem;display:flex;align-items:center;justify-content:center;transition:all .15s;}
.cq-btn:hover{background:var(--pk);color:#fff;border-color:var(--pk);}
.cq-num{font-size:.8rem;font-weight:700;min-width:18px;text-align:center;}
.cpi-remove{font-size:.65rem;color:var(--red);cursor:pointer;margin-top:.25rem;background:none;border:none;}
.cp-footer{padding:1rem 1.25rem;border-top:1px solid var(--border);background:#f9f9f9;}
.cp-price-row{display:flex;justify-content:space-between;font-size:.82rem;margin-bottom:.3rem;}
.cp-price-row.total{font-size:1rem;font-weight:800;margin-top:.5rem;padding-top:.5rem;border-top:1px solid var(--border);}
.cp-price-row .save{color:var(--green);font-weight:700;}
.checkout-btn{width:100%;margin-top:.75rem;padding:.8rem;background:var(--orange2);color:#fff;border:none;border-radius:3px;font-weight:800;font-size:.9rem;cursor:pointer;transition:background .2s;}
.checkout-btn:hover{background:#e5591a;}

/* ══ SEARCH OVERLAY ══ */
.search-overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:700;display:none;}
.search-overlay.open{display:block;}
.search-box{position:fixed;top:56px;left:0;right:0;background:#fff;z-index:701;padding:1rem 1.5rem;box-shadow:0 4px 20px rgba(0,0,0,.2);max-height:60vh;overflow-y:auto;}
.search-results{display:flex;flex-direction:column;gap:0;}
.sr-item{display:flex;align-items:center;gap:1rem;padding:.6rem;cursor:pointer;border-bottom:1px solid #f5f5f5;transition:background .15s;}
.sr-item:hover{background:#f5f5f5;}
.sr-img{font-size:1.8rem;width:40px;text-align:center;}
.sr-info .sr-name{font-size:.82rem;font-weight:600;}
.sr-info .sr-cat{font-size:.68rem;color:var(--muted);}

/* ══ PINCODE BANNER ══ */
.pin-bar{background:#fff3cd;border-top:1px solid #ffeeba;border-bottom:1px solid #ffeeba;padding:.4rem 1.5rem;font-size:.75rem;display:flex;align-items:center;gap.5rem;}

/* ══ FOOTER ══ */
footer{background:#172337;color:#9eabb7;margin-top:1rem;padding:2rem 1.5rem 1rem;}
.footer-inner{max-width:1300px;margin:0 auto;}
.footer-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:2rem;padding-bottom:1.5rem;border-bottom:1px solid rgba(255,255,255,.08);}
.footer-col h4{color:#fff;font-size:.8rem;font-weight:700;margin-bottom:.9rem;text-transform:uppercase;letter-spacing:.06em;}
.footer-col ul{list-style:none;display:flex;flex-direction:column;gap:.45rem;}
.footer-col a{color:#9eabb7;text-decoration:none;font-size:.75rem;transition:color .15s;}
.footer-col a:hover{color:#fff;}
.footer-bottom{display:flex;justify-content:space-between;align-items:center;padding-top:1rem;flex-wrap:wrap;gap:.5rem;}
.footer-logo{font-size:1.2rem;font-weight:800;color:var(--yellow);}
.footer-copy{font-size:.72rem;}

/* ══ TOAST ══ */
.toast-stack{position:fixed;bottom:1.5rem;right:1.5rem;z-index:999;display:flex;flex-direction:column;gap:.4rem;align-items:flex-end;}
.toast{background:#212121;color:#fff;padding:.6rem 1.1rem;border-radius:4px;font-size:.8rem;font-weight:500;box-shadow:0 4px 20px rgba(0,0,0,.3);transform:translateX(120%);transition:transform .3s cubic-bezier(.4,0,.2,1);display:flex;align-items:center;gap:.5rem;max-width:320px;}
.toast.show{transform:translateX(0);}
.toast.success{border-left:3px solid #26a541;}
.toast.info{border-left:3px solid var(--pk);}
.toast.warn{border-left:3px solid var(--orange);}

/* ══ RESPONSIVE ══ */
@media(max-width:900px){
  .hero-section{grid-template-columns:1fr;}
  .side-menu,.side-ads{display:none;}
  .slide{height:220px;}
  .slide h1{font-size:1.4rem;}
  .deal-strip{grid-template-columns:repeat(2,1fr);}
  .cart-panel{width:100vw;}
  .modal{grid-template-columns:1fr;}
  .modal-left{border-right:none;border-bottom:1px solid var(--border);}
}
@media(max-width:600px){
  nav{flex-wrap:wrap;height:auto;padding:.6rem 1rem;gap:.5rem;}
 
