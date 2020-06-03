Here's a bunch of random notes on how to do stuff with the USD python api

### Windows file paths
Backslashes in file paths are the devil's work. Make sure any incoming file paths are marked as raw
`usdpath = r'c:\path\to\my\usdfile.usda'`
or preferably only ever deal with forward slashes.
