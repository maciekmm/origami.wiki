# Geometry mapping (crease pattern <-> triangulation <-> faces)

What we came up with to-date:

* We should play with faces, not geometries, as they allow us to access the verrtexes by-hand.
* There is only Face3 in three.js. To represent FaceN we need to triangulate.
* To handle one face on a crease pattern (FaceN), we should have our own object storing the 
faces (we don't need / should not play with nested geometries) 

