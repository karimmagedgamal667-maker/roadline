
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ROADLINE V3 GPS</title>
<style>
*{box-sizing:border-box}
body{
margin:0;background:#000;color:#00ff65;
font-family:Arial;overflow:hidden
}
#app{
height:100dvh;display:flex;
flex-direction:column;align-items:center;
justify-content:space-around;padding:12px
}
h2{text-shadow:0 0 12px #00ff65}
svg{width:100%;height:48%;max-width:500px}
#ribbon{
fill:#00ff65;
filter:drop-shadow(0 0 8px #00ff65)
drop-shadow(0 0 18px #00ff65)
}
.panel{
width:95%;max-width:450px;
border:1px solid #176b39;
border-radius:14px;padding:12px;
background:#101010;
font-size:14px;line-height:1.8
}
button{
background:#101010;color:#00ff65;
border:1px solid #00ff65;
border-radius:9px;padding:12px;
margin:4px;font-size:14px
}
button:active{background:#075222}
#gpsStatus{color:#ffcf50}
.data{color:#fff;direction:ltr;text-align:left}
</style>
</head>
<body>
<div id="app">

<h2>ROADLINE V3 GPS</h2>

<svg viewBox="0 0 300 600">
<path id="ribbon"
d="M110 580 C125 400 145 180 148 30
L152 30 C155 180 175 400 190 580 Z"/>
</svg>

<div class="panel">
<div id="gpsStatus">GPS: لم يتم تشغيله</div>
<div>خط العرض: <span class="data" id="lat">--</span></div>
<div>خط الطول: <span class="data" id="lon">--</span></div>
<div>السرعة: <span class="data" id="speed">--</span> km/h</div>
<div>الاتجاه: <span class="data" id="heading">--</span></div>
<div>دقة GPS: <span class="data" id="accuracy">--</span> متر</div>
</div>

<div>
<button onclick="startGPS()">تشغيل GPS</button>
<button onclick="stopGPS()">إيقاف GPS</button>
</div>

<div>
<button onclick="setCurve(-45)">يسار</button>
<button onclick="setCurve(0)">مستقيم</button>
<button onclick="setCurve(45)">يمين</button>
</div>

</div>

<script>
let gpsWatch=null;
let previous=null;

function startGPS(){

if(!navigator.geolocation){
document.getElementById("gpsStatus").textContent=
"المتصفح لا يدعم GPS";
return;
}

document.getElementById("gpsStatus").textContent=
"جاري البحث عن إشارة GPS...";

gpsWatch=navigator.geolocation.watchPosition(
position=>{
const c=position.coords;

document.getElementById("lat").textContent=
c.latitude.toFixed(6);

document.getElementById("lon").textContent=
c.longitude.toFixed(6);

document.getElementById("accuracy").textContent=
Math.round(c.accuracy);

document.getElementById("speed").textContent=
c.speed===null ? "--" :
(c.speed*3.6).toFixed(1);

document.getElementById("gpsStatus").textContent=
"GPS متصل ✓";

if(previous){
const distance=getDistance(
previous.latitude,previous.longitude,
c.latitude,c.longitude
);

if(distance>3 && c.accuracy<40){
const angle=getBearing(
previous.latitude,previous.longitude,
c.latitude,c.longitude
);

document.getElementById("heading").textContent=
angle.toFixed(0)+"°";

}
}

if(c.accuracy<40){
previous={
latitude:c.latitude,
longitude:c.longitude
};
}

},
error=>{
const messages={
1:"يرجى السماح للموقع بالوصول إلى GPS",
2:"تعذر تحديد الموقع",
3:"انتهت مهلة طلب الموقع"
};

document.getElementById("gpsStatus").textContent=
messages[error.code] || "خطأ في GPS";
},
{
enableHighAccuracy:true,
maximumAge:1000,
timeout:20000
}
);
}

function stopGPS(){
if(gpsWatch!==null){
navigator.geolocation.clearWatch(gpsWatch);
gpsWatch=null;
}
document.getElementById("gpsStatus").textContent=
"GPS متوقف";
}

function getDistance(lat1,lon1,lat2,lon2){
const R=6371000;
const rad=x=>x*Math.PI/180;
const dLat=rad(lat2-lat1);
const dLon=rad(lon2-lon1);
const a=Math.sin(dLat/2)**2+
Math.cos(rad(lat1))*Math.cos(rad(lat2))*
Math.sin(dLon/2)**2;
return R*2*Math.atan2(Math.sqrt(a),Math.sqrt(1-a));
}

function getBearing(lat1,lon1,lat2,lon2){
const rad=x=>x*Math.PI/180;
const a=rad(lat1),b=rad(lat2);
const d=rad(lon2-lon1);
const y=Math.sin(d)*Math.cos(b);
const x=Math.cos(a)*Math.sin(b)-
Math.sin(a)*Math.cos(b)*Math.cos(d);
return (Math.atan2(y,x)*180/Math.PI+360)%360;
}

function setCurve(value){
const p=document.getElementById("ribbon");
const x=150+value;
p.setAttribute("d",`
M110 580
C125 ${400+value/3} ${x-5} 180 ${x-2} 30
L${x+2} 30
C${x+5} 180 175 ${400+value/3} 190 580 Z
`);
}
</script>
</body>
</html>

