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

Responsibility: get approximate street address from longitude and latitude

**CoordinateInfo.js**

Responsbility: Views for date located, longitude,and latitude

**LocationFormInputs.js**

Responsibility: views for the location form

**LocationBottomTabNav.js**

Collaborator: Locations.js

Collaborator: NewLocation.js

Responsibility: Create the bottom tab buttons for locations and new location.

**Map.js**

Collaborator: Mapview{Marker, PROVIDER_GOOGLE} from react-native-maps.

Responsibility: display maps

### Screens

**EditLocation.js**

Collaborator: CoordinateInfo

Collaborator: ApproximateAddress

Collaborator: LocationService

Responsibility: edit or delete a location

**Locations.js**

Collaborator: Map.js

Collaborator: LocationService.js

Responsibility: set name, notes, latitude, longitude, and location ID for a selected location. Clear a selected location when deselecting a marker.

**NewLocation.js**

Collaborator: CoordinateInfo

Collaborator: ApproximateAddress

Collaborator: LocationFormInputs

Collaborator: LocationService

Collaborator: Locations

Collaborator: Map

Responsibility: get the latitude and longitude for a new location and get the time that the location was marked. Set the location name, notes, and approximate address. If a location was already saved then display an error.

**PermissionsPrompt.js**

Responsibility: getpermission to use device’s fine location.

Collaborator: PermissionsAndroid from “react-native”

### Styles
**global.js**

Responsibility: this creates a stylesheet. Collaborator:{stylesheet} from react-native.

### Models
**Location.js**

Responsibility: this exports a class called Location that contains a constructor for a note’s name, notes, longitude, latitude, date, and approxAddress. Collaborator: no imports, but exports to LocationBottomTabNav

### Services
**LocationService.js, class LocationSerivce**

Responsibility: save and read data from MongoDB.

Collaborator: Datastore from react-native-local-mongodb.