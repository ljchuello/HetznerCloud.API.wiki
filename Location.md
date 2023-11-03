Datacenters are organized by Locations. Datacenters in the same Location are connected with very low latency links.

## Get all Locations
Returns all Location objects.
```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

// Get All
List<Location> listLocation = await hetznerCloudClient.Location.Get();
```

## Get a Location
Returns a specific Location object.
```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

// Set ID
long LocationId = 2;

// Get
Location location = await hetznerCloudClient.Location.Get(LocationId);
```

### JSON
```json
{
    "location": {
        "city": "Nuremberg",
        "country": "DE",
        "description": "Nuremberg DC Park 1",
        "id": 2,
        "latitude": 49.452102,
        "longitude": 11.076665,
        "name": "nbg1",
        "network_zone": "eu-central"
    }
}
```