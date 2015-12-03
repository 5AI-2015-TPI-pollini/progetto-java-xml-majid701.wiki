# Abdul Weather Finder

## What is it?

It's a desktop program that allows a user to type in a name of a location and get a complete information about the current **weather** with a small forecast for the next days.

## Technologies used:
 * **Java**
 * **JavaFx**
 * **XML**
 * **XPath**
 * **Google Maps Geocoding Api**
 * **Wunderground Weather Api**

### Java
Java is used as the core language for all the programming structure.

### JavaFx
JavaFx is used to create the graphical user interface with SceneBuilder.

### XML
Xml is the format for all incoming and output data in the program.

### XPath
XPath is w3c standard used to easily navigate inside an xml document retrieving elements you need easily.

### Google Maps Geocoding Api
link: https://developers.google.com/maps/documentation/geocoding/intro 

Geocoding api is used to retrieve the coordinates of the location typed by the user.


### Wunderground Weather Api
link: http://www.wunderground.com/weather/api/

Wather api used to retrieve weather data of a location previously retrieved by the google maps geocoding api.

## Project Structure
Directory structure:
```
├── Abdul Weather Finder/
│   ├── build.xml
│   ├── manifest.mf
│   ├── src/meteo/
│   │   ├── gui/
│   │   │   ├── AbdulWeatherFinder 
│   │   │   ├── FXMLDocumetnConroller
│   │   │   ├── ProxyController
│   │   ├── http/
│   │   │   ├── Connectable
│   │   │   ├── Proxy
│   │   │   ├── IconDownloader
│   │   │   ├── MyUrlConnection
│   │   │   ├── XMLDownloader
│   │   ├── res/
│   │   │   ├── application.fxml
│   │   │   ├── proxy.fxml
│   │   ├── weather/
│   │   │   ├── Forecast
│   │   │   ├── WeatherState
│   │   ├── wunderground/
│   │   │   ├── Wunderground
│   │   ├── googlemaps/
│   │   │   ├── Geocode
│   │   │   ├── Address
│   │   │   ├── Coordinate
│   ├── nbproject/
├── README.md

```
### Packages
* **HTTP:**

  The http package contains all the classes needed to make http requests. A generic class **MyUrlConnection** makes a get request the specified url creating connection while **XMLDownloader, IconDownloader** extend the previous class downloading the XML file and parsing it with a **DOM PARSER**.
A proxy class is used to hold information about the proxy and testing a connection.


* **GUI:**

  Here are defined the proxy controller and the application controller with a main file that runs the program.


* **GOOGLE MAPS:**

  **Geocode** class takes an XML document and extracts content from it using XPath, creating an **Address** object containing the name of the location retrieved and its **Coordinates**.


* **RES:**

  Contains the fxml files describing the gui windows of the application.


* **WEATHER:**

  **WeatherState** class stores current weather information on a location and also a few days of **Forecast**.


* **WUNDERGROUND:**

  **Wunderground** used to extract content with XPath from an XML document previously retrieved through the api service. A weatherstate object is created.

### How it works?
The user types in a locations name, on another thread an http request is made to the google maps geocoding service retrieving the coordinates of the place. At this moment another http request is made to the wunderground weather api service adding latitude and longitude to the url. Finally the XML document retrieved is extracted showing the weather information to the user.

Proxy server can also be set including authentication if necessary.