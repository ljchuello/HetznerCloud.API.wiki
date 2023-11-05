Firewalls can limit the network access to or from your resources.

- When applying a firewall with no in rule all inbound traffic will be dropped. The default for in is DROP.
- When applying a firewall with no out rule all outbound traffic will be accepted. The default for out is ACCEPT.

## Apply to Resources

Applies one Firewall to multiple resources.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

// Get
Firewall firewall = await hetznerCloudClient.Firewall.Get(1012861);

long serverId = 38976603;

// Apply to resources
List<Action> listAcionAction = await hetznerCloudClient.FirewallAction.ApplyToResources(firewall.Id, serverId);
```

## Remove from Resources

Removes one Firewall from multiple resources.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

// Get
Firewall firewall = await hetznerCloudClient.Firewall.Get(1012861);

long serverId = 38976603;

// Remove from Resources
List<Action> listAcionAction = await hetznerCloudClient.FirewallAction.RemoveFromResources(firewall.Id, serverId);
```

## Get all Actions for a Firewall

Returns all Action objects for a Firewall.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

long firewallId = 1012861;

List<Action> list = await hetznerCloudClient.FirewallAction.GetAllActions(firewallId);
```

## Get an Action for a Firewall

Returns a specific Action for a Firewall.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");
             
long firewallId = 1012861;
long actionId = 1124587761;

Action action = await hetznerCloudClient.FirewallAction.GetAction(firewallId, actionId);
```

## Get all Actions

Returns all Action objects.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

List<Action> list = await hetznerCloudClient.FirewallAction.GetAllActions();
```

## Get an Action

Returns a specific Action.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

long actionId = 1124587761;

Action action = await hetznerCloudClient.FirewallAction.GetAction(actionId);
```