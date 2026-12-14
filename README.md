[index.html](https://github.com/user-attachments/files/36348626/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Library</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f4f1ea;--panel:#fff;--text:#1a1a1a;--mute:#807a6e;--line:#e2ddd0;--accent:#f5c518;--bar:rgba(250,248,243,.92);--shelf:#cdbfa6;--shelf2:#b5a68b}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e0e0f;--panel:#1c1c1e;--text:#f2f2f2;--mute:#8e8e93;--line:#2c2c2e;--bar:rgba(20,20,22,.92);--shelf:#3a332c;--shelf2:#26211c}}
:root[data-theme="dark"]{--bg:#0e0e0f;--panel:#1c1c1e;--text:#f2f2f2;--mute:#8e8e93;--line:#2c2c2e;--bar:rgba(20,20,22,.92);--shelf:#3a332c;--shelf2:#26211c}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.35 -apple-system,system-ui,"Segoe UI",Roboto,sans-serif;-webkit-tap-highlight-color:transparent}
.pg{max-width:640px;margin:0 auto;padding:12px 0 110px}
.pg[hidden]{display:none}
.hd{display:flex;align-items:flex-end;justify-content:space-between;padding:8px 16px 10px}
h1{margin:0;font-size:34px;letter-spacing:-.5px}
.sub{color:var(--mute);font-size:14px;margin-top:2px}
.plus{width:40px;height:40px;border-radius:50%;border:0;background:var(--accent);color:#111;font-size:26px;line-height:1;cursor:pointer}
.shelf{margin:18px 0 8px}
.sh-h{display:flex;align-items:baseline;gap:8px;padding:0 16px 10px}
.sh-t{font:700 20px/1.2 inherit;border:0;background:none;color:var(--text);padding:0;text-align:left}
button.sh-t::after{content:" ›";color:var(--mute)}
.sh-n{color:var(--mute);font-size:14px}
.row{display:flex;gap:14px;overflow-x:auto;padding:24px calc(50% - 56px) 0;scroll-snap-type:x proximity;scrollbar-width:none;-webkit-overflow-scrolling:touch;min-height:60px;align-items:flex-end}
.row.e{padding:24px 16px 0}
.row::-webkit-scrollbar{display:none}
.item{flex:none;width:112px;border:0;background:none;padding:0;cursor:pointer;scroll-snap-align:center;transform-origin:50% 100%;will-change:transform}
.cover{position:relative;aspect-ratio:2/3;border-radius:3px 6px 6px 3px;overflow:hidden;display:flex;flex-direction:column;justify-content:flex-end;padding:10px 8px 10px 12px;text-align:left;box-shadow:0 7px 10px -2px rgba(0,0,0,.45)}
.cover::before{content:"";position:absolute;left:0;top:0;bottom:0;width:7px;background:linear-gradient(90deg,rgba(255,255,255,.3),rgba(0,0,0,.25))}
.cover::after{content:"";position:absolute;inset:0;background:linear-gradient(120deg,rgba(255,255,255,.14),transparent 45%)}
.ct{font:700 15px/1.15 Georgia,"Times New Roman",serif;color:#fff;text-shadow:0 1px 3px rgba(0,0,0,.55);word-break:break-word;position:relative}
.cy{font-size:11px;color:rgba(255,255,255,.78);margin-top:4px;position:relative}
.fmt{position:absolute;top:7px;right:6px;z-index:1;font:700 8px/1 system-ui;letter-spacing:.6px;padding:3px 4px;border-radius:3px;background:rgba(0,0,0,.6);color:#f5c518}
.ledge{height:13px;background:linear-gradient(var(--shelf),var(--shelf2));box-shadow:0 7px 10px -4px rgba(0,0,0,.4)}
.none{color:var(--mute);font-size:14px;padding:18px 0}
.newl{display:block;margin:18px 16px;width:calc(100% - 32px);padding:14px;border:1px dashed var(--mute);border-radius:12px;background:none;color:var(--mute);font:inherit;cursor:pointer}
.empty{text-align:center;padding:50px 28px;color:var(--mute)}
.empty h2{color:var(--text);margin:0 0 6px}
.prev{margin:4px 16px 0;padding:10px 12px;border-radius:10px;background:var(--panel);color:var(--mute);font-size:14px}
.btn{font:inherit;font-weight:700;border:0;border-radius:12px;padding:13px 18px;background:var(--accent);color:#111;cursor:pointer}
.btn.alt{background:var(--panel);color:var(--text);border:1px solid var(--line)}
.btn.dng{background:none;color:#ff453a;border:1px solid var(--line)}
.btn.w{width:100%;margin-top:8px}
#tabs{position:fixed;left:0;right:0;bottom:0;z-index:10;display:flex;background:var(--bar);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-top:1px solid var(--line);padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px))}
#tabs button{flex:1;border:0;background:none;color:var(--mute);font:600 11px/1 inherit;display:flex;flex-direction:column;align-items:center;gap:4px;padding:6px 0;cursor:pointer}
#tabs button.on{color:var(--text)}
#tabs button.on svg{color:var(--accent);stroke:var(--accent)}
#tabs svg{width:26px;height:26px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.55);display:flex;align-items:flex-end;justify-content:center;z-index:20}
.ov[hidden]{display:none}
.sh{position:relative;background:var(--panel);width:100%;max-width:560px;max-height:90%;overflow:auto;border-radius:20px 20px 0 0;padding:18px 18px calc(24px + env(safe-area-inset-bottom,0px))}
.sh h3{margin:0 0 12px;font-size:20px}
.lab{font-size:13px;color:var(--mute);margin-top:4px}
.fld{width:100%;font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:12px;margin:6px 0 12px;outline:none}
textarea.fld{min-height:70px;resize:vertical}
.seg,.chips{display:flex;gap:8px;flex-wrap:wrap;margin:6px 0 14px}
.seg button,.chips button{flex:1;padding:10px 12px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--text);font:inherit;cursor:pointer}
.chips button{flex:none;border-radius:20px}
.seg .on,.chips .on{background:var(--accent);color:#111;border-color:var(--accent);font-weight:700}
.big{width:120px;margin:0 auto 14px}
.ctr{text-align:center;justify-content:center}
.meta{color:var(--mute);margin:-6px 0 12px}
.tag{padding:6px 12px;border-radius:20px;background:var(--bg);border:1px solid var(--line);font-size:14px}
.nt{white-space:pre-wrap;margin:4px 0 16px}
.xc{position:absolute;top:12px;right:14px;border:0;background:var(--bg);color:var(--mute);width:32px;height:32px;border-radius:50%;font-size:20px;line-height:1;cursor:pointer}
.note{color:var(--mute);font-size:14px;min-height:20px;margin:4px 0}
.card{background:var(--panel);border-radius:12px;overflow:hidden;margin:0 16px}
.sr{display:flex;align-items:center;gap:12px;padding:12px 14px;border-bottom:1px solid var(--line)}
.sr:last-child{border-bottom:0}
.dot{flex:none;width:24px;height:24px;border-radius:50%;border:2px solid var(--mute);background:none;padding:0;cursor:pointer;position:relative}
.done .dot{background:var(--accent);border-color:var(--accent)}
.done .dot::after{content:"";position:absolute;left:7px;top:3px;width:6px;height:11px;border:solid #111;border-width:0 2px 2px 0;transform:rotate(45deg)}
.st{flex:1;min-width:0;word-break:break-word}
.done .st{color:var(--mute);text-decoration:line-through}
.x{border:0;background:none;color:var(--mute);font-size:22px;cursor:pointer;padding:0 4px}
.addr{display:flex;gap:8px;margin:0 16px 12px}
.addr .fld{margin:0;flex:1;min-width:0}
#top{display:flex;justify-content:space-between;align-items:center;max-width:640px;margin:0 auto;padding:10px 16px 0}
.ib{width:40px;height:40px;border-radius:50%;border:0;background:var(--panel);color:var(--text);font-size:23px;line-height:1;cursor:pointer}
#madd{background:var(--accent);color:#111;font-size:26px}
.kv{color:var(--mute);font-size:14px;margin:4px 0}
.rr{display:flex;gap:12px;align-items:center;width:100%;padding:8px 0;border:0;border-bottom:1px solid var(--line);background:none;color:var(--text);font:inherit;text-align:left;cursor:pointer}
.th{flex:none;width:46px;height:69px;background:var(--bg);border-radius:4px;overflow:hidden}
.th img{width:100%;height:100%;object-fit:cover;display:block}
.rn{font-weight:600}
#toast{position:fixed;left:50%;bottom:90px;transform:translateX(-50%);background:#222;color:#fff;padding:10px 16px;border-radius:20px;font-size:14px;opacity:0;pointer-events:none;transition:opacity .2s;z-index:30}
#toast.on{opacity:1}
</style>
</head>
<body>
<header id="top"><button class="ib" id="madd" aria-label="Add a movie">+</button><button class="ib" id="gear" aria-label="Settings">⚙︎</button></header>
<section class="pg" id="pg-movies">
  <div class="hd"><div><h1>Movies</h1><div class="sub" id="mcount"></div></div></div>
  <div id="shelves"></div>
</section>
<section class="pg" id="pg-tv" hidden><div class="hd"><h1>TV Shows</h1></div><div class="empty"><h2>Coming soon</h2>Your TV shelf will live here.</div></section>
<section class="pg" id="pg-music" hidden>
  <div class="hd"><div><h1>Music</h1><div class="sub" id="scount"></div></div></div>
  <div id="banner" style="display:none;margin:0 16px 12px"><button class="btn w" id="paste">Paste &amp; add from clipboard</button></div>
  <div class="addr"><input class="fld" id="sin" placeholder="New song" autocomplete="off" enterkeyhint="done"><button class="btn" id="sadd">Add</button></div>
  <div class="card" id="sopen"></div>
  <div class="sh-h" id="sdoneh" style="display:none;padding-top:18px"><span class="sh-n">Completed</span><button class="x" id="sclear" style="font-size:14px;color:var(--accent)">Clear</button></div>
  <div class="card" id="sdone" style="display:none"></div>
</section>
<section class="pg" id="pg-books" hidden><div class="hd"><h1>Books</h1></div><div class="empty"><h2>Coming soon</h2>Your bookshelf will live here.</div></section>
<section class="pg" id="pg-settings" hidden>
  <div class="hd"><h1>Settings</h1></div>
  <div class="card" style="padding:14px">
    <div class="lab">TMDB API key</div>
    <input class="fld" id="key" placeholder="Paste your TMDB key or access token" autocomplete="off" autocapitalize="off" spellcheck="false">
    <div style="display:flex;gap:8px"><button class="btn" id="ksave">Save</button><button class="btn alt" id="ktest">Test key</button></div>
    <div class="note" id="kmsg"></div>
  </div>
  <p class="kv" style="margin:14px 20px">The key stays in this browser on this device. To add a song from a Shortcut, open this page’s address followed by ?song= and the song text.</p>
</section>
<nav id="tabs"></nav>
<div class="ov" id="sheet" hidden><div class="sh" id="shc"></div></div>
<div id="toast"></div>
<script>
(function(){
var $=function(i){return document.getElementById(i)};
function el(t,c,x){var e=document.createElement(t);if(c)e.className=c;if(x!==undefined&&x!==null)e.textContent=x;return e}
var tt;function toast(t){var b=$("toast");b.textContent=t;b.classList.add("on");clearTimeout(tt);tt=setTimeout(function(){b.classList.remove("on")},2500)}
function fail(){toast("Couldn’t save that. Try again.")}

function Store(n){this.n=n;this.items=[];this.col=null;this.cb=function(){};try{this.items=JSON.parse(localStorage.getItem("lib_"+n)||"[]")}catch(e){}}
Store.prototype.save=function(){try{localStorage.setItem("lib_"+this.n,JSON.stringify(this.items))}catch(e){}};
Store.prototype.add=function(o){var s=this;o.created=Date.now();if(s.col){s.col.add(o).catch(fail)}else{o.id="l"+o.created+Math.random().toString(36).slice(2,6);s.items.push(o);s.save();s.cb()}};
Store.prototype.upd=function(it,p){var s=this;if(s.col){s.col.doc(it.id).update(p).catch(fail)}else{Object.assign(it,p);s.save();s.cb()}};
Store.prototype.del=function(it){var s=this;if(s.col){s.col.doc(it.id).delete().catch(fail)}else{s.items=s.items.filter(function(i){return i!==it});s.save();s.cb()}};
Store.prototype.link=function(d,id){var s=this;s.col=d.collection("data/users/"+id+"/"+s.n);s.col.orderBy("created").onSnapshot(function(sn){s.items=sn.docs.map(function(x){var v=x.data();v.id=x.id;return v});s.cb()},function(){toast("Couldn’t load saved items.")})};
var M=new Store("movies"),L=new Store("lists"),S=new Store("songs");

/* ---------- sheets & small widgets ---------- */
function sheet(build){var c=$("shc");c.textContent="";build(c);$("sheet").hidden=false}
function closeSheet(){$("sheet").hidden=true}
$("sheet").onclick=function(e){if(e.target===this)closeSheet()};
function inp(ph,v,cls){var i=el("input","fld");i.placeholder=ph;i.value=v||"";i.autocomplete="off";return i}
function seg(opts,val,cb){var d=el("div","seg");opts.forEach(function(o){var b=el("button",o===val?"on":"",o);b.onclick=function(){[].forEach.call(d.children,function(x){x.classList.remove("on")});b.classList.add("on");cb(o)};d.appendChild(b)});return d}
function doneBtn(){var b=el("button","btn alt w","Done");b.onclick=closeSheet;return b}
function twoTap(label,fn){var b=el("button","btn dng w",label),armed=false;b.onclick=function(){if(!armed){armed=true;b.textContent="Tap again to confirm";setTimeout(function(){armed=false;b.textContent=label},3000)}else{fn()}};return b}

/* ---------- movies ---------- */
var IMG="https://image.tmdb.org/t/p/";
var FM={"DVD":"DVD","Blu-ray":"BLU-RAY","4K":"4K"};
function hue(s){var h=0;for(var i=0;i<s.length;i++)h=(h*31+s.charCodeAt(i))%360;return h}
function cover(m){var d=el("div","cover"),h=hue(m.title||"?");d.style.background="linear-gradient(160deg,hsl("+h+",52%,40%),hsl("+((h+45)%360)+",58%,16%))";
  d.appendChild(el("span","fmt",FM[m.format]||"DVD"));d.appendChild(el("div","ct",m.title));if(m.year)d.appendChild(el("div","cy",m.year));
  if(m.poster){var im=el("img");im.src=IMG+"w342"+m.poster;im.alt="";im.style.cssText="position:absolute;inset:0;width:100%;height:100%;object-fit:cover";im.onerror=function(){im.remove()};d.appendChild(im)}return d}
var preview=false;
var NOW=Date.now();
var SAMPLE=[["Blade Runner 2049","2017","4K","s2",1],["The Dark Knight","2008","Blu-ray","",2],["Inception","2010","4K","s2",3],["Interstellar","2014","Blu-ray","s2",0],["Iron Man","2008","Blu-ray","s1",0],["The Avengers","2012","Blu-ray","s1",4],["Black Panther","2018","4K","s1",0],["Jaws","1975","DVD","",5],["Casablanca","1942","DVD","",0],["Parasite","2019","Blu-ray","",6]].map(function(a,i){return{id:"p"+i,title:a[0],year:a[1],format:a[2],lists:a[3]?[a[3]]:[],lastViewed:a[4]?NOW-a[4]*1000:0}});
var SLISTS=[{id:"s1",name:"Marvel"},{id:"s2",name:"Sci-Fi"}];

function fx(r){var rc=r.getBoundingClientRect(),cx=rc.left+rc.width/2;[].forEach.call(r.children,function(it){if(it.className!=="item")return;var b=it.getBoundingClientRect(),d=Math.abs(b.left+b.width/2-cx);it.style.transform="scale("+(0.86+0.26*Math.max(0,1-d/160)).toFixed(3)+")"})}
function shelf(name,list,o){
  var w=el("div","shelf"),h=el("div","sh-h"),t=el(o.edit?"button":"div","sh-t",name);
  if(o.edit)t.onclick=o.edit;h.appendChild(t);h.appendChild(el("span","sh-n",list.length));w.appendChild(h);
  var r=el("div",list.length?"row":"row e"),q=0;
  if(!list.length)r.appendChild(el("div","none",o.empty||"Nothing here yet"));
  list.forEach(function(m){var b=el("button","item");b.appendChild(cover(m));b.onclick=function(){openMovie(m)};r.appendChild(b)});
  r.addEventListener("scroll",function(){if(!q)q=requestAnimationFrame(function(){q=0;fx(r)})},{passive:true});
  w.appendChild(r);w.appendChild(el("div","ledge"));return w}

function renderMovies(){
  var box=$("shelves");box.textContent="";
  var real=M.items.length>0;
  if(!real&&!preview){
    $("mcount").textContent="Your library is empty";
    var e=el("div","empty");e.appendChild(el("h2",null,"Start your collection"));e.appendChild(el("p",null,"Add the DVDs and Blu-rays you own and they’ll line up on shelves here."));
    var a=el("button","btn","Add a movie");a.onclick=openAdd;var p=el("button","btn alt","Preview the look");p.style.marginLeft="8px";p.onclick=function(){preview=true;renderMovies()};
    e.appendChild(a);e.appendChild(p);box.appendChild(e);return}
  var items=real?M.items:SAMPLE,lists=real?L.items:SLISTS;
  $("mcount").textContent=items.length+(items.length===1?" title":" titles");
  if(!real){box.appendChild(el("div","prev","Sample preview. Add your first movie to start your own library."))}
  var all=items.slice().sort(function(a,b){return(a.title||"").localeCompare(b.title||"")});
  box.appendChild(shelf("All Movies",all,{empty:"Add a movie to fill this shelf"}));
  var rec=items.filter(function(m){return m.lastViewed}).sort(function(a,b){return b.lastViewed-a.lastViewed}).slice(0,20);
  box.appendChild(shelf("Recently Viewed",rec,{empty:"Movies you open will show up here"}));
  lists.forEach(function(l){
    var ms=items.filter(function(m){return(m.lists||[]).indexOf(l.id)>-1}).sort(function(a,b){return(a.title||"").localeCompare(b.title||"")});
    box.appendChild(shelf(l.name,ms,{edit:real?function(){openList(l)}:null,empty:"Open a movie and add it to this list"}))});
  if(real){var n=el("button","newl","+ New list or tag group");n.onclick=function(){openList(null)};box.appendChild(n)}
  [].forEach.call(box.querySelectorAll(".row"),fx);
}
window.addEventListener("resize",function(){[].forEach.call(document.querySelectorAll(".row"),fx)});
M.cb=renderMovies;L.cb=renderMovies;

function openAdd(){preview=false;renderMovies();sheet(function(c){
  c.appendChild(el("h3",null,"Add a movie"));
  var t=inp("Title"),y=inp("Year (optional)");y.inputMode="numeric";y.maxLength=4;
  var f="Blu-ray",n=el("div","note","");
  c.appendChild(t);c.appendChild(y);c.appendChild(el("div","lab","Format"));c.appendChild(seg(["DVD","Blu-ray","4K"],f,function(v){f=v}));c.appendChild(n);
  var a=el("button","btn w","Add to library");
  a.onclick=function(){var ti=t.value.replace(/\s+/g," ").trim();if(!ti){t.focus();return}
    M.add({title:ti,year:y.value.trim(),format:f,lists:[]});t.value="";y.value="";n.textContent="Added “"+ti+"”. Add another or tap Done.";t.focus()};
  t.onkeydown=function(e){if(e.key==="Enter")a.onclick()};
  c.appendChild(a);c.appendChild(doneBtn());setTimeout(function(){t.focus()},50)})}
function tkey(){try{return localStorage.getItem("lib_tmdb")||""}catch(e){return""}}
function tget(path,params){var k=tkey();if(!k)return Promise.reject(new Error("nokey"));
  var u="https://api.themoviedb.org/3"+path+"?"+new URLSearchParams(params||{}),o={};
  if(k.length>40)o.headers={Authorization:"Bearer "+k};else u+="&api_key="+encodeURIComponent(k);
  return fetch(u,o).then(function(r){if(!r.ok)throw new Error(r.status===401?"badkey":"http");return r.json()})}
function terr(e){return e.message==="nokey"?"Add your TMDB key in Settings (gear, top right).":e.message==="badkey"?"TMDB rejected that key. Check it in Settings.":"Couldn’t reach TMDB. Check your connection."}
function resRow(x){var b=el("button","rr"),th=el("div","th");if(x.poster_path){var im=el("img");im.src=IMG+"w92"+x.poster_path;im.alt="";th.appendChild(im)}
  b.appendChild(th);var t=el("div");t.appendChild(el("div","rn",x.title));t.appendChild(el("div","sub",(x.release_date||"").slice(0,4)||"Year unknown"));b.appendChild(t);b.onclick=function(){pick(x)};return b}
function openSearch(){preview=false;renderMovies();sheet(function(c){
  c.appendChild(el("h3",null,"Add a movie"));
  var q=inp("Search for a title");q.type="search";c.appendChild(q);
  var n=el("div","note",tkey()?"":"Add your TMDB key in Settings (gear, top right) to search."),res=el("div");c.appendChild(n);c.appendChild(res);
  var man=el("button","btn alt w","Add manually instead");man.onclick=openAdd;c.appendChild(man);c.appendChild(doneBtn());
  var tm,seq=0;
  q.oninput=function(){clearTimeout(tm);var v=q.value.trim();if(!v){res.textContent="";n.textContent="";return}
    tm=setTimeout(function(){var my=++seq;n.textContent="Searching…";
      tget("/search/movie",{query:v,include_adult:"false"}).then(function(j){if(my!==seq)return;res.textContent="";var r=(j.results||[]).slice(0,12);n.textContent=r.length?"":"No matches. Try fewer words or add it manually.";r.forEach(function(x){res.appendChild(resRow(x))})}).catch(function(e){if(my===seq)n.textContent=terr(e)})},350)};
  setTimeout(function(){q.focus()},50)})}
function pick(x){sheet(function(c){c.appendChild(el("div","note","Loading details…"))});
  tget("/movie/"+x.id,{append_to_response:"credits"}).then(function(j){
    var cr=j.credits||{},rec={title:j.title,year:(j.release_date||"").slice(0,4),poster:j.poster_path||"",tmdb:j.id,overview:j.overview||"",genres:(j.genres||[]).map(function(g){return g.name}),runtime:j.runtime||0,
      director:(cr.crew||[]).filter(function(p){return p.job==="Director"}).map(function(p){return p.name}).join(", "),cast:(cr.cast||[]).slice(0,6).map(function(p){return p.name}),lists:[],format:"Blu-ray"};
    sheet(function(c){
      var bg=el("div","big");bg.appendChild(cover(rec));c.appendChild(bg);
      c.appendChild(el("h3","ctr",rec.title));c.appendChild(el("div","meta ctr",[rec.year,rec.runtime?rec.runtime+" min":""].filter(Boolean).join(" · ")));
      c.appendChild(el("div","lab","Which format do you own?"));c.appendChild(seg(["DVD","Blu-ray","4K"],rec.format,function(v){rec.format=v}));
      var a=el("button","btn w","Add to library");a.onclick=function(){M.add(rec);closeSheet();toast("Added “"+rec.title+"”")};
      var bk=el("button","btn alt w","Back to search");bk.onclick=openSearch;c.appendChild(a);c.appendChild(bk)})
  }).catch(function(e){sheet(function(c){c.appendChild(el("div","note",terr(e)));var bk=el("button","btn alt w","Back to search");bk.onclick=openSearch;c.appendChild(bk)})})}
$("madd").onclick=openSearch;
$("gear").onclick=function(){go("settings")};
$("key").value=tkey();
$("ksave").onclick=function(){try{localStorage.setItem("lib_tmdb",$("key").value.trim())}catch(e){}$("kmsg").textContent="Saved."};
$("ktest").onclick=function(){try{localStorage.setItem("lib_tmdb",$("key").value.trim())}catch(e){}$("kmsg").textContent="Testing…";
  tget("/configuration").then(function(){$("kmsg").textContent="Key works."}).catch(function(e){$("kmsg").textContent=terr(e)})};

function openMovie(m){
  if(preview)return;
  M.upd(m,{lastViewed:Date.now()});
  var d={title:m.title,year:m.year||"",format:m.format||"DVD",lists:(m.lists||[]).slice(),notes:m.notes||"",poster:m.poster||"",overview:m.overview||"",genres:m.genres||[],runtime:m.runtime||0,director:m.director||"",cast:m.cast||[]};
  function view(){sheet(function(c){
    var x=el("button","xc","×");x.setAttribute("aria-label","Close");x.onclick=closeSheet;c.appendChild(x);
    var bg=el("div","big");bg.appendChild(cover(d));c.appendChild(bg);
    c.appendChild(el("h3","ctr",d.title));
    c.appendChild(el("div","meta ctr",[d.year,d.format,d.runtime?d.runtime+" min":""].filter(Boolean).join(" · ")));
    if(d.genres.length)c.appendChild(el("div","meta ctr",d.genres.join(", ")));
    if(d.overview)c.appendChild(el("p","nt",d.overview));
    if(d.director)c.appendChild(el("div","kv","Directed by "+d.director));
    if(d.cast.length)c.appendChild(el("div","kv","Starring "+d.cast.join(", ")));
    var ns=L.items.filter(function(l){return d.lists.indexOf(l.id)>-1});
    if(ns.length){var ch=el("div","chips ctr");ns.forEach(function(l){ch.appendChild(el("span","tag",l.name))});c.appendChild(ch)}
    if(d.notes){c.appendChild(el("div","lab","Notes"));c.appendChild(el("p","nt",d.notes))}
    var b=el("button","btn w","Edit");b.onclick=edit;c.appendChild(b)})}
  function edit(){
    var g={title:d.title,year:d.year,format:d.format,lists:d.lists.slice(),notes:d.notes};
    sheet(function(c){
      c.appendChild(el("h3",null,"Edit movie"));
      c.appendChild(el("div","lab","Title"));var t=inp("Title",g.title);t.oninput=function(){g.title=t.value};c.appendChild(t);
      c.appendChild(el("div","lab","Year"));var y=inp("Year",g.year);y.inputMode="numeric";y.maxLength=4;y.oninput=function(){g.year=y.value.trim()};c.appendChild(y);
      c.appendChild(el("div","lab","Format"));c.appendChild(seg(["DVD","Blu-ray","4K"],g.format,function(v){g.format=v}));
      c.appendChild(el("div","lab","Lists"));
      var ch=el("div","chips");
      if(!L.items.length)ch.appendChild(el("div","note","No lists yet. Create one from the Movies page."));
      L.items.forEach(function(l){var b=el("button",g.lists.indexOf(l.id)>-1?"on":"",l.name);b.onclick=function(){var i=g.lists.indexOf(l.id);if(i>-1)g.lists.splice(i,1);else g.lists.push(l.id);b.classList.toggle("on",i<0)};ch.appendChild(b)});
      c.appendChild(ch);
      c.appendChild(el("div","lab","Notes"));var nt=el("textarea","fld");nt.value=g.notes;nt.placeholder="Edition, condition, where it’s shelved…";nt.oninput=function(){g.notes=nt.value};c.appendChild(nt);
      var s=el("button","btn w","Save");s.onclick=function(){var ti=g.title.replace(/\s+/g," ").trim();if(!ti){t.focus();return}g.title=ti;M.upd(m,{title:g.title,year:g.year,format:g.format,lists:g.lists,notes:g.notes});d=Object.assign({},d,g);view()};
      var cn=el("button","btn alt w","Cancel");cn.onclick=view;
      c.appendChild(s);c.appendChild(cn);c.appendChild(twoTap("Remove from library",function(){M.del(m);closeSheet()}))})}
  view()}

function openList(l){sheet(function(c){
  c.appendChild(el("h3",null,l?"Edit list":"New list"));
  var t=inp("Name (e.g. Marvel, Horror, Christmas)",l?l.name:"");c.appendChild(t);
  var s=el("button","btn w",l?"Save":"Create list");
  s.onclick=function(){var v=t.value.trim();if(!v){t.focus();return}if(l)L.upd(l,{name:v});else L.add({name:v});closeSheet()};
  t.onkeydown=function(e){if(e.key==="Enter")s.onclick()};
  c.appendChild(s);c.appendChild(doneBtn());
  if(l)c.appendChild(twoTap("Delete list",function(){L.del(l);closeSheet()}));
  setTimeout(function(){t.focus()},50)})}

/* ---------- music: songs to add ---------- */
function srow(it){var r=el("div","sr"+(it.done?" done":"")),b=el("button","dot");b.setAttribute("aria-label","Toggle done");b.onclick=function(){S.upd(it,{done:!it.done})};
  var x=el("button","x","×");x.setAttribute("aria-label","Delete");x.onclick=function(){S.del(it)};r.appendChild(b);r.appendChild(el("div","st",it.text));r.appendChild(x);return r}
function renderSongs(){
  var o=S.items.filter(function(i){return!i.done}).sort(function(a,b){return a.created-b.created}),d=S.items.filter(function(i){return i.done}).sort(function(a,b){return b.created-a.created});
  var op=$("sopen");op.textContent="";if(!o.length)op.appendChild(el("div","none","Nothing to add right now"));o.forEach(function(i){op.appendChild(srow(i))});
  var dn=$("sdone");dn.textContent="";d.forEach(function(i){dn.appendChild(srow(i))});
  $("sdoneh").style.display=dn.style.display=d.length?"":"none";
  $("scount").textContent=o.length+(o.length===1?" song":" songs")+" to add"}
S.cb=renderSongs;
function addSong(t){t=(t||"").replace(/\s+/g," ").trim();if(t)S.add({text:t,done:false})}
$("sadd").onclick=function(){addSong($("sin").value);$("sin").value=""};
$("sin").onkeydown=function(e){if(e.key==="Enter")$("sadd").onclick()};
$("sclear").onclick=function(){S.items.filter(function(i){return i.done}).forEach(function(i){S.del(i)})};
$("paste").onclick=function(){
  if(!navigator.clipboard||!navigator.clipboard.readText){toast("Clipboard isn’t available here. Paste into the box.");return}
  navigator.clipboard.readText().then(function(t){if(!t||!t.trim()){toast("Clipboard is empty.");return}addSong(t);$("banner").style.display="none";toast("Added.")}).catch(function(){toast("Clipboard access was blocked. Paste into the box.")})};

/* ---------- tabs ---------- */
var ICONS={movies:'<rect x="3" y="5" width="18" height="14" rx="2"/><path d="M10 9.5v5l4.5-2.5z"/>',tv:'<rect x="3" y="7" width="18" height="12" rx="2"/><path d="M8 3l4 4 4-4"/>',music:'<path d="M9 18V6l10-2v12"/><circle cx="6.5" cy="18" r="2.5"/><circle cx="16.5" cy="16" r="2.5"/>',books:'<path d="M4 5a2 2 0 012-2h13v16H6a2 2 0 00-2 2z"/><path d="M4 19V5M9 7h6"/>'};
var NAMES=[["movies","Movies"],["tv","TV Shows"],["music","Music"],["books","Books"]];
NAMES.forEach(function(n){var b=el("button");b.id="tb-"+n[0];b.innerHTML='<svg viewBox="0 0 24 24">'+ICONS[n[0]]+'</svg>';b.appendChild(el("span",null,n[1]));b.onclick=function(){go(n[0])};$("tabs").appendChild(b)});
function go(p){NAMES.forEach(function(n){$("pg-"+n[0]).hidden=n[0]!==p;$("tb-"+n[0]).classList.toggle("on",n[0]===p)});$("pg-settings").hidden=p!=="settings";$("madd").style.visibility=p==="movies"?"visible":"hidden";window.scrollTo(0,0)}
function hash(){if(location.hash==="#add"){go("music");$("banner").style.display="block"}}
window.addEventListener("hashchange",hash);

go("movies");renderMovies();renderSongs();hash();
(function(){var sp=new URLSearchParams(location.search).get("song");if(sp){addSong(sp);go("music");toast("Added to songs");history.replaceState(null,"",location.pathname+location.hash)}})();
})();
</script>
</body>
</html>
