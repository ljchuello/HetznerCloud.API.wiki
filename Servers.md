Servers are virtual machines that can be provisioned.

## Get all Servers

Returns all existing Server objects

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

// Get All
List<Server> list = await hetznerCloudClient.Server.Get();
```

## Get a Server

Returns a specific Server object. The Server must exist inside the Project

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

long serverId = 39447794;

// Get One
Server server = await hetznerCloudClient.Server.Get(serverId);
```