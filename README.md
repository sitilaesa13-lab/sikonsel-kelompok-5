<!doctype html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>SiKonsel: Catatan dan Tindak Lanjut Konseling</title>
<meta name="claude:search" content="Prototipe aplikasi apotek untuk mencatat konseling pasien dan memantau tindak lanjutnya. Berisi daftar pasien fiktif, formulir konseling dengan Three Prime Questions, antrean tindak lanjut, dan indikator keberhasilan. Semua pasien bersifat fiktif.">
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3f4f6;--card:#fff;--ink:#29333b;--mute:#65717b;--line:#d6dce1;--main:#245e4b;--on:#fff;--warn:#80591e;--warnbg:#faf3e5;--bad:#a03732;--badbg:#faeae7;color-scheme:light}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:14px/1.55 Arial,Helvetica,sans-serif;min-height:100vh}
.w{max-width:1240px;margin:0 auto;padding:0 36px 48px;display:flex;flex-direction:column}
h1{margin:0;padding:25px 0 4px;color:var(--main);font-size:29px;letter-spacing:-1px;font-weight:700;line-height:1.15}
.w>.m{font-size:12px;max-width:800px;margin:0 0 20px;color:#5b676b}
nav{display:flex;gap:24px;border-bottom:1px solid var(--line);border-top:1px solid var(--line);margin:0 0 27px;padding:0 4px;overflow-x:auto;scrollbar-width:thin;position:relative}
nav button{border:0;border-bottom:3px solid transparent;border-radius:0;background:transparent;white-space:nowrap;padding:13px 3px 10px;font-weight:400;color:#505c65;min-height:44px;flex:none}
nav button.on{border-bottom-color:var(--main);color:var(--main);font-weight:700;background:transparent}
nav button:hover{background:transparent;color:var(--main);border-bottom-color:#a3b6ab}
main{min-width:0;max-width:100%;width:100%;align-self:center}
h2{font-size:21px;font-weight:600;letter-spacing:-.45px;line-height:1.3;margin:0 0 18px}
main>h2:first-child{padding-bottom:2px}
.m{font-size:12px;color:var(--mute)}
.c{background:var(--card);border:1px solid var(--line);border-radius:5px;padding:18px 20px;margin:0 0 12px;min-width:0;overflow-wrap:anywhere}
.r{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;align-items:center}.r>b{font-size:15px;font-weight:600;color:#26343a}
.c>.r{margin-bottom:9px}.c>.m{margin-top:5px}.c>.t{margin-top:8px;margin-right:3px}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:#fff;border:1px solid #aab7b0;border-radius:4px;padding:8px 13px;min-height:35px;font-size:13px;font-weight:600;color:var(--main);line-height:1.35}
button:hover{background:#f0f5f1;border-color:var(--main)}
button.p{background:var(--main);border-color:var(--main);color:white}button.p:hover{background:#194837}
label{display:block;margin:12px 0 4px;font-size:13px;font-weight:600;line-height:1.45}
input:not([type=checkbox]),select,textarea{display:block;width:100%;padding:8px 10px;min-height:37px;border:1px solid #c5cdd1;border-radius:4px;background:#fff}
input:not([type=checkbox]):focus,textarea:focus,select:focus{outline:2px solid #a2c3b1;outline-offset:0;border-color:var(--main)}
textarea{min-height:82px;resize:vertical}input[type=number],input[type=date]{max-width:210px}
.ck{font-weight:400;display:flex;gap:8px;align-items:flex-start;margin:9px 0;cursor:pointer;color:#37454b}.ck input{flex:none;width:15px;height:15px;margin:2px 0 0;accent-color:var(--main)}
.t{display:inline-block;border:1px solid #d4ddd6;border-radius:3px;background:#edf4ef;color:#365e49;font-size:11px;font-weight:600;padding:3px 7px;line-height:1.45;max-width:100%}
.w1{background:var(--warnbg);border-color:#e6d8bc;color:var(--warn)}.b1{background:var(--badbg);border-color:#e6c5c0;color:var(--bad)}
.c:has(>#nm){padding:20px 22px}.c:has(>#nm)>h2{font-size:18px;border-bottom:1px solid var(--line);padding-bottom:13px;margin-bottom:15px}.c:has(>#nm)>p{border-top:1px solid var(--line);padding-top:15px}.c:has(>#nm)>p>button{background:var(--main);border-color:var(--main);color:white}
.c:has(>#q1)>b{display:block;font-size:16px;padding-bottom:10px;border-bottom:1px solid var(--line);color:var(--main)}
main:has(#q1),main:has(.et){max-width:800px}
.g{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.g>.c{margin:0;padding:20px;min-height:130px}.g>.c>b{display:block;margin-bottom:5px}.n{font-size:32px;line-height:1.15;font-weight:600;color:var(--main);margin-bottom:12px;font-variant-numeric:tabular-nums}
.et{background:white;border:1px solid #bfc8c3;border-radius:3px;color:#222;padding:24px;max-width:650px}.et hr{border:0;border-top:1px solid var(--line);margin:14px 0}
p{margin:14px 0 0}#er{color:var(--bad)}:focus-visible{outline:2px solid #477d65;outline-offset:3px}
@media(min-width:900px){main:has(> .c > #nm){display:grid;grid-template-columns:minmax(0,1.55fr) minmax(310px,1fr);column-gap:26px;row-gap:0;align-items:start;align-content:start}main:has(> .c > #nm)>h2{grid-column:1;grid-row:1;margin-bottom:14px}main:has(> .c > #nm)>.c:not(:has(>#nm)){grid-column:1;margin:0 0 0;border-radius:0;border-bottom:0;padding:20px}main:has(> .c > #nm)>.c:nth-child(2){border-radius:5px 5px 0 0}main:has(> .c > #nm)>.c:nth-last-child(2){border-bottom:1px solid var(--line);border-radius:0 0 5px 5px}main:has(> .c > #nm)>.c:has(>#nm){grid-column:2;grid-row:1/span 999;align-self:start;margin:0;min-width:0}main:has(> .c > #nm){grid-auto-rows:min-content}main:has(> .c > #nm)>.c:has(>#nm) input[type=number]{max-width:120px}}
@media(max-width:650px){.w{padding:0 15px 30px}h1{font-size:26px;padding-top:20px}.w>.m{margin-bottom:15px}nav{gap:17px;margin-bottom:22px}nav button{font-size:12px;padding-left:0;padding-right:0}h2{font-size:19px}.c{padding:15px}.c:has(>#nm){padding:17px}.g{gap:10px}.g>.c{padding:14px}.n{font-size:27px}.r{align-items:flex-start}.r>b{flex:1 1 150px}.r>button{flex:none}.t{font-size:11px}}
@media(max-width:370px){.g{grid-template-columns:1fr}.r>button.p{width:100%}}
@media print{body{background:white}.w{padding:0;display:block}nav,button{display:none}main{display:block!important}.c,.et{break-inside:avoid}h1{padding:0}}
</style></head><body><div class="w">
<h1>SiKonsel</h1>
<div class="m">Apotek Sehat Bersama (fiktif). Prototipe dengan pasien fiktif, bukan alat pengambil keputusan klinis.</div>
<nav id="nav"></nav><main id="app"></main>
</div>
<script>
const KEY='sikonsel1';
const day=n=>{const d=new Date();d.setDate(d.getDate()+n);return new Date(d-d.getTimezoneOffset()*6e4).toISOString().slice(0,10)};
const fmt=s=>s?new Date(s+'T00:00').toLocaleDateString('id-ID',{day:'numeric',month:'short',year:'numeric'}):'-';
const esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const KR=['Kondisi khusus (anak, lansia, hamil/menyusui, gangguan hati/ginjal)','Terapi jangka panjang atau penyakit kronis','Obat dengan instruksi khusus','Obat indeks terapi sempit','Polifarmasi','Kepatuhan rendah'];
const seed=()=>({p:[
{id:'D-001',nm:'Ny. Melati',u:58,obat:'Metformin 500 mg, 2x sehari bersama makan; Amlodipin 5 mg, 1x sehari',al:'Tidak ada',k:[1]},
{id:'D-002',nm:'Tn. Kenanga',u:67,obat:'Simvastatin 20 mg, 1x malam; Amlodipin 10 mg, 1x sehari',al:'Penisilin',k:[0,1]},
{id:'D-003',nm:'An. Cempaka',u:8,obat:'Amoksisilin sirup, 3x sehari, dihabiskan',al:'Tidak ada',k:[0,2]}],
s:[
{id:'D-002',tgl:day(-10),tema:'Waktu minum obat',lupa:1,paham:true,fu:day(-3),done:false},
{id:'D-003',tgl:day(-3),tema:'Cara pakai antibiotik sirup',lupa:0,paham:true,fu:day(0),done:false}]});
let D,tab='pasien',sel=null,msg='';
try{D=JSON.parse(localStorage.getItem(KEY))}catch(e){}
if(!D||!D.p)D=seed();
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(D))}catch(e){}};
const P=id=>D.p.find(x=>x.id===id);
const level=l=>l==0?['Tinggi','']:l<=2?['Sedang','w1']:['Rendah','b1'];
const badge=l=>`<span class="t ${level(l)[1]}">Kepatuhan ${level(l)[0].toLowerCase()}</span>`;
function go(t,id){tab=t;sel=id??null;msg='';draw();scrollTo(0,0)}
const V={
pasien(){return `<h2>Pasien dan prioritas konseling</h2>`+D.p.map(p=>`<div class="c"><div class="r"><b>${p.id} · ${esc(p.nm)}, ${p.u} th</b><button class="p" onclick="go('konsel','${p.id}')">Mulai konseling</button></div><div>${esc(p.obat)}</div><div class="m">Alergi: ${esc(p.al)}</div>${p.k.map(i=>`<span class="t w1">${KR[i]}</span> `).join('')}</div>`).join('')+
`<div class="c"><h2 style="margin-top:0">Tambah pasien contoh</h2><label for="nm">Nama samaran</label><input id="nm"><label for="um">Usia</label><input id="um" type="number" min="0" max="120"><label for="ob">Obat dan aturan pakai</label><input id="ob"><label for="al">Alergi</label><input id="al">${KR.map((k,i)=>`<label class="ck"><input type="checkbox" class="kr" value="${i}">${k}</label>`).join('')}<p><button onclick="addP()">Simpan pasien</button> <span class="m" id="er"></span></p></div>`},
konsel(){if(!sel)return '<div class="c">Pilih pasien dulu dari menu Pasien.</div>';const p=P(sel);return `<h2>Konseling ${esc(p.nm)} (${p.id})</h2><div class="c"><b>Obat:</b> ${esc(p.obat)}<br><b>Alergi:</b> ${esc(p.al)}</div><div class="c">
<b>Three Prime Questions</b>
<label for="q1">1. Apa yang dokter sampaikan tentang obat ini?</label><textarea id="q1"></textarea>
<label for="q2">2. Bagaimana cara pakainya menurut penjelasan dokter?</label><textarea id="q2"></textarea>
<label for="q3">3. Hasil apa yang diharapkan setelah minum obat?</label><textarea id="q3"></textarea>
<label for="lp">Dalam 7 hari terakhir, berapa kali lupa minum obat?</label><input id="lp" type="number" min="0" value="0" oninput="hbm()"><div id="hb"></div>
<label for="tm">Masalah yang ditemukan</label><input id="tm">
<label for="ed">Penjelasan dan rencana dari apoteker</label><textarea id="ed"></textarea>
<label class="ck"><input type="checkbox" id="pm">Pasien dapat mengulang cara pakai obat dengan benar</label>
<label class="ck"><input type="checkbox" id="st">Pasien setuju datanya dicatat dan bersedia dihubungi</label>
<label for="fu">Tanggal tindak lanjut</label><input id="fu" type="date" value="${day(7)}" min="${day(0)}">
<label for="ap">Nama apoteker</label><input id="ap" value="apt. Contoh, S.Farm.">
<p><button class="p" onclick="saveK()">Simpan konseling</button> <span class="m" id="er"></span></p></div>`},
lanjut(){const a=D.s.filter(s=>!s.done).sort((x,y)=>x.fu.localeCompare(y.fu));return `<h2>Antrean tindak lanjut</h2>`+(msg)+(a.length?a.map(s=>{const i=D.s.indexOf(s),p=P(s.id),st=s.fu<day(0)?['Terlambat','b1']:s.fu==day(0)?['Hari ini','w1']:['Terjadwal',''];return `<div class="c"><div class="r"><b>${esc(p.nm)} · ${fmt(s.fu)}</b><span class="t ${st[1]}">${st[0]}</span></div><div>${esc(s.tema)}</div>${badge(s.lupa)}${sel===i?`<label for="l2">Lupa minum obat (kali, 7 hari)</label><input id="l2" type="number" min="0" value="0"><label for="ke">Keluhan atau dugaan efek samping</label><input id="ke"><label for="ct">Tindakan apoteker</label><textarea id="ct"></textarea><label class="ck"><input type="checkbox" id="rj">Perlu dirujuk atau dikonsultasikan ke dokter</label><p><button class="p" onclick="saveF(${i})">Tutup tindak lanjut</button> <span class="m" id="er"></span></p>`:`<p><button onclick="go('lanjut',${i})">Catat hasil</button></p>`}</div>`}).join(''):'<div class="c">Tidak ada tindak lanjut yang menunggu.</div>')},
riwayat(){return `<h2>Riwayat konseling</h2>`+[...D.s].reverse().map(s=>`<div class="c"><div class="r"><b>${esc(P(s.id).nm)} · ${fmt(s.tgl)}</b><span class="t">${s.done?'Selesai':'Menunggu '+fmt(s.fu)}</span></div><div>${esc(s.tema)}</div>${s.ed?`<div class="m">Rencana: ${esc(s.ed)}</div>`:''}${s.done?`<div>Hasil: ${badge(s.l2)} ${s.ke?'Keluhan: '+esc(s.ke)+'. ':''}${esc(s.ct)}${s.rj?' <span class="t b1">Rujuk dokter</span>':''}</div>`:''}</div>`).join('')},
indikator(){const n=D.s.length,d=D.s.filter(s=>s.done),pc=(a,b)=>b?Math.round(a/b*100)+'%':'-';const due=D.s.filter(s=>s.fu<=day(0));const box=(v,t,g)=>`<div class="c"><div class="n">${v}</div><b>${t}</b><div class="m">${g}</div></div>`;return `<h2>Indikator keberhasilan</h2><div class="g">${box(pc(due.filter(s=>s.done).length,due.length),'Tindak lanjut terlaksana','Target ≥ 80% dari yang jatuh tempo')}${box(pc(D.s.filter(s=>s.paham).length,n),'Pasien paham cara pakai','Target ≥ 90%')}${box(pc(d.filter(s=>s.l2<s.lupa||s.l2==0).length,d.length),'Kepatuhan membaik atau terjaga','Target ≥ 70% dari yang ditutup')}${box(n,'Konseling terdokumentasi','Dihitung dari data di prototipe')}</div><p><button onclick="D=seed();save();go('pasien')">Kembalikan data contoh</button></p>`}};
function draw(){document.getElementById('nav').innerHTML=[['pasien','Pasien'],['konsel','Konseling'],['lanjut','Tindak lanjut'],['riwayat','Riwayat'],['indikator','Indikator']].map(([k,t])=>`<button class="${k==tab?'on':''}" onclick="go('${k}'${k=='konsel'&&sel&&tab=='konsel'?`,'${sel}'`:''})">${t}</button>`).join('');document.getElementById('app').innerHTML=V[tab]()}
const g=id=>document.getElementById(id).value.trim();
const err=t=>document.getElementById('er').textContent=t;
function hbm(){document.getElementById('hb').innerHTML=+g('lp')>=3?'<p class="c b1">Kepatuhan rendah. Lanjutkan dengan Health Belief Model: gali anggapan pasien soal risiko penyakit, manfaat obat, dan hambatan minum obat.</p>':''}
function addP(){if(!g('nm')||!g('um')||!g('ob'))return err('Isi nama samaran, usia, dan obat.');D.p.push({id:'D-'+String(D.p.length+1).padStart(3,'0'),nm:g('nm'),u:+g('um'),obat:g('ob'),al:g('al')||'Belum diketahui',k:[...document.querySelectorAll('.kr:checked')].map(x=>+x.value)});save();draw()}
function saveK(){if(!g('q1')||!g('q2')||!g('q3')||!g('tm')||!g('ed')||!g('fu'))return err('Lengkapi tiga pertanyaan, masalah, rencana, dan tanggal.');if(!document.getElementById('st').checked)return err('Persetujuan pasien belum dicentang.');const p=P(sel);const s={id:sel,tgl:day(0),tema:g('tm'),ed:g('ed'),q:[g('q1'),g('q2'),g('q3')],lupa:+g('lp'),paham:document.getElementById('pm').checked,fu:g('fu'),ap:g('ap'),done:false};D.s.push(s);save();document.getElementById('app').innerHTML=`<h2>Tersimpan. Ringkasan untuk pasien</h2><div class="et"><b>Apotek Sehat Bersama</b><br>${esc(p.nm)} · ${fmt(s.tgl)}<hr>${esc(p.obat)}<p><b>Pesan apoteker:</b> ${esc(s.ed)}</p>Kami hubungi kembali: <b>${fmt(s.fu)}</b><br>${esc(s.ap)}</div><p><button class="p" onclick="go('lanjut')">Lihat antrean tindak lanjut</button></p>`;scrollTo(0,0)}
function saveF(i){if(!g('ct'))return err('Isi tindakan apoteker.');Object.assign(D.s[i],{done:true,l2:+g('l2'),ke:g('ke'),ct:g('ct'),rj:document.getElementById('rj').checked});save();sel=null;msg='<div class="c">Tindak lanjut ditutup. Hasilnya ada di Riwayat.</div>';draw()}
draw();
</script></body></html>
