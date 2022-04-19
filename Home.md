Welcome to the jukeBox Api wiki!
###  To Clone The Repository
`git clone https://github.com/eliasaboufarah02/jukeBox.git`
### End Points
[REST API Endpoints](https://github.com/eliasaboufarah02/jukeBox/wiki/REST-API-Documentation)
### Heroku Hosting
The REST API is already hosted on Heroku: [API is hosted here](https://jukebox-backend-g7g.herokuapp.com) and can be accessed at `https://jukebox-backend-g7g.herokuapp.com` with requests that follow the guidelines set forth on the [Rest API Documentation page](https://github.com/eliasaboufarah02/jukeBox/wiki/REST-API-Documentation). 

(Please allow Heroku a moment at the first GET request while Heroku starts the Application. After the first call, latency and wait time will drop significantly.)
### Project Configuration
The project repository has been set up using Gradle and Spring Boot.
### User Testing of API
You can test the API through PostMan:
Setup a GET Request with the desired parameters and the link should look something like the following: 

`https://jukebox-backend-g7g.herokuapp.com/api/jukebox/findBySettingId?settingId=86506865-f971-496e-9b90-75994f251459&model=fusion&limit=2&offset=1`

Expect an output with the following JSON format:

``` 
[
    {
        "id": "5ca94a8a75c231bb18715112",
        "model": "fusion",
        "components": [
            "amplifier",
            "led_panel"
        ]
    },
    {
        "id": "5ca94a8a3227b0a360f41078",
        "model": "fusion",
        "components": []
    }
]
