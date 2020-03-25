A *database* represents information that has been organized in a way that it can be retrieved easily, usually amenable to getting *queried* to find particular items of interest.

## Relational Databases
The well established workhorse of database management systems are known as *Relational Databases*, and they have been around for decades. Relational databases are powerful tools that allow storing data in tables (think spreadsheets) that can be linked to one another based on some criteria. For example, rather than creating one table of actors and all the movies they were in, one creates a table of actors, a table of movies, and a *join table* linking the two together—this is where the term *Relational* comes in. Suffice it to say, complex data structures may require numerous tables and lengthy queries with lots of join tables to find the desired information, but depending on the information you stored, this can be very efficient.

## Graph Databases
As you can imagine, when data points are highly related, the number of *join tables* grows, and the information in those join tables exclusively [*metadata*](https://en.wikipedia.org/wiki/Metadata) which can be cumbersome and abstract to understand. In fact, the original TCF MYSQL database was primarily composed of metadata—like over 90%!

This may become untenable as data grows, so data design often involves matching the nature of the problem to well-fitting model. Considering something highly related, a good example where *everything* is related (quite literally) is a family tree.

Imagine storing all of your familial relationships going back 5 generations in a spreadsheet. Without getting into the nuts and bolts, storing relationships in that manner would be difficult—can you even think of identifying a good method of answering the query "what are all the names of my second-cousins-twice-removed?" while visualizing a spreadsheet? It's possible, I'm sure, but there is an easier alternative.

Examine the image below and the answer becomes "from your current perspective (self) go up 3 generations then back down 5"

![family tree](https://i1.wp.com/i.kinja-img.com/gawker-media/image/upload/fzmzqdu46zj92varuqxj.gif?resize=660%2C877&ssl=1)

---
Thus, the TCF data structure is formatted as a graph, and while it's not as as straight-forward as a family tree, it follows the same principles. Largely the display of the document is determined by relationships between *nodes* or *vertices*, which is the graph nomenclature for "individual thing"—in a family tree, people are nodes. The relationships between them are called *edges*, so in the family tree example, there is an edge we could call 'parent' between you and your parents and an edge called 'children' between you and your children (note, 'Sibling' is not an *edge*, because that relationship is already defined: it is merely a shortcut for saying self->parent->children[not self]. Likewise grandparent is self->parent->parent, aunt/uncle is self->parent->parent->children[not parents]. Note, you can find anything you like by using this syntax!

There is no such thing as free lunch, and there are confusing aspects to graph data, because edges can be arbitrary and malleable (like marriage). BUT, with anything, it is important to evaluate the nature of the problem and a solution, and this structure describes TCF's landscape of participants and varied programs quite efficiently.