Here's a bunch of random notes on how to do stuff with the USD python api

### Windows file paths
Backslashes in file paths are the devil's work. Make sure any incoming file paths are marked as raw

`usdpath = r'c:\path\to\my\usdfile.usda'`

or preferably only ever deal with forward slashes.

`usdpath = 'c:/path/to/my/usdfile.usda'`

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
which is all very nice, expect that this ```layer = clips.GetClipManifestAssetPath().resolvedPath``` reports back the incorrect layer name. working on that.


### Payloads
Get info about payloads on a prim

API access to payloads seems incomplete. You can author them, but not read them. The docs have this delightful nugget:
```
There is currently no facility for listing the currently authored payloads on a prim...
the problem is somewhat ill-defined, and requires some thought.
```
okay, then.

```
from pxr import Usd, Sdf, Ar

usdfile = '/path/to/usdfile.usd'
stage = Usd.Stage.Open(usdfile)

for prim in stage.Traverse():
    print(prim.GetPath())
    
    if prim.HasPayload():
        print 'payloads'.center(40, '-')
        # this is apparently hacky, but it works, yah?
        # https://groups.google.com/d/msg/usd-interest/s4AM0v60uBI/q-okjU2RCAAJ
        payloads = prim.GetMetadata("payload")
        # so there's lots of lists
        for x in dir(payloads):
            if x.endswith('Items'):
                print x, getattr(payloads, x)
        
        for payload in payloads.appendedItems:
            pathToResolve = payload.assetPath
            print 'assetPath:', pathToResolve
            primSpec = prim.GetPrimStack()[0]
            # get the layer from the prim
            anchorPath = primSpec.layer.identifier
            
            with Ar.ResolverContextBinder(stage.GetPathResolverContext()):
                resolver = Ar.GetResolver()
                # relative to layer path?
                pathToResolve = resolver.AnchorRelativePath(anchorPath, pathToResolve)
                print 'pathToResolve', pathToResolve
```