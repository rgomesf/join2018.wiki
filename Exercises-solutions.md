**Number of movies grouped by year?**

g.V().has('type','movie').groupCount().by('year')

**All the Thor movie titles?**

g.V().has('name',textContains("Thor")).values("name")

**Which of the movies are from the nineties?**

g.V().hasLabel('movie').and(has('year',gt(1990)),has('year',lt(2000))).values("name")

**Which people are both actors and directors?**

g.V().hasLabel("person").and(where(out("DIRECTS")),where(out("ACTS_IN"))).values("name")

**Which is the movie with the highest rating?**

g.V().hasLabel("movie").order().by("rating",Order.decr).limit(1).values("name")

**How many minutes is the runtime average?**

g.V().hasLabel("movie").values("runtime").mean()

**How many movies have more than two hours?**

g.V().hasLabel('movie').has('runtime',gt(120)).count()

**Who is the director of Blade?**

g.V().has("name","Blade").in('DIRECTS').values("name")

**Which are the movies that have more than twenty actors?**

g.V().hasLabel("movie").where(inE('ACTS_IN').count().is(gt(20))).values("name")

**Top 3 movies by number of actors?**

g.V().hasLabel("movie").order().by(inE('ACTS_IN').count(),Order.decr).limit(3).values("name")

**Which actors played “The Hulk”?**

g.E().has("character","The Hulk").outV().dedup().values("name")