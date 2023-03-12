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

### IDs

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
| usernameMyAccount | TextView | Account | displays your account name |
| passwordMyAccount | TextView | Account | displays email attached to account |
| closeButton | Button | Account | closes display |
| closeButton | Button | CodeSearch | closes display |
| codeList | ListView | CodeSearch | list view of codes |
| closeButton | Button | Leaderboard | closes display |
| playerRanking| TextView | LeaderBoard | shows the player's ranking of # of codes |
| codeRanking| TextView | LeaderBoard | shows the player's ranking of top-scoring code |
| playerSearchButton | Button | Leaderboard | makes listview show board by player |
| codeSearchButton | Button | Leaderboard | makes listview show board by code |
| leaderBoardList | ListView | Leaderboard | shows leaderboard as list |
| usernameField | EditText| NewAccount | holds username value |
| emailField| EditText | NewAccount | holds email value |
| submit | Button | NewAccount | submits new account |
| closeButton | Button | PlayerAccountSearch | closes display |
| accountNameList | ListView | PlayerAccountSearch | shows players in listview |
| closeButton | Button | CodeSearch | closes display |
| codeList | ListView | CodeSearch | shows codes in listview |
| closeButton | Button | PlayerScans | closes display |
| accountNameList | ListView | PlayerScans | shows players in listview |
