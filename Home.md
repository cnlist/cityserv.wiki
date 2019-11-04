# CityServ
### search cities in Russia by names

***

## API
GET /search/city/name/{namePart}
### result JSON
{
cityId: long,
cityName: string,
countryName: string,
regionName: string
}