# Collections
- Players
   - username [document]
     - PlayerInfo [collection]
         - email [document]
         - number [document]
     - QRCodes [collection]
       - hash [ document ]
          - Comments [collection]
             - comment[n] [documents] Where [n] is the current number of the comment
         
- QRCodes
   - hash [document]
      - QRInfo [collection]
         - geolocation 
         - picture
         - score
      - Players [collection]
         - user[n] [documents]
 