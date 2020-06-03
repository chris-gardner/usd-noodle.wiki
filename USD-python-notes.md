Here's a bunch of random notes on how to do stuff with the USD python api

### Windows file paths
Backslashes in file paths are the devil's work. Make sure any incoming file paths are marked as raw

`usdpath = r'c:\path\to\my\usdfile.usda'`

or preferably only ever deal with forward slashes.

### Looping over prims
Simple one - Open a usd file, loop over all the prims, print the prim path
```
from pxr import Usd

usdfile = '/path/to/usdfile.usd'
stage = Usd.Stage.Open(usdfile)

for prim in stage.Traverse():
    print(prim.GetPath())
```


### Variants
List the variants available on a prim, and the current variant
```
from pxr import Usd

usdfile = '/path/to/usdfile.usd'
stage = Usd.Stage.Open(usdfile)

for prim in stage.Traverse():
    print(prim.GetPath())

    # does this prim have variant sets?
    if prim.HasVariantSets():
        print 'variantsets'.center(30, '-')
        
        # list all the variant sets avalable on this prim
        sets = prim.GetVariantSets()
        
        # you can't iterate over the sets.
        # you have to get the name and do a GetVariantSet(<<set name>>)
        # TypeError: 'VariantSets' object is not iterable
        # maybe USD 20?
        for varset in sets.GetNames():
            print 'variant set name:', varset
            # get the variant set by name
            thisvarset = prim.GetVariantSet(varset)
            
            # the available variants
            print thisvarset.GetVariantNames()
            # the current variant
            print thisvarset.GetVariantSelection()

```

### Clips
Get info about clips on a prim
```
from pxr import Usd, Sdf, Ar

usdfile = '/path/to/usdfile.usd'
stage = Usd.Stage.Open(usdfile)

for prim in stage.Traverse():
    print(prim.GetPath())

    # gotta get a clip on each prim and then test it for paths?
    # this is weird, but then this is USD
    clips = Usd.ClipsAPI(prim)
    if clips.GetClipAssetPaths():
        print 'CLIPS'.center(30, '-')
        # dict of clip info. full of everything
        # key is the clip *name*
        print clips.GetClips()
        # this is a good one - resolved asset paths too
        for path in clips.GetClipAssetPaths():
            print 'relative path', path
            print 'full path', path.resolvedPath
```

