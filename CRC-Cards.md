## Player 
| Responsibilities| Collaborators |
| :--- | :---: |
|Manage Player information |Database|
|Manage Player scores| Camera |
|Manage Player QR Codes| Map | 
|Takes pictures||
| View Map ||
| View Profiles ||

## QRCode
| Responsibilities| Collaborators |
| :--- | :---: |
| QR Hash| Camera |
| QR Code Scoring | Database |
| Mapping to Visual and human readable name ||
| Geo location ||
| Picture of Object QR Code from ||
| QR Comments ||


## Map

| Responsibilities| Collaborators |
| :--- | :---: |
| QR Code location and score| Database |


## Database

| Responsibilities| Collaborators |
| :--- | :---: |
| Stores Players and QR Codes | Player |
|Store Player comments on QR codes | Map |
| Store QR Codes| QR Code |
|Generate Leaderboard   | |

## Photo
| Responsibilities| Collaborators |
| :--- | :---: |
| Be Photo of Object/QR Code | Player|
| Manage Parsing Errors | QR Code |
|| Camera |

## Camera 
| Responsibilities| Collaborators |
| :--- | :---: |
| Take pictures of Location/Object QR is on|  Photo|
| Parse Errors | |

## Lens
| Responsibilities| Collaborators |
| :--- | :---: |
| Scans QR Codes| Player|
| Parse Errors | Photo |
| Ask User Preferences for Storing Geolocations and Pictures of Objects| QRCode |
| | Camera |

