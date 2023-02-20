# TemplateMarkerDescriptions

The `TemplateMarkerDescriptions` class manages the location descriptions activity that opens when a marker title is clicked.

## onCreate

The `onCreate` method is called when the activity is created. In this method, the title, description, and image(s) are set for the location.

### Parameters:

- `Bundle savedInstanceState`

### Return value:

- none

## setTitle

Sets the title of the location in the activity.

### Parameters:

- `String title`

### Return value:

- none

## setDescription

Sets the description of the location in the activity.

### Parameters:

- `String description`

### Return value:

- none

## setImage

Sets the image(s) of the location in the activity.

### Parameters:

- none

### Return value:

- none

## parseJson

Parses `String imageJson` and adds the images to `ArrayList<String> imagePaths`.

### Parameters:

- `String imageJson`

### Return value:

- none
