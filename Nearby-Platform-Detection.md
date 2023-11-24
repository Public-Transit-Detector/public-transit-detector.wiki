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

The raw stops had an original size of 3.7 MB. After extraction, 2.3 MB remain when stop names are included, 1.5 MB without names. For statically included files this is a rather large file size. As the CSV data still includes duplicate data in form of similar stop names, ids and coordinates, it is well suited for compression. This was accomplished using the pako library, which uses the loss-free Deflate compression algorithm. This reduced the file sizes to 0.55 MB with stop names and 0.393 MB without names.