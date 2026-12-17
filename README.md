# WEBPELANCONGAN-PERAK

<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Explore Perak | Web GIS</title>

<!-- Leaflet Map -->
<link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #f3f7f4;
  color: #263b32;
}

header {
  background: #174c38;
  color: white;
  padding: 25px 7%;
}

header h1 {
  font-size: 30px;
}

header p {
  margin-top: 8px;
}

.hero {
  padding: 35px 7%;
  background: #dcece1;
}

.hero h2 {
  font-size: 27px;
  margin-bottom: 10px;
}

.container {
  padding: 25px 7%;
}

.controls {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin: 18px 0;
}

input, select {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

#search {
  flex: 1;
  min-width: 180px;
}

#map {
  height: 450px;
  width: 100%;
  border-radius: 12px;
  margin-bottom: 30px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,
    minmax(220px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 18px;
  box-shadow: 0 3px 10px #0001;
}

.card h3 {
  color: #174c38;
  margin-bottom: 10px;
}

.card p {
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 8px;
}

.card button {
  background: #21734c;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 7px;
  cursor: pointer;
}

.card button:hover {
  background: #123d2b;
}

footer {
  background: #174c38;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 35px;
}
</style>
</head>

<body>

<header>
  <h1>🌿 Explore Perak</h1>
  <p>Sistem Maklumat Geografi Pelancongan Negeri Perak</p>
</header>

<section class="hero">
  <h2>Jelajahi Keindahan Negeri Perak</h2>
  <p>
    Temui lokasi pelancongan menarik di seluruh
    Negeri Perak melalui peta interaktif.
  </p>
</section>

<div class="container">

<h2>📍 Peta Lokasi Pelancongan</h2>
<p>Tekan penanda pada peta untuk melihat maklumat lokasi.</p>

<div class="controls">
  <input type="text" id="search"
    placeholder="Cari tempat pelancongan...">

  <select id="category">
    <option value="Semua">Semua Kategori</option>
    <option value="Alam Semula Jadi">Alam Semula Jadi</option>
    <option value="Sejarah">Sejarah</option>
    <option value="Rekreasi">Rekreasi</option>
    <option value="Ekopelancongan">Ekopelancongan</option>
  </select>
</div>

<div id="map"></div>

<h2>Senarai Destinasi Pelancongan</h2>
<br>

<div class="cards" id="places"></div>

</div>

<footer>
  <p>Explore Perak | Web GIS Tourism</p>
  <p>Projek Pembangunan Web GIS</p>
</footer>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

// DATA TEMPAT PELANCONGAN
const locations = [

{
 name: "Gua Tempurung",
 district: "Gopeng",
 category: "Alam Semula Jadi",
 lat: 4.469,
 lng: 101.176,
 description: "Gua batu kapur yang terkenal dengan formasi stalaktit dan stalagmit."
},

{
 name: "Istana Kellie",
 district: "Batu Gajah",
 category: "Sejarah",
 lat: 4.471,
 lng: 101.044,
 description: "Bangunan bersejarah yang mempunyai seni bina unik."
},

{
 name: "Taman Tasik Taiping",
 district: "Taiping",
 category: "Rekreasi",
 lat: 4.851,
 lng: 100.744,
 description: "Taman rekreasi terkenal dengan tasik dan pokok hujan-hujan."
},

{
 name: "Pulau Pangkor",
 district: "Manjung",
 category: "Alam Semula Jadi",
 lat: 4.213,
 lng: 100.557,
 description: "Pulau peranginan yang terkenal dengan pantai dan aktiviti air."
},

{
 name: "Royal Belum",
 district: "Gerik",
 category: "Ekopelancongan",
 lat: 5.550,
 lng: 101.350,
 description: "Kawasan hutan hujan tropika yang kaya dengan biodiversiti."
},

{
 name: "Menara Condong Teluk Intan",
 district: "Teluk Intan",
 category: "Sejarah",
 lat: 4.022,
 lng: 101.021,
 description: "Mercu tanda bersejarah yang terkenal dengan reka bentuk condong."
},

{
 name: "Gunung Lang",
 district: "Ipoh",
 category: "Rekreasi",
 lat: 4.617,
 lng: 101.090,
 description: "Taman rekreasi dengan tasik dan pemandangan bukit batu kapur."
},

{
 name: "Tasik Cermin",
 district: "Ipoh",
 category: "Alam Semula Jadi",
 lat: 4.548,
 lng: 101.101,
 description: "Tasik yang dikelilingi formasi batu kapur yang menarik."
}

];

// PAPAR PETA
const map = L.map('map').setView([4.65, 101.0], 8);

L.tileLayer(
 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
 {
   attribution: '&copy; OpenStreetMap contributors'
 }
).addTo(map);

// KUMPULAN MARKER
let markers = L.layerGroup().addTo(map);

// PAPAR MARKER
function showMarkers(data) {

 markers.clearLayers();

 data.forEach(place => {

   L.marker([place.lat, place.lng])
    .bindPopup(`
      <b>${place.name}</b><br>
      Daerah: ${place.district}<br>
      Kategori: ${place.category}<br>
      ${place.description}
    `)
    .addTo(markers);

 });

}

// PAPAR SENARAI TEMPAT
function showCards(data) {

 const container = document.getElementById("places");

 container.innerHTML = "";

 data.forEach(place => {

   container.innerHTML += `
     <div class="card">
       <h3>${place.name}</h3>
       <p><b>Daerah:</b> ${place.district}</p>
       <p><b>Kategori:</b> ${place.category}</p>
       <p>${place.description}</p>
       <button onclick="zoomPlace(${place.lat},${place.lng})">
         Lihat Lokasi
       </button>
     </div>
   `;

 });

}

// ZOOM KE LOKASI
function zoomPlace(lat, lng) {

 map.setView([lat, lng], 14);

}

// CARI DAN TAPIS TEMPAT
function filterPlaces() {

 const keyword =
   document.getElementById("search").value.toLowerCase();

 const category =
   document.getElementById("category").value;

 const filtered = locations.filter(place => {

   const matchName =
     place.name.toLowerCase().includes(keyword) ||
     place.district.toLowerCase().includes(keyword);

   const matchCategory =
     category === "Semua" ||
     place.category === category;

   return matchName && matchCategory;

 });

 showCards(filtered);
 showMarkers(filtered);

}

document.getElementById("search")
 .addEventListener("input", filterPlaces);

document.getElementById("category")
 .addEventListener("change", filterPlaces);

// PAPAR SEMUA DATA
showMarkers(locations);
showCards(locations);

</script>

</body>
</html>
