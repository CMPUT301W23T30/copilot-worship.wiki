# TODO : Discuss in detail how its gonna work with the dB 

### Draft 

# PLAYER
## Player 
| Responsibilities| Collaborators |
| :--- | :---: |
|Manage Player information |Database|
|Manage Player scores||
|Manage Player QR Codes||

## PlayerActivity
| Responsibilities| Collaborators |
| :--- | :---: |
| Display Player Information | PlayerController |
| Display Player scores||
| Display Player QR Codes||

## PlayerAdapter
| Responsibilities| Collaborators |
| :--- | :---: |
| Notify PlayerActivity (UI) of Changes to Player | Player |
|| PlayerActivity|
|| Db|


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
| Display QR Code | Player |
| Display QR Code Scoring | QRCode |
| Display QR Code geolocation ||
| Display Fragment to add comments to QR Codes | |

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
| Display QR Code location and score| Map |
| Display Player who scanned QR Code? | |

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

## PhotoActivity 
| Responsibilities| Collaborators |
| :--- | :---: |
| Display Camera Options before (or during? IDK how cams work) taking  picture ||
