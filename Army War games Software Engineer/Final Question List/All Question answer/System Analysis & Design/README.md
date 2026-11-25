# System Analysis and Design — Exam Preparation

A structured study guide to simulation systems, graph theory, GIS, system design scenarios, and related software engineering concepts.

## Contents

- [Simulation fundamentals](#simulation-fundamentals)
- [Graph theory and route finding](#graph-theory-and-route-finding)
- [GIS and spatial data](#gis-and-spatial-data)
- [Data and real-time simulation](#data-and-real-time-simulation)
- [Scenario-based design questions](#scenario-based-design-questions)
- [Self-test prompts](#self-test-prompts)
- [Additional concept comparisons](#additional-concept-comparisons)

## Simulation fundamentals

### What is a simulation?
Simulation is the process of creating a model of a real-world system or situation using a computer to understand, analyze, and predict its behavior under different conditions.
#### How does simulation work?
1. First, we identify a real-world system or situation.
2. Then, we create a mathematical or logical model of that system.
3. We provide input data and define rules.
4. The computer processes the data according to those rules.
5. Finally, it shows the possible outcomes of different scenarios.
#### Example
A traffic simulation system can represent roads, vehicles, traffic signals, and pedestrians. It can simulate traffic movement and help predict traffic congestion under different conditions.
#### Advantages of simulation
- Helps understand complex systems.
- Reduces cost and risk of real-world testing.
- Allows testing of different scenarios.
- Helps predict possible outcomes.
- Supports better decision-making.


### What is a war game simulation system?

A war game simulation system is computer software that models scenarios and decision-making for training, analysis, or evaluation without conducting real-world operations.

**Key features**
1. Scenario Creation: Creates different war situations, including enemy attacks and battlefield conditions.
2. Strategic Planning: Helps military commanders develop and test military strategies.
3. Decision Making: Allows commanders to make decisions based on simulated situations.
4. Risk Reduction: Provides military training without risking human lives or military equipment.
5. Performance Evaluation: Analyzes the effectiveness of military strategies and decisions

### Graph theory vs. game theory

**Graph theory** studies relationships between objects using vertices (nodes) and edges (connections).

Example: A computer network in which computers are connected.

**Game theory** studies strategic decision-making among players, where each player's decisions can affect the outcomes of others.

Example: Two competing companies deciding their product prices to maximize profit.

| Graph theory | Game theory |
|---|---|
| Studies relationships between objects. | Studies strategic interactions between players. |
| Uses vertices and edges. | Uses players, strategies, and payoffs. |
| Focuses on connectivity and paths. | Focuses on decisions and outcomes. |
| Used in networks and routing. | Used in economics, business, and strategic analysis. |
| Example: Social networks. | Example: Chess or business competition. |

## Graph theory and route finding

### What is a graph? What are its basic components?

A graph is a data structure consisting of vertices (nodes) and edges (connections) that represent relationships between objects.

Mathematically, a graph is represented as `G = (V, E)`, where:

- `V` is the set of vertices.
- `E` is the set of edges.

**Basic terms**

- **Vertex (node):** Represents an object or location.
- **Edge:** Represents a connection between two vertices.
- **Directed graph:** Edges have a direction.
- **Undirected graph:** Edges have no direction.
- **Weighted graph:** Edges have values such as distance, time, or cost.
- **Degree:** The number of edges incident to a vertex. In directed graphs, this is commonly divided into in-degree and out-degree.

### Directed vs. undirected graphs

**Directed graph:** Each edge has a direction. An edge `A → B` allows movement from A to B, but not necessarily from B to A.

**Undirected graph:** Edges have no direction. An edge `A — B` represents a connection in both directions.

| Directed graph | Undirected graph |
|---|---|
| Edges have direction and are often drawn as arrows. | Edges have no direction and are often drawn as lines. |
| Connections may be one-way. | Connections are bidirectional. |
| Example: A one-way road. | Example: A two-way road. |

### Weighted vs. unweighted graphs

**Weighted graph:** Each edge has a numeric value, such as distance, travel time, or cost.

Example: A road network in which each road has a distance.

**Unweighted graph:** Edges have no explicit weights, so connections are treated equally for basic path-length problems.

Example: A social network in which edges simply indicate friendships.

| Weighted graph | Unweighted graph |
|---|---|
| Edges have weights representing distance, cost, or time. | Edges have no explicit weights. |
| Used for weighted shortest-path problems. | Used for connectivity or shortest paths by number of edges. |
| Example: Road distances. | Example: A basic friendship network. |

### What is Dijkstra's algorithm?

Dijkstra's algorithm finds shortest paths from a source vertex in a weighted graph whose edges have non-negative weights. It is not suitable for graphs with negative-weight edges.

**How it works**

1. Set the source distance to 0 and all other tentative distances to infinity.
2. Select the unvisited vertex with the smallest tentative distance, commonly using a priority queue.
3. Relax its outgoing edges: if a route through the current vertex is shorter, update the neighbor's tentative distance.
4. Mark the current vertex as processed.
5. Continue until the destination is finalized or all reachable vertices have been processed.

With an adjacency list and a binary heap, a common complexity bound is `O((V + E) log V)`.

### BFS vs. Dijkstra's algorithm

**Breadth-first search (BFS)** explores vertices level by level using a FIFO queue. It finds shortest paths by number of edges in an unweighted graph, or when all edges have equal weight.

**Dijkstra's algorithm** finds minimum-cost paths in a weighted graph with non-negative edge weights, typically using a priority queue.

| BFS | Dijkstra's algorithm |
|---|---|
| Finds shortest paths in unweighted or equal-weight graphs. | Finds minimum-cost paths with non-negative weights. |
| Uses a FIFO queue. | Typically uses a priority queue. |
| Does not compare differing edge weights. | Uses edge weights when updating distances. |
| Runs in `O(V + E)` with an adjacency list. | Commonly runs in `O((V + E) log V)` with an adjacency list and binary heap. |

### Adjacency matrix vs. adjacency list

An **adjacency matrix** is a two-dimensional array in which a cell indicates whether an edge exists (or stores its weight). For an unweighted graph, the cell may contain `1` for an edge and `0` otherwise.

An **adjacency list** stores a list of neighboring vertices for each vertex, optionally including edge weights.

| Representation | Typical space | Useful when |
|---|---|---|
| Adjacency matrix | `O(V²)` | The graph is dense or constant-time edge lookup is important. |
| Adjacency list | `O(V + E)` | The graph is sparse and traversal of existing edges is common. |

For an undirected graph with edges `A—B` and `A—C`, the two representations are:

```text
Adjacency matrix:
    A B C
A   0 1 1
B   1 0 0
C   1 0 0

Adjacency list:
A: B, C
B: A
C: A
```

### Representing locations and calculating routes

Represent each location as a vertex and each road or connection as an edge. Edge weights can represent distance, travel time, or cost. Choose an adjacency list or matrix based on graph density and the operations the system needs.

To calculate a route:

1. Represent locations and connections in a graph.
2. Choose a source and destination.
3. Use BFS for an unweighted graph, or Dijkstra's algorithm for non-negative weighted edges.
4. Track predecessor vertices while searching so the final path can be reconstructed.
5. Return the path and its total cost.

**Example:** If the route `A → B → C` is 10 km and `A → D → C` is 7 km, the shorter route is `A → D → C`.

## GIS and spatial data

### What is GIS?

A **Geographic Information System (GIS)** is a system for collecting, storing, managing, analyzing, and displaying geographic or spatial data.

**Main components**

1. **Hardware:** Computers, GPS devices, and servers.
2. **Software:** Tools for processing, analyzing, and visualizing spatial data.
3. **Data:** Maps, roads, buildings, rivers, and other geographic information.
4. **People:** Users who operate and interpret the system.
5. **Methods:** Procedures used to collect and analyze geographic information.

**Applications**

- Digital mapping and navigation.
- Urban and city planning.
- Disaster management.
- Transportation and route optimization.
- Geographic scenario analysis and training.
- Location-aware simulation and training scenarios.

**সহজ ব্যাখ্যা:** GIS হলো এমন একটি computer-based system, যার মাধ্যমে বিভিন্ন geographical location-এর তথ্য সংগ্রহ, সংরক্ষণ, বিশ্লেষণ এবং map আকারে প্রদর্শন করা যায়।

**Example:** Google Maps displays roads, hospitals, schools, and other locations using geographic information.

### What is the role of GIS in simulation software?

GIS provides spatial data that can make a simulation's environment more realistic.

**Common roles**

- **Map visualization:** Displays locations, roads, rivers, and buildings.
- **Terrain analysis:** Represents elevation and land features.
- **Route planning:** Supports route calculations across a geographic network.
- **Environmental modeling:** Supports scenarios such as floods or earthquakes.
- **Decision support:** Helps users compare scenarios using spatial information.

**Example:** A simulation can use map layers, elevation, and roads to model movement through a geographic environment and compare scenarios.

### How can software represent terrain, roads, and locations?

GIS and digital mapping commonly represent geographic features as follows:

1. **Terrain:** Digital elevation models and 3D surfaces represent elevation and landforms.
2. **Roads:** Lines represent road segments; a graph can represent their connectivity.
3. **Locations:** Points can represent places using coordinates such as latitude and longitude.
4. **Layers:** GIS software displays and analyzes different feature types.
5. **Simulation:** The system uses spatial data to model movement or other scenarios.

### How can GIS visualize geographic information?

GIS can display spatial information using maps, charts, and 3D views:

**Visualization workflow**

1. **Collect data:** Gather coordinates and features such as roads, rivers, and buildings.
2. **Create maps:** Convert spatial data into digital map layers.
3. **Visualize layers:** Display roads, terrain, buildings, and water separately.
4. **Use symbols:** Apply colors, labels, and symbols to distinguish features.
5. **Analyze:** Use maps and 3D views to identify geographic patterns.

### What are latitude and longitude?

Latitude and longitude are geographic coordinates used to identify a position on Earth.

- **Latitude** measures north/south position from the Equator, from 0° to 90°.
- **Longitude** measures east/west position from the Prime Meridian, from 0° to 180°.

**বাংলায়:** Latitude = উত্তর বা দক্ষিণ অবস্থান। Longitude = পূর্ব বা পশ্চিম অবস্থান।

### How can a system calculate distances between locations?

For a straight-line distance over Earth's surface, a system can apply the Haversine formula to two locations' latitude and longitude. Convert the coordinates to radians before evaluating the formula.

```text
a = sin²(Δφ / 2) + cos(φ1) × cos(φ2) × sin²(Δλ / 2)
d = 2R × asin(√a)
```

Where `φ` is latitude, `λ` is longitude, `R` is Earth's approximate radius (6,371 km), and `d` is the resulting great-circle distance. If `R` is in kilometers, `d` is in kilometers.

**Steps:** collect both coordinate pairs, calculate the distance, then display it in a suitable unit. This is a straight-line surface distance, not necessarily a route distance along roads.

**Example:** Given the coordinates of Dhaka and Chattogram, the system can use the formula to estimate their straight-line surface distance.

**Remember:** Coordinates → Haversine formula → approximate surface distance.

## Data and real-time simulation

### What is the role of data structures in simulation software?

Data structures organize simulation state and support the operations the system performs.

- **Graphs:** Represent locations and connections.
- **Queues or priority queues:** Manage pending events, often ordered by arrival time or priority.
- **Arrays or lists:** Store collections of entities or movement data.
- **Hash tables and trees:** Support lookups and ordered searches.

Choose structures according to the workload; the right choice can improve clarity and performance.

**Example:** A simulation may represent a road network as a graph, store entities in a collection, and process scheduled events with a priority queue.

### How can a system update multiple objects in real time?

A simulation loop can update many objects according to the model's rules and a time step. An event loop can process scheduled work; concurrency may be useful for independent tasks, but it does not automatically make updates safe or faster.

1. Store the objects and their state.
2. Process incoming or scheduled events.
3. Calculate state changes using the simulation rules and elapsed time.
4. Publish or render the updated state.
5. Protect shared state when multiple threads access it.

**Example:** A vehicle simulation updates each vehicle's position and status as simulation time advances.

### How can a simulation system store and retrieve scenario data?

Use persistent storage for scenario configuration and appropriate in-memory structures while a simulation runs.

1. Identify scenario data, such as locations, entities, events, and settings.
2. Choose a database model that fits the data and access patterns.
3. Define identifiers, relationships, and validation rules.
4. Load the selected scenario when a run starts.
5. Save changes or results when needed.

**Example:** MySQL or PostgreSQL can store structured scenario, location, entity, event, and run data. A document database such as MongoDB may also suit scenarios whose records have flexible document-shaped data. The application loads the selected scenario to initialize a run.

## Scenario-based design questions

### Scenario 1: Route simulation

#### 1. How would you represent locations and roads?
Answer:

I would use a Graph Data Structure to represent locations and roads.
- Vertices (Nodes) represent different locations.
- Edges represent roads connecting those locations.
- Weights represent road distances or travel costs.
For example, A, B and C are locations, and the roads between them are edges with different distances.
#### 2. Would you use an adjacency matrix or adjacency list?
Answer:

I would prefer an Adjacency List because it uses less memory for a graph with fewer roads compared to the total possible connections.
- Adjacency Matrix uses a 2D array and requires \(O(V^2)\) space.
- Adjacency List stores only existing connections and requires \(O(V+E)\) space.
Therefore, an Adjacency List is suitable for a road network with relatively few connections.
#### 3. Which algorithm would you use to calculate the shortest route?
Answer:

I would use Dijkstra's Algorithm to calculate the shortest route between two locations in a weighted graph with non-negative edge weights.
#### 4. Why would you choose Dijkstra's algorithm?
Answer:

I would choose Dijkstra's Algorithm because:
1. It finds the shortest path from a source location to other locations.
2. It considers the distance or weight of each road.
3. It works efficiently with a Priority Queue.
4. It is suitable for road networks with non-negative distances.
#### 5. What would happen if a road became unavailable?
Answer:

I would mark the road as unavailable or remove its edge from the graph. Then, I would run the shortest-path algorithm again to find an alternative route.

Example: If the road between A and B is blocked, the system will find another available route from A to B.

বাংলায় বুঝি

Location = Node, Road = Edge, Distance = Weight। Road বন্ধ হলে graph update করে আবার Dijkstra চালাব।

### Scenario 2: Multiple-entity simulation

#### 1. How would you represent each object using OOP?
Answer:

I would use Object-Oriented Programming (OOP) to represent each object as an instance of a class.

For example, I could create a Vehicle class with the following properties:
- ID
- Position
- Speed
- Direction
- Status
Each vehicle would be a separate object with its own properties and methods.
#### 2. How would you manage their positions?
Answer:

I would use a coordinate system to manage the positions of objects.

Each object would have X and Y coordinates, such as (10, 20). The system would store and update these coordinates to track the object's current position.
#### 3. How would you update their movement?
Answer:

I would update each object's position based on its speed, direction and time.

For example:
- Read the current position.
- Calculate the movement distance.
- Update the X and Y coordinates.
- Display the new position.
The system can repeat this process during each simulation cycle.
#### 4. What role could multithreading play?
Answer:

Multithreading allows multiple threads to execute tasks concurrently.

In a simulation system, different threads could handle movement calculations, collision detection and user interface updates.

It can improve performance when tasks can run independently. However, shared data must be managed carefully to avoid race conditions.
#### 5. How would you handle collisions or overlapping positions?
Answer:

I would use a Collision Detection Algorithm to identify whether two objects occupy overlapping areas.

If a collision occurs, the system can:
1. Detect the overlapping objects.
2. Calculate the collision position.
3. Update their movement or direction.
4. Prevent invalid overlapping if required.
For many objects, spatial data structures such as Quadtrees can improve collision detection efficiency.

বাংলায় বুঝি

প্রতিটি vehicle হবে একটি object। তার position, speed ও direction থাকবে। Simulation loop position update করবে। Collision হলে system detect করে প্রয়োজনীয় action নেবে।

### Scenario 3: Database design for simulation

#### 1. How would you design the database?
Answer:

I would use a Relational Database such as PostgreSQL or MySQL to store structured simulation data.

I would identify the main entities, define their relationships and create separate tables for each entity.
#### 2. What tables would you create?
Answer:

I would create tables for the main entities and their relationships:

| Table | Purpose |
|---|---|
| `Users` | Stores user information. |
| `Locations` | Stores location details. |
| `Vehicles` | Stores vehicle information. |
| `Roads` | Stores road connections. |
| `Movements` | Stores movement history. |

#### 3. What would be the primary keys and foreign keys?
Answer:

A Primary Key (PK) uniquely identifies each record in a table. A Foreign Key (FK) creates a relationship between two tables.

Example:

| Table | Primary key | Foreign key(s) |
|---|---|---|
| `Users` | `user_id` | — |
| `Locations` | `location_id` | — |
| `Vehicles` | `vehicle_id` | `user_id` |
| `Roads` | `road_id` | `start_location_id`, `end_location_id` |
| `Movements` | `movement_id` | `vehicle_id`, `location_id` |

#### 4. How would you maintain data consistency?
Answer:

I would maintain data consistency using:
1. Primary Key and Foreign Key constraints.
2. NOT NULL and UNIQUE constraints.
3. Appropriate data types and validation.
4. Database transactions.
5. ACID properties.
These techniques help prevent invalid and inconsistent data.
#### 5. How would you retrieve the movement history of an entity?
Answer:

I would use an SQL query to retrieve movement records using the entity's ID.

```sql
SELECT *
FROM Movements
WHERE vehicle_id = 101
ORDER BY movement_time ASC;
```

This query retrieves the movement history of vehicle 101 in chronological order.

বাংলায় বুঝি

প্রতিটি entity-এর জন্য আলাদা table থাকবে। PK record identify করবে, FK relationship তৈরি করবে। Movement table-এ vehicle-এর previous location ও movement time রাখা যাবে।

### Scenario 4: Performance optimization

#### 1. How would you investigate a performance problem?
Answer:

First, I would analyze the system to identify the performance bottleneck.

I would:
1. Check CPU and memory usage.
2. Measure execution time.
3. Identify slow searching operations.
4. Analyze database queries.
5. Use profiling tools to find inefficient code.
Then, I would optimize the part responsible for the problem.
#### 2. What data structures could improve searching?
Answer:

Different data structures can improve searching performance.
- Hash Table: Provides average \(O(1)\) search time.
- Binary Search Tree: Provides average \(O(\log n)\) search time when balanced.
- Array: Supports direct access using an index.
- Binary Search: Searches sorted data in \(O(\log n)\) time.
I would choose a suitable data structure based on the searching requirements.
#### 3. What is time complexity?
Answer:

Time Complexity measures how the execution time of an algorithm grows as the input size increases.

Common examples:

| Complexity | Example |
|---|---|
| `O(1)` | Average hash-table lookup. |
| `O(log n)` | Binary search. |
| `O(n)` | Linear search. |
| `O(n²)` | A nested-loop algorithm. |

#### 4. How could hashing improve searching?
Answer:

Hashing converts a key into an index using a Hash Function.

A Hash Table uses this index to store and retrieve data quickly.

It provides average \(O(1)\) search time, although collisions can sometimes reduce performance.
#### 5. How could database indexing help?
Answer:

Database indexing creates an additional data structure to find records faster.

For example, creating an index on vehicle_id can improve queries that search for a particular vehicle.

It reduces the need for a full table scan. However, indexes require additional storage and can slow down insert and update operations.

বাংলায় বুঝি

অনেক object থাকলে search slow হতে পারে। Hash Table দিয়ে memory-তে দ্রুত search করা যায় এবং Database Index দিয়ে database query দ্রুত করা যায়।

### Scenario 5: Software testing

#### 1. What is regression testing?
Answer:

Regression Testing is a type of software testing that ensures new code changes do not break existing features.

It is performed after adding new features, fixing bugs or modifying existing code.
#### 2. How would you identify the problem?
Answer:

I would follow these steps:
1. Reproduce the issue.
2. Check error messages and logs.
3. Compare the new code with the previous version.
4. Identify the affected module.
5. Debug the code to find the root cause.
#### 3. What testing approach would you use?
Answer:

I would use multiple testing approaches:
- Unit Testing: Tests individual functions or components.
- Integration Testing: Tests communication between modules.
- System Testing: Tests the complete application.
- Regression Testing: Checks whether existing features still work.
#### 4. How would you prevent the same problem in the future?
Answer:

I would take the following steps:
1. Write automated test cases.
2. Maintain a regression test suite.
3. Perform code reviews.
4. Use Continuous Integration (CI).
5. Test code changes before deployment.
These practices help detect bugs early and prevent repeated issues.

বাংলায় বুঝি

নতুন feature যোগ করার পর পুরোনো feature নষ্ট হয়েছে কি না, সেটি পরীক্ষা করাই Regression Testing। Automated tests ও CI ব্যবহার করলে একই সমস্যা আবার হওয়ার ঝুঁকি কমে।

### Scenario 6: Real-time simulation

#### 1. What is real-time simulation?
Answer:

Real-time Simulation is a simulation process where the system continuously updates objects and processes according to time.

It processes events and updates the simulation state within the required time limits.

Example: A vehicle simulation system continuously updates vehicle positions and speeds.
#### 2. What is the difference between a process and a thread?
Answer:

A Process is an independent program in execution with its own memory space.

A thread is an execution path within a process. Threads in the same process share its address space, while separate processes generally have isolated address spaces.

| Process | Thread |
|---|---|
| Has its own address space and resources. | Runs within a process and shares its address space. |
| Inter-process communication generally requires explicit mechanisms. | Shared memory makes communication possible, but requires synchronization. |
| An independent program in execution. | An execution unit within a process. |

#### 3. How can performance be improved?
Answer:

Performance can be improved by:
1. Using efficient data structures and algorithms.
2. Applying multithreading where appropriate.
3. Reducing unnecessary calculations.
4. Using caching.
5. Optimizing database queries.
6. Using efficient memory management.
#### 4. What role can asynchronous programming play?
Answer:

Asynchronous Programming allows a program to perform other tasks while waiting for an operation to complete.

For example, a simulation system can continue updating objects while waiting for data from a server or database.

It improves responsiveness and helps avoid blocking operations.
#### 5. Why might TCP or UDP be used for communication?
Answer:

TCP and UDP are transport layer protocols used for communication over a network.
- TCP: Provides reliable and ordered data delivery. It is suitable for important data such as user information and simulation commands.
- UDP: Provides faster communication with lower overhead but does not guarantee delivery or order. It is suitable for frequent position updates where occasional packet loss may be acceptable.
The choice depends on the application's reliability and speed requirements.

## Self-test prompts

Use these prompts to practice explaining the design decisions without looking at the worked answers above.

### Route simulation
Suppose a software system contains multiple locations connected by roads. Each road has a different distance.

- How would you represent locations and roads?
- Would you use an adjacency matrix or adjacency list?
- Which algorithm would you use to calculate the shortest route?
- Why would you choose Dijkstra's algorithm?
- What would happen if a road became unavailable?

### Multiple-entity simulation
Suppose a simulation system contains multiple objects that move independently.

- How would you represent each object using OOP?
- How would you manage its position and movement?
- What role could multithreading play?
- How would you detect and handle collisions?

### Database design
Suppose you need to store information about users, locations, vehicles, roads and movements.

- How would you design the database?
- What tables would you create?
- What would be the primary keys and foreign keys?
- How would you maintain data consistency?
- How would you retrieve an entity's movement history?

### Performance optimization
Suppose a simulation system contains thousands of objects, and searching for an object is slow.

- How would you investigate the performance problem?
- What data structures could improve searching?
- What is time complexity?
- How could hashing improve searching?
- How could database indexing help?

### Software testing
Suppose you developed a new feature, but it broke an existing feature.

- What is regression testing?
- How would you identify the problem?
- What testing approach would you use?
- How would you prevent the same problem in the future?

### Real-time simulation
Suppose a simulation system needs to update many entities continuously.

- What is real-time simulation?
- What is the difference between a process and a thread?
- How can performance be improved?
- What role can asynchronous programming play?
- When might an application choose TCP or UDP?

## Additional concept comparisons

### Unit testing vs. integration testing

**Unit testing** checks an individual component in isolation. **Integration testing** checks whether connected components work together correctly.

| Unit testing | Integration testing |
|---|---|
| Tests a function, class, or module in isolation. | Tests communication between multiple components. |
| Often uses test doubles for dependencies. | May use real or test instances of databases and services. |
| Easier to isolate failures. | Helps identify interface and integration problems. |

**Examples:** Test a login-validation function as a unit; test that a login API correctly communicates with a database as an integration test.

### MongoDB vs. PostgreSQL

MongoDB is a document database that stores BSON documents. PostgreSQL is a relational database that stores structured data in tables and supports SQL.

| MongoDB | PostgreSQL |
|---|---|
| Document-oriented data model. | Relational data model. |
| Stores BSON documents. | Stores rows in tables. |
| Supports document queries and aggregation. | Supports SQL, joins, and complex queries. |
| Can suit data naturally represented as documents. | Can suit relational data and structured querying. |
| Supports transactions; capabilities and trade-offs depend on design and deployment. | Supports ACID transactions. |

Choose based on data shape, query patterns, consistency needs, and operational requirements rather than assuming one is universally better.