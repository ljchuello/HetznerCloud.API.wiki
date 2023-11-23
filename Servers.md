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

## Create a Server (Simple)

Creates a new Server. Returns preliminary information about the Server as well as an Action that covers progress of creation.

Creating a server is pretty straightforward. We can specify the basics like name, image, location, or get more detailed, indicating whether we'll enable IPv4, IPv6, or specifying if it'll be within a private network. We can set SSH keys, decide if it should be associated with a volume, or even kick off a startup script using [Cloud config](https://community.hetzner.com/tutorials/basic-cloud-config).

The minimum required to create the server is the [location](https://github.com/ljchuello/HetznerCloud.Api/wiki/Location), the [image](https://github.com/ljchuello/HetznerCloud.Api/wiki/Image), the server name, and the [server type](https://github.com/ljchuello/HetznerCloud.Api/wiki/Servers-Types)

In this example, we'll specify the minimum to create a server.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

long locationId = 4; // ID or name of Location to create Server in (must not be used together with datacenter)
long imageId = 45557056; // ID or name of the Image the Server is created from
string name = "name-example"; // Name of the Server to create (must be unique per Project and a valid hostname as per RFC 1123)
long serverTypeId = 22; // ID or name of the Image the Server is created from

Server server = await hetznerCloudClient.Server.Create(locationId, imageId, name, serverTypeId);
```

Additionally, the [eDataCenter](https://github.com/ljchuello/HetznerCloud.Api/wiki/Datacenter#edatacenter) enum has been created, aiming to standardize resource creation throughout the Hetzner environment. It can be used for server creation as follows

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

eDataCenter eDataCenter = eDataCenter.ash; // Enum for the data center where it will be created
long imageId = 45557056; // ID or name of the Image the Server is created from
string name = "name-example"; // Name of the Server to create (must be unique per Project and a valid hostname as per RFC 1123)
long serverTypeId = 22; // ID or name of the Image the Server is created from

Server server = await hetznerCloudClient.Server.Create(eDataCenter, imageId, name, serverTypeId);
```