If you create an adapter, add the config JSON object and ideally all the needed external code here.

TODO: Consistency: Probably adapters should be put in Discussions instead: https://github.com/phiresky/ripgrep-all/discussions/categories/show-your-adapter Then they can be voted on, commented on etc.

## gron

The description of gron from its [homepage](https://github.com/tomnomnom/gron):
> gron transforms JSON into discrete assignments to make it easier to grep for what you want and see the absolute 'path' to it.

### Setup

1. Install gron as described in the project's [homepage](https://github.com/tomnomnom/gron#installation).
1. Add the following entry to `custom_adapters`:
   ```json
   {
       "args": [],
       "binary": "gron",
       "description": "Transform JSON into discrete JS assignments",
       "disabled_by_default": false,
       "extensions": ["json"],
       "match_only_by_mime": false,
       "mimetypes": ["application/json"],
       "name": "gron",
       "version": 1
   }
   ```

### Example Output

Result of `rga extensions config.json` with the `gron` adapter configured:

```txt
json.custom_adapters[0].extensions = [];
json.custom_adapters[0].extensions[0] = "json";
```

<details>
<summary>Contents of <code>config.json</code></summary>

```json
{
  "$schema": "./config.schema.json",
  "custom_adapters": [
    {
      "args": [],
      "binary": "gron",
      "description": "Transform JSON into discrete JS assignments",
      "disabled_by_default": false,
      "extensions": ["json"],
      "match_only_by_mime": false,
      "mimetypes": ["application/json"],
      "name": "gron",
      "version": 1
    }
  ]
}
```

</details>