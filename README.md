
<!DOCTYPE html>
<html>
<head>
    <title>مشاركة الموقع</title>
</head>
<body>

<h2>اضغط للسماح بتحديد موقعك</h2>
<button onclick="getLocation()">مشاركة موقعي</button>

<p id="demo"></p>

<script>
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition);
  } else {
    document.getElementById("demo").innerHTML = "المتصفح لا يدعم الموقع.";
  }
}

function showPosition(position) {
  let lat = position.coords.latitude;
  let lon = position.coords.longitude;

  document.getElementById("demo").innerHTML =
  "موقعك هو: <br>" +
  "Latitude: " + lat +
  "<br>Longitude: " + lon +
  "<br><a target='_blank' href='https://www.google.com/maps?q=" + lat + "," + lon + "'>افتح في الخريطة</a>";
}
</script>

</body>
</html>
