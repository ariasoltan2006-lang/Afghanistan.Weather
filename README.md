

<!DOCTYPE html>

<html lang="fa" dir="rtl">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1">

<title>آب‌وهوای افغانستان</title>

<style>

*{box-sizing:border-box}

body{margin:0;padding:15px;background:linear-gradient(140deg,#061426,#123b59,#071426);color:white;font-family:Tahoma,Arial}

main{max-width:850px;margin:auto}

header{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;margin-bottom:18px}

.brand{display:flex;align-items:center;gap:10px}

.flag{width:45px;height:30px;border-radius:5px;background:linear-gradient(to left,#000 33.3%,#d71920 33.3% 66.6%,#078a45 66.6%)}

h1{font-size:19px;margin:0}

small{color:#bdd0e0}

select{background:#17344e;color:white;padding:10px;border:1px solid #ffffff40;border-radius:10px}

.glass{background:#ffffff10;border:1px solid #ffffff25;border-radius:18px;backdrop-filter:blur(12px);box-shadow:0 8px 25px #0003}

.hero{text-align:center;padding:24px;margin-bottom:15px}

.city{font-size:18px;color:#cde4f7}

.big{font-size:65px;font-weight:bold;margin:12px}

.status{font-size:12px;color:#9fe6c5;margin-top:12px}

.heading{margin:22px 2px 12px;font-size:15px}

.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}

.metric{padding:16px;cursor:pointer}

.metric.active{border-color:#54caff;background:#36aaff25}

.name{color:#c8dced;font-size:13px}

.value{font-size:25px;font-weight:bold;margin:12px 0}

.hint{font-size:11px;color:#9db5ca}

.chart{display:none;padding:15px;margin-top:12px}

.chart.show{display:block}

.chart svg{width:100%;height:190px}

.hours{display:flex;gap:9px;overflow-x:auto}

.hour{min-width:75px;padding:12px;text-align:center;font-size:12px}

.hour b{display:block;font-size:18px;margin:10px}

.days{padding:12px}

.day{display:flex;justify-content:space-between;padding:13px 5px;border-bottom:1px solid #ffffff20;font-size:13px}

footer{text-align:center;color:#91a9bf;margin:25px;font-size:11px}

@media(max-width:420px){.big{font-size:55px}}

</style>

</head>

<body>

<main>

<header>

<div class="brand">

<div class="flag"></div>

<div><h1>آب‌وهوای افغانستان</h1><small>پیش‌بینی زنده ۳۴ ولایت</small></div>

</div>

<div>

<select id="province"></select>

<select id="language">

<option value="fa">دری</option>

<option value="ps">پښتو</option>

<option value="en">English</option>

</select>

</div>

</header>

<section class="hero glass">

<div class="city" id="city">هرات، افغانستان</div>

<div class="big" id="big">--°</div>

<div id="condition">در حال دریافت اطلاعات...</div>

<small id="feels">دمای احساس‌شده: --°</small>

<div class="status" id="status">در حال اتصال...</div>

</section>

<div class="heading">وضعیت فعلی هوا — برای دیدن نمودار لمس کن</div>

<div class="grid">

<div class="metric glass" data-type="temperature" onclick="toggleChart('temperature')">

<div class="name" id="label-temperature">🌡 دمای هوا</div>

<div class="value" id="temperature">--°C</div><div class="hint">نمودار ۲۴ ساعت آینده</div>

</div>

<div class="metric glass" data-type="wind" onclick="toggleChart('wind')">

<div class="name" id="label-wind">💨 سرعت باد</div>

<div class="value" id="wind">-- km/h</div><div class="hint">نمودار ۲۴ ساعت آینده</div>

</div>

<div class="metric glass" data-type="humidity" onclick="toggleChart('humidity')">

<div class="name" id="label-humidity">💧 رطوبت</div>

<div class="value" id="humidity">--%</div><div class="hint">نمودار ۲۴ ساعت آینده</div>

</div>

<div class="metric glass" data-type="rain" onclick="toggleChart('rain')">

<div class="name" id="label-rain">🌧 بارندگی</div>

<div class="value" id="rain">-- mm</div><div class="hint">نمودار ۲۴ ساعت آینده</div>

</div>

</div>

<div id="chartBox"></div>

<div class="heading">پیش‌بینی ساعت‌های آینده</div>

<div class="hours" id="hours"></div>

<div class="heading">پیش‌بینی ۷ روز آینده</div>

<div class="days glass" id="days"></div>

<footer>سامانه هواشناسی افغانستان | Open-Meteo</footer>

</main>

<script>

const provinces={

"هرات":[34.3529,62.204],

"کابل":[34.5553,69.2075],

"قندهار":[31.6289,65.7372],

"بلخ":[36.7551,66.8972],

"ننگرهار":[34.4253,70.451],

"غزنی":[33.5539,68.4209],

"بامیان":[34.8216,67.8273],

"بدخشان":[36.7348,70.8119],

"تخار":[36.728,69.5345],

"کندز":[36.7286,68.8681],

"بغلان":[36.1307,68.7083],

"سمنگان":[36.3156,67.9643],

"سرپل":[36.2154,65.9325],

"جوزجان":[36.8969,65.6659],

"فاریاب":[36.0796,64.9059],

"بادغیس":[34.6667,63.75],

"غور":[34.521,65.25],

"دایکندی":[33.75,66.25],

"ارزگان":[32.629,65.8781],

"زابل":[32.125,66.9],

"پکتیا":[33.5974,69.2259],

"پکتیکا":[32.2645,68.5247],

"خوست":[33.3395,69.9204],

"لوگر":[33.9972,69.0277],

"میدان وردک":[34.3482,68.2385],

"پروان":[35,69],

"کاپیسا":[35.015,69.3333],

"پنجشیر":[35.335,69.7],

"لغمان":[34.6714,70.2094],

"نورستان":[35.325,70.9078],

"کنر":[34.85,71.1],

"فراه":[32.3745,62.1164],

"نیمروز":[30.9667,61.8667],

"پنجشیر":[35.335,69.7]

};

const fields={

temperature:{key:"temperature_2m",unit:"°C",color:"#42c9ff",fa:"نمودار دمای ساعتی",ps:"د تودوخې چارټ",en:"Hourly temperature"},

wind:{key:"wind_speed_10m",unit:"km/h",color:"#f8c45c",fa:"نمودار سرعت باد",ps:"د باد چارټ",en:"Hourly wind speed"},

humidity:{key:"relative_humidity_2m",unit:"%",color:"#55dfb0",fa:"نمودار رطوبت",ps:"د لندبل چارټ",en:"Hourly humidity"},

rain:{key:"precipitation",unit:"mm",color:"#999dff",fa:"نمودار بارندگی",ps:"د باران چارټ",en:"Hourly rainfall"}

};

let weather=null,active=null,lang="fa";

const $=id=>document.getElementById(id);

Object.keys(provinces).forEach(name=>{

let o=document.createElement("option");

o.value=name;o.textContent=name;

$("province").appendChild(o);

});

$("province").value="هرات";

function timeFormat(t){

return new Date(t).toLocaleTimeString(

lang==="en"?"en-US":"fa-IR",

{hour:"2-digit",minute:"2-digit",hour12:false}

);

}

function dayFormat(t){

return new Date(t).toLocaleDateString(

lang==="en"?"en-US":"fa-IR",{weekday:"long"}

);

}

function conditionText(code){

if(lang==="en"){

if(code===0)return "Clear sky";

if(code<=3)return "Cloudy";

if(code<=48)return "Fog";

if(code<=67)return "Rain";

if(code<=77)return "Snow";

return "Thunderstorm";

}

if(lang==="ps"){

if(code===0)return "صافه هوا";

if(code<=3)return "وريځ";

if(code<=48)return "لړه";

if(code<=67)return "باران";

if(code<=77)return "واوره";

return "توپان";

}

if(code===0)return "آسمان صاف";

if(code<=3)return "ابری";

if(code<=48)return "مه‌آلود";

if(code<=67)return "بارانی";

if(code<=77)return "برفی";

return "طوفانی";

}

async function loadWeather(name){

const [lat,lon]=provinces[name];

$("city").textContent=name+"، افغانستان";

$("status").textContent="در حال دریافت اطلاعات...";

try{

const url="https://api.open-meteo.com/v1/forecast"+

"?latitude="+lat+"&longitude="+lon+

"&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code,wind_speed_10m"+

"&hourly=temperature_2m,relative_humidity_2m,precipitation,wind_speed_10m"+

"&daily=weather_code,temperature_2m_max,temperature_2m_min"+

"&forecast_days=7&timezone=Asia%2FKabul";

const response=await fetch(url);

if(!response.ok)throw new Error("Network error");

weather=await response.json();

render();

}catch(e){

$("status").textContent="اتصال ناموفق بود؛ اینترنت را بررسی کن.";

}

}

function render(){

if(!weather)return;

let c=weather.current;

$("big").textContent=Math.round(c.temperature_2m)+"°";

$("condition").textContent=conditionText(c.weather_code);

$("feels").textContent=(lang==="en"?"Feels like: ":lang==="ps"?"احساس شوې تودوخه: ":"دمای احساس‌شده: ")+c.apparent_temperature+"°";

$("temperature").textContent=c.temperature_2m+"°C";

$("wind").textContent=c.wind_speed_10m+" km/h";

$("humidity").textContent=c.relative_humidity_2m+"%";

$("rain").textContent=c.precipitation+" mm";

$("status").textContent=(lang==="en"?"Updated: ":lang==="ps"?"تازه شو: ":"به‌روزرسانی: ")+timeFormat(c.time);

renderHours();

renderDays();

if(active)drawChart(active);

}

function renderHours(){

let h=weather.hourly;

let start=h.time.findIndex(t=>new Date(t)>=new Date(weather.current.time));

if(start<0)start=0;

$("hours").innerHTML="";

for(let i=start;i<Math.min(start+24,h.time.length);i++){

$("hours").innerHTML+=`<div class="hour glass">${timeFormat(h.time[i])}<b>${Math.round(h.temperature_2m[i])}°</b>💨 ${h.wind_speed_10m[i]} km/h</div>`;

}

}

function renderDays(){

let d=weather.daily;

$("days").innerHTML="";

for(let i=0;i<d.time.length;i++){

$("days").innerHTML+=`<div class="day"><span>${dayFormat(d.time[i])}</span><span>${conditionText(d.weather_code[i])}</span><b>${Math.round(d.temperature_2m_max[i])}° / ${Math.round(d.temperature_2m_min[i])}°</b></div>`;

}

}

function toggleChart(type){

if(!weather)return;

if(active===type){

active=null;

$("chartBox").innerHTML="";

document.querySelectorAll(".metric").forEach(x=>x.classList.remove("active"));

return;

}

active=type;

document.querySelectorAll(".metric").forEach(x=>x.classList.toggle("active",x.dataset.type===type));

$("chartBox").innerHTML=`<section class="chart glass show"><b id="chartTitle"></b><div id="drawing"></div></section>`;

drawChart(type);

}

function drawChart(type){

if(!weather||!active||!$("drawing"))return;

let f=fields[type],h=weather.hourly;

let start=h.time.findIndex(t=>new Date(t)>=new Date(weather.current.time));

if(start<0)start=0;

let values=h[f.key].slice(start,start+24);

let times=h.time.slice(start,start+24);

if(!values.length)return;

$("chartTitle").textContent=f[lang]||f.fa;

let min=Math.min(...values),max=Math.max(...values);

if(min===max){min-=1;max+=1;}

let pts=values.map((v,i)=>{

let x=12+i*576/Math.max(1,values.length-1);

let y=145-(v-min)/(max-min)*115;

return [x,y];

});

let path=pts.map((p,i)=>(i?"L":"M")+p[0]+","+p[1]).join(" ");

let dots=pts.map((p,i)=>`<circle cx="${p[0]}" cy="${p[1]}" r="3" fill="${f.color}"><title>${timeFormat(times[i])}: ${values[i]} ${f.unit}</title></circle>`).join("");

let labels=times.filter((t,i)=>i%4===0).map(t=>`<span>${timeFormat(t)}</span>`).join("");

$("drawing").innerHTML=`

<svg viewBox="0 0 600 165" preserveAspectRatio="none">

<path d="${path}" fill="none" stroke="${f.color}" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>

${dots}

</svg>

<div class="small" style="display:flex;justify-content:space-between;gap:8px">${labels}</div>

<div class="small" style="margin-top:12px">کمترین: ${Math.min(...values)} ${f.unit} | بیشترین: ${Math.max(...values)} ${f.unit}</div>`;

}

$("province").addEventListener("change",e=>{

active=null;$("chartBox").innerHTML="";

document.querySelectorAll(".metric").forEach(x=>x.classList.remove("active"));

loadWeather(e.target.value);

});

$("language").addEventListener("change",e=>{

lang=e.target.value;

if(lang==="en")document.documentElement.dir="ltr";

else document.documentElement.dir="rtl";

render();

});

loadWeather("هرات");

</script>

</body>

</html>
