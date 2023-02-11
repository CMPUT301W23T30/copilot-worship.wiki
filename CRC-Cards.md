# TODO : Discuss in detail how its gonna work with the dB 
### Draft 
# PLAYER
## Player 
| Responsibilities| Collaborators |
| :--- | :---: |
|Player information |Database|
|Player scores||
|Player QR Codes||

## PlayerActivity
| Responsibilities| Collaborators |
| :--- | :---: |
| Display Player Information | Player |
| Display Player scores||
| Player QR Codes||

# QR CODE
## QRCode
| Responsibilities| Collaborators |
| :--- | :---: |
| QR Hash| Camera |
| QR Code Scoring | Database |
| Mapping to Visual and human readable name ||
| Geo location ||
| Picture of Object QR Code from ||

## QRCodeActivity
| Responsibilities| Collaborators |
| :--- | :---: |
| Display QR Code | Camera |
| Display QR Code Scoring | Database |
| Display QR Code geolocation ||
|||
|||

> QUESTION?  Where are we displaying pictures of the QR Codes

# MAP
## Map

| Responsibilities| Collaborators |
| :--- | :---: |
| QR Code location and score| Database |
| Player who scanned QR Code? | |

## MapActiviy
| Responsibilities| Collaborators |
| :--- | :---: |
| QR Code location and score| Database |
| Player who scanned QR Code? | |
# DATABASE
## Db

| Responsibilities| Collaborators |
| :--- | :---: |
| Players | Player |
| Map Locations | Map |
| Player comments on QR codes | QR Code |
| QR Codes | |

> Note: we add QR Code here to make extending functionality easier I'm the future(should we keep this?)

# PHOTO
## Photo

| Responsibilities| Collaborators |
| :--- | :---: |
| Camera and pictures? ||
| Geo location Data ||
