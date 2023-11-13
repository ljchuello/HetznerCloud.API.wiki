## Get all Actions for a Network

Returns all Action objects for a Network.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

long netowrkId = 100051962;

List<Action> list = await hetznerCloudClient.NetworkAction.GetAllActions(netowrkId);
```

## Get an Action for a Network

Returns a specific Action for a Network.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");
             
long networkId = 100051962;
long actionId = 1236866267;

Action action = await hetznerCloudClient.NetworkAction.GetAction(networkId, actionId);
```

## Get all Actions

Returns all Action objects.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

List<Action> list = await hetznerCloudClient.NetworkAction.GetAllActions();
```

## Get an Action

Returns a specific Action.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

long actionId = 1236866267;

Action action = await hetznerCloudClient.NetworkAction.GetAction(actionId);
```