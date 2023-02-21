### Colour Scheme
**Background :** #ccd0da

**Text :** #000

**Button Background :** #000

**Button Text :** #9ca0b0

### Icons
**Path :** app -> res -> drawable

**Leaderboard Button :** Trophy.png

**Camera Button :** camera.pgn

**Home Button :** home.png

**Map Button :** map.png

**Settings Button :** setting.png

| ID | TYPE | VIEW | USE |
| -- | --- | ----- | --- |
| newCodeButton | ImageButton | TaskBar | takes user to camera to scan a new code |
| leaderBoardButton | ImageButton | TaskBar | takes user to LeaderBoard |
| homeButton | ImageButton | TaskBar | takes user to MainScreen |
| mapButton | ImageButton | TaskBar | takes user to Map |
| settingsButton | ImageButton | TaskBar | takes user to Account |
| accountButton | Button | MainScreen | takes user to Account |
| playerSearchButton | Button | MainScreen | takes user to PlayerAccountSearch |
| codeSearchButton | Button | MainScreen | takes user to CodeSearch |
| myCodesDisplay | ListView | MainScreen | displays user's scanned codes |
| codeTotal | TextView | MainScreen | display total # of scanned codes |
| pointTotal | TextView | MainScreen | display total # of points |
| nameField | TextView | BarqrCode | displays unique code name |
| pointsField | TextView | BarqrCode | displays the point value of code |
| commentField | EditText | BarqrCode | displays the editable comment |
| playerScansButton | Button | BarqrCode | takes user to list of players who scanned this code |
| myImage | ImageView | BarqrCode | displays image of surrounding area of code |
| barQRImage | ImageView | BarqrCode | displays unique BARQR image |
| addGeolocationButton | Button | BarqrCode | adds geolocation to code |
| closeButton | Button | BarqrCode | closes code screen |
| deleteCodeButton | Button | BarqrCode | deletes specific code |
| nameField | TextView | PlayerBarqrCode | displays unique code name |
| pointsField | TextView | PlayerBarqrCode | displays the point value of code |
| commentField | TextView | PlayerBarqrCode | displays the comment |
| playerScansButton | Button | PlayerBarqrCode | takes user to list of players who scanned this code |
| codeImage | ImageView | PlayerBarqrCode | displays image of surrounding area of code |
| barQRImage | ImageView | PlayerBarqrCode | displays unique BARQR image |
| geolocation | TextView | PlayerBarqrCode | displays Geolocation of code |
| closeButton | Button | PlayerBarqrCode | closes code screen |
| deleteCodeButton | Button | PlayerBarqrCode | deletes specific code |
| playerName | TextView | PlayerAccount | displays player's name |
| playerCodesDisplay | ListView | PlayerAccount | displays player's scanned codes |
| codeTotal | TextView | PlayerAccount | displays player's total # of scanned codes |
| pointTotal | TextView | PlayerAccount | displays player's total # of points |
| | | | |
