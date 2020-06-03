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


