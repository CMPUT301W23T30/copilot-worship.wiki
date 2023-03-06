# Collections
- Players
   - username [document]
         - username [attribute]
         - email [attribute]
         - number [attribute]
     - QRCodes [collection]
       - hash [ document ]
          - hash [ attribute]
          - Comments [collection] # Unimplemented yet
             - comment[n] [documents] Where [n] is the current number of the comment
         
- QRCodes
   - hash [document]
      - hash [attribute]
      - location [attribute]
      - picture [attribute] #Unimplemented
      - score [attribute]
      - Players [collection]
         - username [document]
            - username [attribute]
 