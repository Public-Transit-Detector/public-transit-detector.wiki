# Single Point GPS Implementation

The current implementation of the nearby platform detection uses a single pair of coordinates per platform calculate the distance to platforms. The stops passed in need to match the following interface.

```ts
export interface Stop {
    id: string;
    location: GeoLocation;
}

export interface GeoLocation {
    latitude: number;
    longitude: number;
    altitude?: number;
}
```

## Data

The sample data used for this is based on a dataset provided by the VRR on [OpenData ÖPNV](https://www.opendata-oepnv.de/ht/de/organisation/verkehrsverbuende/vrr/startseite?tx_vrrkit_view%5Baction%5D=details&tx_vrrkit_view%5Bcontroller%5D=View&tx_vrrkit_view%5Bdataset_name%5D=soll-fahrplandaten-vrr&cHash=02c1406b5f625dd48a64d0dd29805e2c). The original dataset contains the public transit schedule in the VRR area and at its borders at the state of September 2023. Using the `transformRawStops.ts` script the relevant information, more concretely the stop id, the coordinates, the altitude, the parent station and the name were extracted and saved using the comparetively easy parsable, but space saving csv format.

The raw stops had an original size of 3.7 MB. After extraction, 2.3 MB remain when stop names are included, 1.5 MB without names. For statically included files this is a rather large file size. As the CSV data still includes duplicate data in form of similar stop names, ids and coordinates, it is well suited for compression. This was accomplished using the [pako](https://www.npmjs.com/package/pako) library, which uses the loss-free Deflate compression algorithm. This reduced the file sizes to 0.55 MB with stop names and 0.393 MB without names.

## Analysis Algorithm

The single point gps implementation algorithm at the current point of time is quite trivial. When receiving an updated location, the algorithm will calculate the distance to each platform and sort them accordingly. The distance calculated by the [geolib](https://www.npmjs.com/package/geolib) that uses spherical calculations to determine the distance.

## Demo Application

To test the application in real life conditions a demo application was built using [Ionic](https://ionicframework.com) and [React](https://react.dev). The application retrieves location information using the Geolocation API of the browser and Native APIs on iOS devices. It also uses the VRR stops as sample data. The location data and the VRR stops are then passed to the location analysis algorithm. The location and the analysis result are then displayed on the screen.

<img src="https://github.com/Oeffis/location-analyser/assets/25803754/f099ed77-fbf9-4750-b91a-89cbe5a06710" width="25%"/>

## Tests

In the tests made using the demo application, the application often was alternating on the choice of the closest platform, when not exactly at the location of the coordinates associated with the platform in the dataset. This could also be observed when not moving at all. This behaviour can be explained using two reasons. During the tests the accuracy reported by the location API itself was usually less accurate than 4m, in buildings worse. Additionally when not exactly at the associated coordinates, but further down the platform multiple platforms have similar distances to the device. This way the inaccuracy required to flip from one 'closes platform' to the other is smaller than if the platforms are considered an area in total.

# BLE Beacons

Aside from using satellite based positioning services, Bluetooth Low Energy (BLE) beacons are another possibility to detect proximity. Each beacon sends out a unique identifier, which is assigned to a location of interest within the reading application. The presence and the strengths of the bluetooth signals can then be used to detect the proximity and distance to the locations of interest. If this form of detecting proximity to platforms could be used, the energy consumption or the accuracy of the detection could be improved.

## Data
Through previous usage of the VRR App it was known, that BLE beacons were installed on some vehicles in the VRR area. By decompiling the VRR App a binary file was found, that also included an association of platforms to BLE beacons. Although, the parsing of the file and the combination with the existing extracted platforms resulted in a third of the beacons being assignable to platforms. Additionally the third of the beacons matched accounted only for 0.81% of the platforms. So even if all beacons were matched, only 2.4% of platforms could be detected using BLE. As the time for this project is limited the further implementation based on BLE Beacons was therefore halted.


# Platform Area Implementation

As described in the "Test" section of the single point implementation, one major factor causing inaccuracies were the little difference in distance when the device was not immediately at the coordinates assigned to the platform. The consequent approach to tackle this is to treat the platform location as an area. This way, even with GPS drift the distance difference between the platform the user is actually on and other nearby platforms will be smaller.

## Data

The OpenStreetMap project is an open source project to create open source cartographic material along with additional meta information, including area-style location information for platforms. The OpenStreetMap Platform includes an "Area"-Object called for the VRR that, using various queryable relationships can be used to get all the platforms within the area. 

Initially an approach to fetch that data using the OSM Api was followed, however due to the amount of data the API locked out the client. Therefore a snapshot of OSM data for North Rhine Westfalia was downloaded. As the file was 14.81 GB in total, all the included XML couldn't be parsed at once. So scripts to filter out the relevant data textually were created. Unfortunately in the time given the transformation of the data into a suitable form couldn't be completed. As this approach is not only promising for the platform detection, but also for the onboard train detection it might be revisited at a later point of time.

