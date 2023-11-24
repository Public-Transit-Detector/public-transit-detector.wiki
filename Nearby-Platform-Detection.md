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