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
│   │   │   ├── 
│   │   │   ├── 
│   │   ├── http/
│   │   │   ├── Connectable
│   │   │   ├── Proxy
│   ├── nbproject/
├── README.md

```
### Packages
* **http**
  1. _Connectable_: interface to set proxy and test a connection.
  2. _Proxy_: implements _Connectable_ and stores proxy data.

* **gui**
