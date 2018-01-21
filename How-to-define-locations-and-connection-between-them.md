### Locations
Defining locations is easy, we just have to go to the Locations section (LTX) and add a new location this way:
```
\0
Welcome to your first adventure.
\1
You are in the park.
\2
You are beside the lake.
\3
You are by a large carousel.
```

We can add as many locations as we want, but never leave a gap in the location numbers (do not write  \7 and then \9).

Also, it's very recommended that in DEF section (defines) we add a line like this per each location:

```
#define loc lIntro 0
#define loc lPark 1
#define loc lLake 2
#define loc lCarousel 3
```

That way, every time we have to reference the park location later, instead of by its number (1) we can referece it by lPark, which is easier to remember.

### Connections

To connect the locations, we have to go to CNX section (connections), and write something like this:

```
\lIntro

\lPark
NORTH lLake
EAST lCarousel

\lLake
SOUTH lPark

\lCarousel
WEST lPark
```

This we location 0 (lIntro) has no exits, from location 1 (lPark) north leads location 2 (lLake) and EAST leads to location 3 (lCrousel), from location 2 (lLake) south leads to location 1 (lPark), and from location 3 (lCarousel)  west leads to location 1 (lPark). Please notice you have to specify every connection in both directions, so it's not enough saying that from location 1 north leads to location 2 to make south lead to location 1 from location 2, you have to clearly specify that.

Connections can be specified by numbers, o by labels, those we created in the DEF section.