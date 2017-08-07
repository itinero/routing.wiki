By default Itinero works with OSM data but it's perfectly capable of handling other data. Think closed alternatives like TomTom MultiNet or HERE but there are also several open datasets out there most of them managed by local governments. Most of these datasets are available as shapefile and can be loaded using Itinero.IO.Shape.

## RouterDb from Shapefile

This is an example of loading data from a shapefile into a router db. We are using an open dataset from the Dutch government called 'NWB', the 'national road registry'. We can't include samples for MultiNet or HERE because we're not sure we are allowed to do this.

#### Vehicle definition

First of all make sure to convert your shapefile to use WGS84. After that, the most important part is creating a vehicle definition that describes the attributes in the shapefile in such a way that Itinero knows how to handle the data. An example vehicle profile:

```csharp
    /// <summary>
    /// A vehicle profile for NWB-based shapefiles.
    /// </summary>
    public class Car : Vehicle
    {
        /// <summary>
        /// Gets the unique name.
        /// </summary>
        public override string UniqueName
        {
            get
            {
                return "NWB.Car";
            }
        }

        /// <summary>
        /// Gets the vehicle types.
        /// </summary>
        public override List<string> VehicleTypes
        {
            get
            {
                return new List<string>(new[] { "motor_vehicle", "car" });
            }
        }

        /// <summary>
        /// Returns true if an attribute with the given key is relevant for the profile.
        /// </summary>
        public override bool IsRelevantForProfile(string key)
        {
            return key == "BST_CODE" || 
                key == "BAANSUBSRT" ||
                key == "RIJRICHTNG" ||
                key == "WEGBEHSRT" ||
                key == "HECTO_LTTR";
        }

        /// <summary>
        /// Returns the maximum speed.
        /// </summary>
        /// <returns></returns>
        public override float MaxSpeed()
        {
            return 130;
        }

        /// <summary>
        /// Returns the minimum speed.
        /// </summary>
        /// <returns></returns>
        public override float MinSpeed()
        {
            return 5;
        }

        /// <summary>
        /// Returns the probable speed.
        /// </summary>
        public override float ProbableSpeed(IAttributeCollection tags)
        {
            string highwayType;
            if (tags.TryGetValue("BAANSUBSRT", out highwayType))
            {
                switch (highwayType)
                {
                    case "BVD":
                        return 50;
                    case "AF":
                    case "OP":
                        return 70;
                    case "HR":
                        return 120;
                    default:
                        return 70;
                }
            }
            return 0;
        }

        /// <summary>
        /// Returns true if the edge is oneway forward, false if backward, null if bidirectional.
        /// </summary>
        protected override bool? IsOneWay(IAttributeCollection tags)
        {
            string oneway;
            if (tags.TryGetValue("RIJRICHTNG", out oneway))
            {
                if (oneway == "H")
                {
                    return true;
                }
                else if (oneway == "T")
                {
                    return false;
                }
            }
            return null;
        }
    }
```

You will need to create the same kind of profile for your own dataset, telling Itinero what to do and how to load the data.

#### Loading the data

Once this is done you can use the profile to create routerdb as follows:

```csharp
// create a new router db and load the shapefile.
var vehicle = new Car(); // load data for the car profile.
var routerDb = new RouterDb(EdgeDataSerializer.MAX_DISTANCE);
routerDb.LoadFromShape("/path/to/shape/", "wegvakken.shp", 
  "JTE_ID_BEG",  "JTE_ID_END", vehicle);

// write the router db to disk for later use.
routerDb.Serialize("nwb.routerdb");
```

## RouterDb to Shapefile

If for whatever reason you want to go in the opposite direction there is also an extension method in ```Itinero.IO.Shape``` to write a routerdb as a shapefile. To write a shapefile with support for car, bicycle and pedestrian just do:

```csharp
var profiles = new Profile[] {
  routerDb.GetSupportedProfile("car"),
  routerDb.GetSupportedProfile("bicycle"),
  routerDb.GetSupportedProfile("pedestrian")
};
routerDb.WriteToShape("shapefile", profiles);
```
