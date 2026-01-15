<script>
    import { onMount, onDestroy } from 'svelte';
    import 'leaflet/dist/leaflet.css';
    import L from 'leaflet';
    // import shapefile from './data/shapefile.json';
    import pollingCenters from './data/polling-centers.json';
    import locateMeIconUrl from './assets/icon/locate-me.svg?url';
    import LoadingSpinner from './components/LoadingSpinner.svelte';

    let loading = true;
    // const TILE_URL = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
    const TILE_URL = "https://mt1.google.com/vt/lyrs=m&x={x}&y={y}&z={z}";
    const TILE_ATTRIBUTION = 'Developed by <a href="https://github.com/dahabib">Delwar Ahmed</a>';

    let mapContainer;
    let map;
    let userMarker;
    let watchId;
    let userLocation = null;
    let nearestCenter = null;
    let mapCenter = [23.683, 90.557];
    let zoom = 14;

    let routeSummary = null;
    let selectedCenterForRoute = null;
    let routingControl = null;

    const pollingStations = pollingCenters.map(center => ({
        ...center,
        lat: parseFloat(center.pollingInstituteLat),
        lon: parseFloat(center.pollingInstituteLon)
    })).filter(center => !isNaN(center.lat) && !isNaN(center.lon));

    let showMarkers = true;

    function convertToBanglaNumber(number) {
        if (number === null || number === undefined) {
            return '';
        }
        const englishNumbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
        const banglaNumbers = ['০', '১', '২', '৩', '৪', '৫', '৬', '৭', '৮', '৯'];
        let banglaString = String(number);
        for (let i = 0; i < 10; i++) {
            banglaString = banglaString.replace(new RegExp(englishNumbers[i], 'g'), banglaNumbers[i]);
        }
        return banglaString;
    }

    function toggleMarkers() {
        showMarkers = !showMarkers;
        // This is a bit of a hack, but it forces the map to re-render the markers.
        // A better solution would be to use a more reactive approach, but this works for now.
        map.eachLayer(layer => {
            if (layer instanceof L.Marker) {
                map.removeLayer(layer);
            }
        });
        if (showMarkers) {
            pollingStations.forEach(center => {
                const icon = createCenterIcon(center.serial);
                const marker = L.marker([center.lat, center.lon], { icon }).addTo(map);
                
                marker.bindPopup(`
                    <div class="custom-popup-card">
                        <h4 class="popup-card-title">ভোটকেন্দ্র নম্বরঃ ${convertToBanglaNumber(center.serial)}</h4>
                        <p class="popup-card-name">ভোটকেন্দ্রের নামঃ ${center.descriptionBn === '-' ? center.pollingInstituteNameBn : center.pollingInstituteNameBn + ', ' + center.descriptionBn}</p>
                        ${center.municipalityId !== "null" ?
                            `<p class="popup-card-location popup-card-location-green">
                                ${center.municipalityNameBn ? center.municipalityNameBn + ' - ' : ''}
                                ${center.unionOrWardNameBn}
                            </p>` :
                            `<p class="popup-card-location popup-card-location-red"> ইউনিয়নঃ ${center.unionOrWardNameBn}</p>`
                        }
                        <div class="popup-card-footer">
                            <div>
                                <p><strong>ভোটকেন্দ্রের ধরণ:</strong> ${center.voterType === "MALE" ? "পুরুষ ভোটকেন্দ্র" : center.voterType === "FEMALE" ? "মহিলা ভোটকেন্দ্র" : "পুরুষ ও মহিলা ভোটকেন্দ্র"}</p>
                                <p><strong>ভোটার সংখ্যা:</strong> ${convertToBanglaNumber(center.totalVoter)}</p>
                            </div>
                            <button id="get-route-btn-${center.serial}" class="get-route-button" title="Get Route">
                                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 14 20 9 15 4"></polyline><path d="M4 20v-7a4 4 0 0 1 4-4h12"></path></svg>
                            </button>
                        </div>
                    </div>
                `);

                marker.on('popupopen', function() {
                    const button = document.getElementById(`get-route-btn-${center.serial}`);
                    if (button) {
                        button.onclick = () => {
                            handleShowRoute(center.serial);
                        };
                    }
                });
            });
        }
    }

    onMount(() => {
        map = L.map(mapContainer).setView(mapCenter, zoom);

        L.tileLayer(TILE_URL, { attribution: TILE_ATTRIBUTION }).addTo(map);

       //L.geoJSON(shapefile).addTo(map);

        if (showMarkers) {
            pollingStations.forEach(center => {
                const icon = createCenterIcon(center.serial);
                const marker = L.marker([center.lat, center.lon], { icon }).addTo(map);
                
                marker.bindPopup(`
                    <div class="custom-popup-card">
                        <h4 class="popup-card-title">ভোটকেন্দ্র নম্বরঃ ${convertToBanglaNumber(center.serial)}</h4>
                        <p class="popup-card-name">ভোটকেন্দ্রের নামঃ ${center.descriptionBn === '-' ? center.pollingInstituteNameBn : center.pollingInstituteNameBn + ', ' + center.descriptionBn}</p>
                        ${center.municipalityId !== "null" ?
                            `<p class="popup-card-location popup-card-location-green">
                                ${center.municipalityNameBn ? center.municipalityNameBn + ' - ' : ''}
                                ${center.unionOrWardNameBn}
                            </p>` :
                            `<p class="popup-card-location popup-card-location-red"> ইউনিয়নঃ ${center.unionOrWardNameBn}</p>`
                        }
                        <div class="popup-card-footer">
                            <div>
                                <p><strong>ভোটকেন্দ্রের ধরণ:</strong> ${center.voterType === "MALE" ? "পুরুষ ভোটকেন্দ্র" : center.voterType === "FEMALE" ? "মহিলা ভোটকেন্দ্র" : "পুরুষ ও মহিলা ভোটকেন্দ্র"}</p>
                            </div>
                            <button id="get-route-btn-${center.serial}" class="get-route-button" title="Get Route">
                                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 14 20 9 15 4"></polyline><path d="M4 20v-7a4 4 0 0 1 4-4h12"></path></svg>
                            </button>
                        </div>
                    </div>
                `);

                marker.on('popupopen', function() {
                    const button = document.getElementById(`get-route-btn-${center.serial}`);
                    if (button) {
                        button.onclick = () => {
                            handleShowRoute(center.serial);
                        };
                    }
                });
            });
        }

        if (navigator.geolocation) {
            watchId = navigator.geolocation.watchPosition(updateLocation, handleLocationError, {
                enableHighAccuracy: true,
                timeout: 5000,
                maximumAge: 0
            });
        } else {
            alert("আপনার ব্রাউজারে জিওলোকেশন সমর্থন করছেনা।");
        }
        loading = false;
    });

    onDestroy(() => {
        if (watchId && navigator.geolocation) {
            navigator.geolocation.clearWatch(watchId);
        }
        if (map) {
            map.remove();
        }
    });

    let lastCheckedLocation = null;
    const SIGNIFICANT_MOVE_THRESHOLD = 0.01; // in km, e.g., 10 meters

    function updateLocation(position) {
        const { latitude, longitude } = position.coords;
        userLocation = { lat: latitude, lon: longitude };

        if (!userMarker) {
            userMarker = L.circle([latitude, longitude], {
                radius: 60,
                color: 'green',
                fillColor: '#f03',
                fillOpacity: 0.5
            }).addTo(map);
            map.flyTo([latitude, longitude], 15);
        } else {
            userMarker.setLatLng([latitude, longitude]);
        }

        if (!lastCheckedLocation || getDistance(latitude, longitude, lastCheckedLocation.lat, lastCheckedLocation.lon) > SIGNIFICANT_MOVE_THRESHOLD) {
            findNearestCenter(latitude, longitude);
            lastCheckedLocation = { lat: latitude, lon: longitude };
        }
    }

    function handleLocationError(error) {
        console.error("Error getting user location:", error);
        if (error.code === error.PERMISSION_DENIED) {
            alert("জিওলোকেশনের অনুমতি বন্ধ রয়েছে। অনুগ্রহ করে এই সাইটের জন্য লোকেশন পরিষেবা চালু করুন।");
        } else {
            alert("আপনার অবস্থান পুনরুদ্ধার করা যায়নি।");
        }
    }

    function getDistance(lat1, lon1, lat2, lon2) {
        const R = 6371; // Radius of the Earth in km
        const dLat = (lat2 - lat1) * Math.PI / 180;
        const dLon = (lon2 - lon1) * Math.PI / 180;
        const a =
            Math.sin(dLat / 2) * Math.sin(dLat / 2) +
            Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
            Math.sin(dLon / 2) * Math.sin(dLon / 2);
        const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        return R * c;
    }

    function findNearestCenter(userLat, userLon) {
        let closest = { center: null, distance: Infinity };
        for (const center of pollingStations) {
            const distance = getDistance(userLat, userLon, center.lat, center.lon);
            if (distance < closest.distance) {
                closest = { center, distance };
            }
        }
        nearestCenter = closest;
    }

    function relocateUser() {
        if (userLocation) {
            map.flyTo([userLocation.lat, userLocation.lon]);
        } else {
            alert("এখনও আপনার অবস্থান দেখানোর চেষ্টা করা হচ্ছে। দয়া করে কিছুক্ষণ অপেক্ষা করুন এবং আবার চেষ্টা করুন।");
        }
    }

    function createCenterIcon(centerNumber) {
        return L.divIcon({
            className: 'polling-center-icon',
            html: `<div>${convertToBanglaNumber(centerNumber)}</div>`,
            iconSize: [30, 30],
            iconAnchor: [15, 15]
        });
    }

    function handleShowRoute(serial) {
        selectedCenterForRoute = pollingStations.find(c => c.serial === serial);
        routeSummary = null; // Reset summary

        if (routingControl) {
            map.removeControl(routingControl);
        }

        if (!userLocation) {
            alert("আপনার অবস্থান এখনও উপলব্ধ নয়।");
            return;
        }

        if (selectedCenterForRoute) {
            routingControl = L.Routing.control({
                waypoints: [
                    L.latLng(userLocation.lat, userLocation.lon),
                    L.latLng(selectedCenterForRoute.lat, selectedCenterForRoute.lon)
                ],
                routeWhileDragging: false,
                createMarker: function() { return null; },
                show: false, // Hide the default instructions panel
            }).on('routesfound', function(e) {
                var summary = e.routes[0].summary;
                routeSummary = {
                    totalDistance: summary.totalDistance,
                    totalTime: summary.totalTime
                };
            }).on('routingerror', function(e) {
                console.error("Routing error:", e.error);
                alert("Could not find a route. The routing service may be unavailable or there is no viable route.");
                clearRoute(); // Clear any partial state
            }).addTo(map);
        }
    }

    function clearRoute() {
        if (routingControl) {
            map.removeControl(routingControl);
            routingControl = null;
        }
        selectedCenterForRoute = null;
        routeSummary = null;
    }
</script>

<svelte:head>
    <link rel="stylesheet" href="https://unpkg.com/leaflet-routing-machine@latest/dist/leaflet-routing-machine.css" />
    <script src="https://unpkg.com/leaflet-routing-machine@latest/dist/leaflet-routing-machine.js"></script>
</svelte:head>

{#if loading}
    <LoadingSpinner />
{/if}

<div class="map-container" bind:this={mapContainer}>
    <div class="map-caption">
        <p>ত্রয়োদশ জাতীয় সংসদ নির্বাচন ১২-০২-২০২৬</p>
        <h3>২০৬, নারায়ণগঞ্জ-৩ সংসদীয় আসনের ভোটকেন্দ্রের ম্যাপ</h3>
    </div>

    {#if selectedCenterForRoute && routeSummary}
        <div class="info-header selected-route-info">
            <strong>চিহ্নিত ভোটকেন্দ্র:</strong>
            <h3>{selectedCenterForRoute.pollingInstituteNameBn}</h3>
            <p>
                <strong>দূরত্ব:</strong> {convertToBanglaNumber((routeSummary.totalDistance / 1000).toFixed(2))} কি.মি.
            </p>
            <button class="clear-route-button" on:click={clearRoute}>মুছুন</button>
        </div>
    {:else if nearestCenter && nearestCenter.center && !selectedCenterForRoute}
        <div class="info-header">
            <strong>আপনার নিকটস্থ ভোটকেন্দ্র:</strong>
            <h3>{nearestCenter.center.pollingInstituteNameBn}</h3>
            <p>
                <strong>দূরত্ব:</strong> {convertToBanglaNumber(nearestCenter.distance.toFixed(2))} কি.মি. দূরে
            </p>
        </div>
    {/if}

    <div class="locate-button-div">
        <button class="toggle-button" on:click={toggleMarkers}>
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/>
                <circle cx="12" cy="12" r="3"/>
            </svg>
        </button>
        <button class="locate-button" on:click={relocateUser}>
            <img src="{locateMeIconUrl}" alt="Locate me" width="24" height="24">
        </button>
    </div>
</div>

<style>

    @font-face {
    font-family: 'BCC Purno';
    src: url('./assets/fonts/bcc-purno/BCC Purno.woff2') format('woff2'),
        url('./assets/fonts/bcc-purno/BCC Purno.woff') format('woff');
    }
    .map-container {
        height: 100dvh;
        width: 100vw;
    }

    .info-header {
        font-family: 'BCC Purno', sans-serif;
        position: absolute;
        bottom: 20px;
        left: 50%;
        transform: translateX(-50%);
        z-index: 1001;
        background: white;
        padding: 10px;
        border-radius: 5px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        font-size: 14px;
        width: 50%; /* Fixed width for desktop */
        max-width: 400px; /* Max width for desktop */
        line-height: normal;
        color: #332f2f;
    }

    .info-header p {
        margin: 5px 0 0 0;
        font-size: 0.875rem;
        line-height: 1.4;
    }

    .info-header strong {
        font-size: 0.875rem;
    }

    .info-header button.clear-route-button {
        position: absolute;
        top: 10px;
        right: 10px;
    }

    .selected-route-info {
        background-color: #c6ebfa;
        border: 1px solid #52ce00;
    }

    :global(.custom-popup-card) {
        padding: 0; /* Leaflet popup content already has padding */
        font-family: 'BCC Purno', sans-serif;
        color: #333;
        line-height: 1;
    }

    :global(.popup-card-title) {
        font-size: 1.1rem; /* text-lg */
        font-weight: 600; /* font-semibold */
        color: #1a7e32; /* A shade of green */
    }

    :global(.popup-card-name) {
        font-size: 1.05rem;
        font-weight: 500;
        color: #1a7e32;
    }

    :global(.popup-card-location) {
        font-size: 0.95rem;
        font-weight: 400;
        padding-left: 5px;
        border-left: 3px solid;
    }

    :global(.popup-card-location-green) {
        color: #28a745; /* Bootstrap success green */
        border-color: #28a745;
    }

    :global(.popup-card-location-red) {
        color: #dc3545; /* Bootstrap danger red */
        border-color: #dc3545;
        font-family: 'BCC Purno', sans-serif; /* Explicitly keep for this case if needed */
    }

    :global(.popup-card-footer) {
        display: flex;
        justify-content: space-between;
        align-items: center;
        border-top: 1px solid #eee;
        padding-top: 0.75rem;
        font-size: 0.85rem;
        color: #555;
    }

    :global(.popup-card-footer p) {
        margin: 0;
    }

    :global(.get-route-button) {
        background: #f0f0f0;
        color: #333;
        border: 1px solid #ccc;
        border-radius: 8px;
        padding: 8px;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: background-color 0.2s, color 0.2s, border-color 0.2s;
    }
    :global(.get-route-button:hover) {
        background: #e0e0e0;
        border-color: #999;
    }
    :global(.get-route-button svg) {
        width: 18px;
        height: 18px;
    }

    .clear-route-button {
        background-color: #dc3545;
        color: white;
        border: none;
        padding: 5px 10px;
        border-radius: 4px;
        cursor: pointer;
        font-family: 'BCC Purno', sans-serif;
        font-size: 12px;
        margin-top: 5px;
    }

    
    .locate-button-div {
        position: absolute;
        bottom: 20px;
        right: 20px;
        z-index: 1000;
        display: flex;
        flex-direction: column;
        gap: 4px;
    }

    .toggle-button, .locate-button {
        background: #ffffff;
        color: #333;
        border: none;
        padding: 10px;
        border-radius: 5px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .toggle-button:hover, .locate-button:hover {
        background: #f0f0f0;
    }

    .map-caption {
        font-family: 'BCC Purno', sans-serif;
        position: absolute;
        top: 10px;
        left: 50%;
        transform: translateX(-50%);
        width: fit-content;
        max-width: 70%;
        z-index: 1000;
        background: rgba(255, 255, 255, 0.8);
        padding: 10px;
        border-radius: 8px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        font-size: 1.5rem;
        text-align: center;
        backdrop-filter: blur(5px);
    }

    .map-caption p {
        margin-top: 4px;
        margin-bottom: 0;
        font-size: 1.5rem;
        font-weight: semi-bold;
    }

    .map-caption h3 {
        margin-top: 4px;
        font-size: 2rem;
        font-weight: bold;
        margin-bottom: 4px;
    }

    .locate-button-div {
        position: absolute;
        bottom: 20px;
        right: 20px;
        z-index: 1000;
        display: flex;
        flex-direction: column;
        gap: 4px;
    }

    .toggle-button, .locate-button {
        background: #ffffff;
        color: #333;
        border: none;
        padding: 10px;
        border-radius: 5px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .toggle-button:hover, .locate-button:hover {
        background: #f0f0f0;
    }

  :global(.polling-center-icon div) {
    font-family: 'BCC Purno', sans-serif;
    font-weight: regular;
    background-color: #19742c;
    color: white;
    border-radius: 50%;
    width: 30px;
    height: 30px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: bold;
    font-size: 1rem;
    border: 2px solid rgb(255, 255, 255);
    box-shadow: 0 0 5px rgba(0,0,0,0.5);
  }


    @media (max-width: 600px) {
        .info-header {
            position: absolute;
            left: 20px;
            bottom: 20px;
            transform: none; /* Override desktop centering */
            font-size: 12px;
            padding: 8px;
            width: 70%; /* Allow width to adjust based on content */
            max-width: calc(100% - 40px); /* Ensure it fits within screen with padding */
            text-align: left;
            z-index: 1006;
        }

        .info-header button.clear-route-button {
            font-size: 10px;
            padding: 4px 8px;
            position:absolute;
            top: 5px;
            right: 5px;
        }

        .map-caption {
            font-family: 'BCC Purno', sans-serif;
            position: absolute;
            top: 10px;
            left: 50%;
            transform: translateX(-50%);
            width: 70%;
            z-index: 1000;
            background: rgba(255, 255, 255, 0.8);
            padding: 10px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
            font-size: 1rem;
            text-align: center;
            backdrop-filter: blur(5px);
        }

        .map-caption p {
            margin-top: 4px;
            margin-bottom: 0;
            font-size: 1rem;
            font-weight: semi-bold;
        }

        .map-caption h3 {
            margin-top: 4px;
            font-size: 1rem;
            font-weight: bold;
            margin-bottom: 4px;
        }

    }
</style>