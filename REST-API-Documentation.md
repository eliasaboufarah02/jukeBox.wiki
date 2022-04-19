## 1. Verify App is running
| RequestType | Endpoints | Method Description | Inputs | Status Code |
|-------------|-----------|--------------------|--------|-------------|
| GET | / | Get response of "Hello World!" verifying that the app on Heroku is running now. | No inputs | 200 |

## 2. Find by Setting Id

| RequestType | Endpoints | Method Description | Inputs | Status Code |
|-------------|-----------|--------------------|--------|-------------|
| GET | /api/jukebox/findBySettingId or /api/jukebox/findBySettingId/ | Get a paginated list of juke boxes that support a given setting id. | @RequestParam String **settingId**,  @RequestParam(defaultValue = "0") String **offset**, @RequestParam(defaultValue = "NotSet") String **limit**, @RequestParam(defaultValue = "-1") String **model** | 200 |
