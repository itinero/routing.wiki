The router db contains all data related to a routing network meaning it's geometry, topology and meta-data. On top of that it can also contain optimized versions of the network dedicated to specific routing profiles.

Loading raw data, OSM-data or a routing network from shapefiles, takes a while and is very inefficiënt. The router db can be use to prevent the need to reload the entire network from it's raw data. You can also filter the source data leaving only the data relevant for the routing profiles you need.

#### Load from raw data

The simplest way of creating a router db is to load raw data into it, in this case from an OSM-PBF file:

```csharp
// using Itinero;
// using Itinero.IO.Osm;
// using Itinero.Osm.Vehicles;

var routerDb = new RouterDb();
// load the raw osm data.
using (var stream = new FileInfo(@"/path/to/some/osmfile.osm.pbf").OpenRead())
{
    routerDb.LoadOsmData(stream, Vehicle.Car);
}
// write the routerdb to disk.
using (var stream = new FileInfo(@"/path/to/some/osmfile.routerdb").OpenWrite())
{
    routerDb.Serialize(stream);
}
```

To load a network that's provided in a shapefile, check the [[Shapefiles]] sample.

#### Contraction

To add an optimized version of the network you can call the _AddContracted_ extension method. This will add a contracted version of the network to the routing db and the router will automatically detect and use it when appropriate:
```csharp
routerDb.AddContracted(Vehicle.Car.Fastest());
```
The contraction can take a while depending on the size of your network and the profile used. You can contract a network at the same time as you're executing routing requests. Speed up of the routing calls will be immediate once contraction is finished.

#### Memory mapping

The router db can use a form of memory mapping right from the start or after data has been written to disk. A memory mapped router db will use the memory map to store all of it's data, partly in RAM, partly on disk. To create a router db with a memory map just pass the memory map in the constructor:

```csharp
var memoryMap = new MemoryMapStream(stream);
var routerDb = new RouterDb(memoryMap);
```

Most of the time however most of your network will fit into RAM easily when processing the data but when using a mobile device or other low-resource environment you can tell the router db to not load everything just yet and load it on-demand. In this example, no cache means loading will be done only on-demand and no data will be kept in RAM except when using it:
```csharp
var routerDb = RouterDb.Deserialize(stream, RouterDbProfile.NoCache);
```

#### Serialization

Writing a router db to disk can be done at any time except while changing it. Most of the time this means during contraction or loading the network from a raw datasource. Writing can be done by just passing a seekable stream to it and it will start writing the data at the stream's current position. Writing all data to a new file:

```csharp
using (var stream = new FileInfo(@"/path/to/some/osmfile.routing").Open(
   FileMode.Create, FileAccess.ReadWrite))
{
   routerDb.Serialize(stream);
}
```

#### Meta data

A routing network always describes a certain region, the data has a source and an age. To store this meta-data there is a meta-property on the router db. It accepts key-value pairs and when serialized the meta-data is stored along with the rest of the data.

```csharp
routerDb.Meta.Add("source", "osm");
routerDb.Meta.Add("name", "Some Region in the world.");
```
