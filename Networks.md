Networks is a private networks feature. These Networks are optional and they coexist with the public network that every Server has by default.

They allow Servers to talk to each other over a dedicated network interface using private IP addresses not available publicly.

The IP addresses are allocated and managed via the API, they must conform to [RFC1918](https://tools.ietf.org/html/rfc1918#section-3) standard. IPs and network interfaces defined under Networks do not provide public internet connectivity, you will need to use the already existing public network interface for that.

Each network has a user selected `ip_range` which defines all available IP addresses which can be used for Subnets within the Network.

To assign individual IPs to Servers you will need to create Network Subnets, described below.

Currently Networks support IPv4 only.

## Get all Networks

Gets all existing networks that you have available.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

List<Network> list = await hetznerCloudClient.Network.Get();
```

## Get a Network

Gets a specific network object.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

long networkId = 3545643;

Network network = await hetznerCloudClient.Network.Get(networkId);
```

## Create a Network

Creates a network with the specified ip_range.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

Network network = await hetznerCloudClient.Network.Create("network-name", "192.168.0.0/16");
```