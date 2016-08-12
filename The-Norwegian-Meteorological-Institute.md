[The Norwegian Meteorological Institute](met.no) is free for commercial use if you give attribution to them: [Licence](http://api.met.no/license_data.html)

***

### Example

using CSharp_Weather;
using System;
using System.Windows.Forms;

namespace WeatherApplication
{

    public partial class Form1 : Form
    {

        public Form1()
        {
            InitializeComponent();
        }


        private void Form1_Load(object sender, EventArgs e)
        {

            CityLocator cityloc = new CityLocator();
            cityloc.GetGeoCoordByCityName("Michalovce");

            WeatherMET weather = new WeatherMET();
            if(weather.GetWeatherData(cityloc.Latitude,cityloc.Longtitude))
            {
                pictureBox1.Image = weather.GetIcon(0);

                label2.Text = weather.weatherinfo.Temperature + "°C";
                label4.Text = weather.weatherinfo.Humidity + " " + weather.weatherinfo.HumidityUnit;
                label6.Text = weather.weatherinfo.WindSpeed;
                label8.Text = weather.weatherinfo.Pressure + " " + weather.weatherinfo.PressureUnit;
                label10.Text = cityloc.PlaceDisplayName;
            }
            
        }


    }
}

