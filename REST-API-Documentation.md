## 1. Find by Setting Id

| RequestType | Endpoints | Method Description | Inputs |
|-------------|-----------|--------------------|--------|
| GET | /api/jukebox/findBySettingId or /api/jukebox/findBySettingId/ | Get a paginated list of juke boxes that support a given setting id. | @RequestParam String **settingId**,  @RequestParam(defaultValue = "0") String **offset**, @RequestParam(defaultValue = "NotSet") String **limit**, @RequestParam(defaultValue = "-1") String **model** | 
