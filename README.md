<!DOCTYPE html>
<html>
<head>
    <title>Meu WebGIS Gratuito</title>
    <link rel="stylesheet" href="https://unpkg.com" />
    <style>
        #map { height: 100vh; width: 100%; }
    </style>
</head>
<body>
    <div id="map"></div>
    <script src="https://unpkg.com"></script>
    <script>
        // Inicializa o mapa focado no Brasil
        var map = L.map('map').setView([-15.78, -47.92], 4);

        // Adiciona a camada base do OpenStreetMap
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap contributors'
        }).addTo(map);

        // Exemplo de como adicionar um ponto
        L.marker([-15.78, -47.92]).addTo(map)
            .bindPopup('Brasília - Exemplo de WebGIS no GitHub.');
    </script>
</body>
</html>
