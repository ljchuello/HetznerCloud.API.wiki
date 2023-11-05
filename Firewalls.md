Firewalls can limit the network access to or from your resources.

- When applying a firewall with no in rule all inbound traffic will be dropped. The default for in is DROP.
- When applying a firewall with no out rule all outbound traffic will be accepted. The default for out is ACCEPT.

## Get all Firewalls

Returns all Firewall objects.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

List<Firewall> list = await hetznerCloudClient.Firewall.Get();
```

## Get a Firewall

Gets a specific Firewall object.

```csharp
HetznerCloudClient hetznerCloudClient = new HetznerCloudClient("apiKey");

Firewall firewall = await hetznerCloudClient.Firewall.Get(1012861);
```

### JSON
```json
{
    "firewall": {
        "id": 1012861,
        "name": "Firewall-CyberPanel",
        "labels": {},
        "created": "2023-08-13T01:27:53.836106+00:00",
        "rules": [
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "22",
                "source_ips": [
                    "181.198.182.11/32"
                ],
                "destination_ips": [],
                "description": "xD"
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "8090",
                "source_ips": [
                    "181.198.182.11/32"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "80",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "443",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "21",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "25",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "587",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "465",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "110",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "143",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "993",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "udp",
                "port": "53",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "53",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "40110-40210",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "995",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "udp",
                "port": "443",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "in",
                "protocol": "tcp",
                "port": "2053",
                "source_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "destination_ips": [],
                "description": null
            },
            {
                "direction": "out",
                "protocol": "tcp",
                "port": "any",
                "source_ips": [],
                "destination_ips": [
                    "0.0.0.0/0",
                    "::/0"
                ],
                "description": null
            },
            {
                "direction": "out",
                "protocol": "tcp",
                "port": "50-100",
                "source_ips": [],
                "destination_ips": [
                    "200.44.32.12/32"
                ],
                "description": null
            }
        ],
        "applied_to": [
            {
                "type": "server",
                "server": {
                    "id": 38976603
                }
            }
        ]
    }
}
```