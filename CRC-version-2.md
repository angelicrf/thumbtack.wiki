## Root directory
**Index.js**

Collaborator:  EditLocation.js

Collaborator: PermissionPrompt.js

Collaborator: LocationBottomTabNav.js

Responsibility: display the permissions prompt, bottom tab with icons for listing and 
			saving locations, and the map that can be manipulated by the user.
			SRC
## Components
### Locations
**ApproximateAddress.js**

Collaborator: Geocoder from ‘react-native-geocoder’

Responsibility: get approximate street address from longitude and latitude and displays it

**CoordinateInfo.js**

Responsbility: reusable view component for date located, longitude,and latitude

**LocationFormInputs.js**

Responsibility: reusable view component for the location form

**LocationBottomTabNav.js**

Collaborator: Locations.js

Collaborator: NewLocation.js

Responsibility: Create the bottom tab buttons for locations and new location.

**Map.js**

Collaborator: Mapview{Marker, PROVIDER_GOOGLE} from react-native-maps.

Responsibility: displays a map with marker support

### Screens

**EditLocation.js**

Collaborator: CoordinateInfo

Collaborator: ApproximateAddress

Collaborator: LocationService

Responsibility: edit or delete a location

**Locations.js**

Collaborator: Map.js

Collaborator: LocationService.js

Responsibility: Allows the user to browse saved locations and select one to view and edit. Clear a selected location when deselecting a marker.

**NewLocation.js**

Collaborator: CoordinateInfo

Collaborator: ApproximateAddress

Collaborator: LocationFormInputs

Collaborator: LocationService

Collaborator: Locations

Collaborator: Map

Responsibility: get the latitude and longitude for a new location and get the time that the location was marked. Set the location name, notes, and approximate address. If a location was already saved then display an error.

**PermissionsPrompt.js**

Collaborator: PermissionsAndroid from “react-native”

Responsibility: Get permission to use device’s fine location/GPS sensor.

### Styles
**global.js**

Responsibility: this creates a stylesheet. Collaborator:{stylesheet} from react-native.

### Models
**Location.js**

Collaborator: no imports

Responsibility: this exports a class called Location that contains a constructor for a note’s name, notes, longitude, latitude, date, and approxAddress. Used for strict creation of new locations for insertion to DB.

### Services
**LocationService.js, class LocationSerivce**

Responsibility: save and read data from local datastore.

Collaborator: Datastore from react-native-local-mongodb.