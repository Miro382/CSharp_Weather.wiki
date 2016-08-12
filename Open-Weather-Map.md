[Open Weather Map](http://openweathermap.org/) is service for receive weather.

***

### Example:

using CSharp_Weather;

    public partial class Form1 : Form
    {

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            
            Weather weather = new Weather("1234567891011121314151617, Weather.Fahrenheit);
            weather.SetLanguage("en",true);
            if(weather.GetWeather(weather.GetCountry()))
            {
                if(weather.GetWeatherIsSuccessful())
                {
                    label2.Text = weather.weatherinfo.Temperature +weather.UnitSymbol();
                    label4.Text = weather.weatherinfo.Humidity + " " + weather.weatherinfo.HumidityUnit;
                    label6.Text = weather.weatherinfo.WindSpeed;
                    label8.Text = weather.weatherinfo.Pressure + " " + weather.weatherinfo.PressureUnit;
                    label10.Text = weather.weatherinfo.CityName + "  ( " + weather.weatherinfo.CountryCode+" )";
                }
            }

        }
    }




### Functions:

**bool GetWeather(string CityName)** = loads weather by city name<br>
**bool GetWeather(float Latitude, float Longtitude)** = loads weather by geographic coordinates.<br>
**bool GetWeather(int CityID)**  = loads weather by city ID<br>

**string UnitSymbol()** = return unit symbol<br>
**string GetCountry()** = return current pc Country English name<br>
_//You may use: weather.GetWeather(weather.GetCountry()) = return capital city weather of your country_<br>

**bool GetWeatherIsSuccessful()** = return true if is successful<br>
**string GetCountry()** = Return Country English name <br>

**void SetLanguage(string CountryCode,bool SetCustomLanguage)** = Set language<br>