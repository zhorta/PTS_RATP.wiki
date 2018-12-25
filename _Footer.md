# CommutEasy

Commuteasy is a complex and innovative urban transport management platform, with optimized access methods, easy to use.

### Features
- Display subway/bus/train/RER plans
- Help the user to find a stop
- Calculate the trajectories
- Calculate the duration of the journey
- Take in account the connections
- Take in account the problems on the network
- Display the journey, step-by-step
- Suggestions about the surroundings (restaurants, places to visit, etc.)


### Innovation
Applications like Citymapper, Moovit or Google Maps already perfectly fulfill most of the objectives set, this is why it was important for us to make this application innovative compared to all existing ones. Commuteasy will allow you to learn more about the name of the stations of your trip. In addition, cultural tours around museums, monuments and events in the city, will be offered with options to choose from.

### Resources
All data concerning the transport network, that is to say logos, bus lines, trains, subways, its numbers, the journey of each, etc... are available on the open data website of RATP. Thus, we can reach it freely.

### Technologies
The achievement of the desired features requires the recovery, the management and the use of data provided by RATP. These are in different forms, which sometimes need to be modified in Json, such as GTFS data of the bus lines for example. Indeed, we have written a code that converts this data into a Json file. Then, about the use of the data, we explore the Transitfeed solution which makes it possible to visualise on a map the path of a line.

Then, we thought about the possibility or not to integrate directly all the data into the application to allow its use even if there is no network, which often happens in the subway. However, the amount of data provided by RATP is quite large. 

As for the calculation of the paths, and in particular of the shortest path, we are worked on two algorithms: Dijkstra and A *. We coded them in C # and realized that Dijkstra's algorithm best suited our problem. Indeed the algorithm A * applies in the case where the graph is modelizable by a matrix (which is not an adjacency matrix) in which we can trace the path between two points, while by its complexity , the urban transport network can not be modelized in this way. We have coded these algorithms in order to know how they work, but we may use libraries later.

For the development of the web application, we still hesitate between Flask and Django even if Django has some advantages, mainly in terms of management and data recovery, and by being able to switch to a mobile application.