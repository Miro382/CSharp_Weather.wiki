City locator is for receiving longtitude, latitude by city name.

City locator is using Nominatim.

http://wiki.openstreetmap.org/wiki/Nominatim

Data from Nominatim is under: Data © OpenStreetMap contributors, ODbL 1.0. http://www.openstreetmap.org/copyright

You can use it for commercial use. But you need add attribution to open street map.
http://www.openstreetmap.org/copyright

### Example: 
            CityLocator cityloc = new CityLocator();
            cityloc.GetGeoCoordByCityName("Košice");

### Functions:

**bool GetGeoCoordByCityName(string CityName)** = Get lon,lat by city name <br>
**bool GetGeoCoordByCityName(string CityName, string Country)** = Get lon,lat by city name and country (better results) <br>
**bool GetGeoCoordByCityNameEmail(string CityName,string Email)** = Get lon,lat by city name (with Email) <br>
**bool GetGeoCoordByCityNameEmail(string CityName,string Country, string Email)** = Get lon,lat by city name and country (better result) (with Email) <br>
**string GetCountry()** = Return your Country English name <br>


Email attribute:         
> If you are making large numbers of request please include a valid email address or alternatively include your email address as part of the User-Agent string.
>         This information will be kept confidential and only used to contact you in the event of a problem, see Usage Policy for more details.