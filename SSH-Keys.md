SSH keys are public keys you provide to the cloud system. They can be injected into Servers at creation time. We highly recommend that you use keys instead of passwords to manage your Servers.

## Get all SSH keys

Returns all SSH key objects.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

List<SshKey> list = await hetznerCloudClient.SshKey.Get();
```

## Get a SSH key

Returns a specific SSH key object.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("ApiKey");

long sshKeyId = 13121954;

SshKey sshKey = await hetznerCloudClient.SshKey.Get(sshKeyId);
```
