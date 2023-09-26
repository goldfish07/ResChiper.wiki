list of resources, dir or file that should not be obfuscated . These resources are excluded from the obfuscation process and will remain unchanged.

```text
whiteList = [ 
               // Whitelist rules (resource name to exclude)
               "*.R.raw.*",
               "*.R.drawable.ic_launcher",
               "*.R.string.google_api_key",

               // Whitelist rules (resource dir to exclude)
               "res/drawable", // drawable dir will not be obfuscated
               "res/raw", // raw dir will not be obfuscated but files inside res/raw will obfuscate

               // Whitelist rules (resource dir to exclude)
               "res/raw/*", // all files inside raw directory will not be obfuscated      
               "res/raw/success_tick.json" // success_tick.json file will not be obfuscated
    ]
```