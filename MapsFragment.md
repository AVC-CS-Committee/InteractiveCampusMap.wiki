# MapsFragment

The MapsFragment class manages the Google Maps API. All the features that need to be added to the map go in this class. Whenever MainActivity executes, it automatically calls `getSupportFragmentManager()` which loads the code in this class. When this class is instantiated, `onCreateView()` is called. Once the view has been created, the `OnMapReadyCallback` callback is performed. The callback handles most of the logic for the map and is where implementations for new features should be written. 

- [Fields](#fields)
- [Methods](#methods)

## Fields

### Constants

- `MAX_ZOOM`
- `INITIAL_ZOOM`
- `AVC_COORDS`

### Markers

- `parkingLotMarkers`
- `classroomLocations`
- `foodLocations`
- `athleticLocations`
- `resourceLocations`
- `locations`

### Locations API

- `locationManager`
- `currentLat`
- `currentLong`
- `REQUEST_CODE`
- `mMap`
- `previousCircle`
- `mLocationRequest`
- `enableCircleFilter`

### Icons

- `parkingMarkerIcon`
- `classroomMarkerIcon`
- `foodMarkerIcon`
- `athleticsMarkerIcon`
- `resourceMarkerIcon`
- `markerIcon`
- `centerMapButton`
- `view`