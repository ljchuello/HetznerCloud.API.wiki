The images are blueprints for your VM disks. They can be of different types: system images, snapshot images, or backup images.

## Get all Images
Returns all Image objects.
```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

List<Image> listImage = await hetznerCloudClient.Image.Get();
```

## Get an Image
Returns a specific Image object.
```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

Image image = await hetznerCloudClient.Image.Get(123);
```