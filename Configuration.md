### Configuration
It's possible to customize configuration using an appsettings.json file, like:

```
{
  "Sprocket": {
    "Paths": [ ".\\RaraAvis.Sprocket.Tests.dll" ],
    "SerializationFormat": "json"
  }
}
```

- Paths: Returns the paths to be used to get types for serialization and deserialization
- SerializationFormat: Format to serialize, possible values are _json_ using Newtonsoft library or _xml_ using DataContractSerializer, other values are possible customizing the serialization.
