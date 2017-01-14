Mono library libgdiplus for *nix not supported png images 48 and 64 bpp.
SuperCell badges image is 64bpp format.

### WorkAround
use manual edited images, put in path:
````
<Application root path>/data/assets/images/informerDefaultBadges.png
````

from Mono source:
> PNG images with 48bpp, 64bpp aren't supported by libgdiplus

 
[see Mono BugTrack](http://bugzilla.ximian.com/show_bug.cgi?id=80693)