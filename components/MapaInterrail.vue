<script setup>
import { ref, onMounted, shallowRef, watch } from 'vue';
import 'leaflet/dist/leaflet.css';
import travelDataRaw from '@/assets/travelData.json';
import * as L from 'leaflet';

// Fix para los iconos de marcadores de Leaflet (se mantiene para los puntos de actividad)
delete L.Icon.Default.prototype._getIconUrl;
L.Icon.Default.mergeOptions({
  iconRetinaUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon-2x.png',
  iconUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon.png',
  shadowUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-shadow.png',
});

// --- Reactive State ---
const zoom = ref(6);
const center = ref([48.0, 5.0]);
const map = shallowRef(null);
const travelData = ref(null);
const allPoints = ref([]);
const routesByDay = ref([]);
const searchablePointsWithCity = ref([]); // ✅ MODIFICADO: Ahora contiene la ciudad
const searchQuery = ref('');
const suggestions = ref([]);

// --- Layers for drawing ---
const markerLayerGroup = shallowRef(null);
const polylineLayerGroup = shallowRef(null);

// --- Constants ---
const TILE_LAYER_URL = 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png';
const TILE_LAYER_ATTRIBUTION = '&copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors';
const ROUTE_COLORS = [
  '#FF0000', '#0000FF', '#008000', '#FFA500', '#800080', '#00FFFF',
  '#FF1493', '#4682B4', '#D2B48C', '#7CFC00', '#B0C4DE', '#FFD700'
];

function createCityIcon(color, dayNumber) {
  return L.divIcon({
    className: 'custom-city-icon',
    html: `<div style="background-color: ${color};" class="city-marker-inner">${dayNumber}</div>`,
    iconSize: [30, 30],
    iconAnchor: [15, 30],
    popupAnchor: [0, -30]
  });
}

function loadTravelData() {
  try {
    travelData.value = travelDataRaw;
    processTravelData();
  } catch (error) {
    console.error('Error al procesar los datos de viaje importados:', error);
  }
}

function processTravelData() {
  if (!travelData.value || !travelData.value.trip) return;
  let colorIndex = 0;
  const tempAllPoints = [];
  const tempRoutesByDay = [];
  const tempSearchablePoints = [];

  travelData.value.trip.forEach((cityTrip) => {
    const city = cityTrip.city;
    const date = cityTrip.date;
    const dayNumber = new Date(date).getDate();
    const dayColor = ROUTE_COLORS[colorIndex % ROUTE_COLORS.length];

    if (cityTrip.activities && (Array.isArray(cityTrip.activities) ? cityTrip.activities.length > 0 : cityTrip.activities.morning?.length > 0)) {
      const firstActivity = Array.isArray(cityTrip.activities) ? cityTrip.activities[0] : cityTrip.activities.morning[0];
      if (firstActivity.coordinates?.latitude && firstActivity.coordinates?.longitude) {
        tempAllPoints.push({
          name: city,
          isCity: true,
          coordinates: firstActivity.coordinates,
          city: city,
          date: date,
          color: dayColor,
          dayNumber: dayNumber
        });
        // ✅ Almacenamos la ciudad como un punto de búsqueda
        tempSearchablePoints.push({ name: city, coordinates: firstActivity.coordinates, isCity: true, city: city });
      }
    }

    const processActivities = (activitiesList, activityType = '') => {
      const currentDayCoords = [];
      activitiesList.forEach((point) => {
        if (point.coordinates?.latitude && point.coordinates?.longitude) {
          tempAllPoints.push({
            ...point,
            isCity: false,
            city: city,
            date: date,
          });
          currentDayCoords.push([point.coordinates.latitude, point.coordinates.longitude]);
          // ✅ Almacenamos el punto de interés y su ciudad
          const pointName = point.corrected_name || point.name;
          tempSearchablePoints.push({ name: pointName, coordinates: point.coordinates, isCity: false, city: city });
        }
      });

      if (currentDayCoords.length > 1) {
        tempRoutesByDay.push({
          city: city,
          date: date + (activityType ? ` (${activityType})` : ''),
          coords: currentDayCoords,
          color: dayColor,
        });
      }
    };

    if (Array.isArray(cityTrip.activities)) {
      processActivities(cityTrip.activities);
    } else {
      if (cityTrip.activities.morning) {
        processActivities(cityTrip.activities.morning, 'Mañana');
      }
      if (cityTrip.activities.afternoon) {
        processActivities(cityTrip.activities.afternoon, 'Tarde');
      }
    }
    colorIndex++;
  });

  allPoints.value = tempAllPoints;
  routesByDay.value = tempRoutesByDay;
  searchablePointsWithCity.value = tempSearchablePoints;
}

function initMap() {
  if (document.getElementById('map-container')) {
    map.value = L.map('map-container').setView([48.0, 5.0], 6);

    L.tileLayer(TILE_LAYER_URL, {
      attribution: TILE_LAYER_ATTRIBUTION,
      maxZoom: 18,
    }).addTo(map.value);

    markerLayerGroup.value = L.layerGroup().addTo(map.value);
    polylineLayerGroup.value = L.layerGroup().addTo(map.value);

    watch([allPoints, routesByDay], ([newPoints, newRoutes]) => {
      if (!map.value) return;

      markerLayerGroup.value.clearLayers();
      polylineLayerGroup.value.clearLayers();

      if (newPoints.length > 0) {
        const latLngsForBounds = [];
        newPoints.forEach(point => {
          const latLng = L.latLng(point.coordinates.latitude, point.coordinates.longitude);
          latLngsForBounds.push(latLng);

          let marker;
          if (point.isCity) {
            const icon = createCityIcon(point.color, point.dayNumber);
            marker = L.marker(latLng, { icon: icon }).addTo(markerLayerGroup.value);
            marker.bindPopup(`<b>${point.city}</b><br>Día: ${point.date}`);
          } else {
            marker = L.marker(latLng).addTo(markerLayerGroup.value);
            if (point.name && point.city) {
              marker.bindPopup(`<b>${point.name}</b><br>${point.city}`);
            } else if (point.name) {
              marker.bindPopup(`<b>${point.name}</b>`);
            }
          }
        });

        if (latLngsForBounds.length > 0) {
          const bounds = L.latLngBounds(latLngsForBounds);
          map.value.fitBounds(bounds, { padding: [50, 50] });
        }
      }

      if (newRoutes.length > 0) {
        newRoutes.forEach(route => {
          L.polyline(route.coords, {
            color: route.color,
            weight: 4,
            opacity: 0.7
          }).addTo(polylineLayerGroup.value)
              .bindPopup(`<b>${route.city}</b><br>Día: ${route.date}`);
        });
      }
    }, { immediate: true });

    new ResizeObserver(() => {
      if (map.value) {
        map.value.invalidateSize();
      }
    }).observe(document.getElementById('map-container'));
  }
}

// ✅ MODIFICADO: Ahora busca en el nuevo array y devuelve un objeto de sugerencia
function updateSuggestions() {
  if (searchQuery.value.length > 1) {
    const searchLower = searchQuery.value.toLowerCase();

    const matchedPoints = searchablePointsWithCity.value
        .filter(point => point.name.toLowerCase().includes(searchLower) || point.city.toLowerCase().includes(searchLower));

    // Usamos un Map para eliminar duplicados y mantener la información del punto
    const uniqueSuggestions = new Map();
    matchedPoints.forEach(point => {
      if (!uniqueSuggestions.has(point.name)) {
        uniqueSuggestions.set(point.name, point);
      }
    });

    suggestions.value = Array.from(uniqueSuggestions.values()).slice(0, 5);
  } else {
    suggestions.value = [];
  }
}

// ✅ MODIFICADO: Pasamos el nombre del punto a la función
function selectSuggestion(pointName) {
  searchQuery.value = pointName;
  suggestions.value = [];
  goToLocation();
}

function goToLocation() {
  if (!map.value || !searchQuery.value) return;

  const searchLower = searchQuery.value.toLowerCase();

  // ✅ MODIFICADO: Buscamos en el nuevo array
  const foundPoint = searchablePointsWithCity.value.find(point =>
      point.name.toLowerCase() === searchLower
  );

  if (foundPoint) {
    const { latitude, longitude } = foundPoint.coordinates;
    const latLng = L.latLng(latitude, longitude);

    map.value.flyTo(latLng, 17, {
      duration: 1.5
    });

    // Abrimos el popup del marcador
    markerLayerGroup.value.eachLayer(layer => {
      if (layer.getLatLng().equals(latLng)) {
        layer.openPopup();
        highlightMarker(layer);
      }
    });

  } else {
    console.warn(`No se encontró el lugar: "${searchQuery.value}"`);
  }
}

// ✅ NUEVA FUNCIÓN: Para resaltar el marcador (código sin cambios)
function highlightMarker(marker) {
  const originalIcon = marker.getIcon();
  const highlightIcon = L.divIcon({
    className: 'highlight-icon',
    html: originalIcon.options.html,
    iconSize: originalIcon.options.iconSize,
    iconAnchor: originalIcon.options.iconAnchor,
    popupAnchor: originalIcon.options.popupAnchor
  });

  marker.setIcon(highlightIcon);

  setTimeout(() => {
    marker.setIcon(originalIcon);
  }, 1000);
}

onMounted(() => {
  initMap();
  loadTravelData();
});
</script>

<template>
  <div class="map-wrapper w-full h-full relative">
    <div class="search-bar absolute top-4 left-4 z-10 w-80">
      <div class="relative">
        <input
            v-model="searchQuery"
            @keyup.enter="goToLocation"
            @input="updateSuggestions"
            type="text"
            placeholder="Buscar ciudad o punto de interés..."
            class="w-full p-2 pr-10 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 bg-white/90 shadow-md"
        />
        <button
            @click="goToLocation"
            class="absolute right-0 top-0 h-full w-10 text-xl text-gray-600 hover:text-blue-500 transition-colors duration-200"
        >
          🔍
        </button>
      </div>

      <ul v-if="suggestions.length > 0" class="absolute left-0 right-0 mt-2 bg-white rounded-md shadow-lg z-20 overflow-hidden border border-gray-200">
        <li
            v-for="point in suggestions"
            :key="point.name"
            @click="selectSuggestion(point.name)"
            class="p-2 cursor-pointer hover:bg-gray-100 transition-colors duration-150"
        >
          {{ point.name }}<span v-if="!point.isCity"> ({{ point.city }})</span>
        </li>
      </ul>
    </div>

    <div id="map-container" class="map-canvas"></div>
    <div v-if="!travelData" class="loading-overlay">
      Cargando datos del Interrail... 🗺️
    </div>
    <div v-if="travelData && allPoints.length > 0 && routesByDay.length === 0" class="no-data-overlay">
      No se encontraron trayectos para mostrar en el mapa. 🤔
    </div>
  </div>
</template>

<style>
/* Estilos para el icono de la ciudad y el resto de estilos globales */
.custom-city-icon .city-marker-inner {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 2px solid white;
  box-shadow: 0 0 5px rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 14px;
  font-weight: bold;
  font-family: sans-serif;
}
</style>

<style scoped>
.map-wrapper {
  height: 100vh;
  width: 100vw;
  position: relative;
  overflow: hidden;
}

.map-canvas {
  height: 100%;
  width: 100%;
  z-index: 5;
}

.loading-overlay, .no-data-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255, 255, 255, 0.9);
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.5em;
  color: #333;
  z-index: 1;
}
.highlight-icon .city-marker-inner {
  animation: pulse 1s ease-in-out; /* Animación de 1 segundo */
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); box-shadow: 0 0 10px rgba(255, 255, 255, 0.8), 0 0 20px rgba(255, 255, 255, 0.6); }
  100% { transform: scale(1); }
}

</style>
