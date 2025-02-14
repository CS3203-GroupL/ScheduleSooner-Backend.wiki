# Preliminary Data Storage Research
This living document outlines the various goals and requirements expected out of a database management system in regard to ScheduleSooner's early operation. 

## Criteria
For this project, these are some questions to be kept in mind:

- Can the integrity and accuracy of the data be ensured at all times?
- How quickly can data be updated in real-time, and how responsive would those updates have to be to match the AI?
- Is there any redundant data? If so, how is this handled?
- Can the data be extended? (i.e., adding map data based on the location of the class)
- Can multiple users/queries happen simultaneously?
- Is the database secure? How so?
- Does the database have a way to backup and recover information? 
- Will the database integrate well into other parts of the project?
- How compliant is it with ACID (Atomicity, Consistency, Isolation, Durability)? 

Given that ScheduleSooner is early in its lifespan and the primary concerns lie more with the AI, the goal should be to choose a data storage system that has proven reliability and interoperability with a wide variety of systems. To this end, there are a few candidates to pick from.

## Potential Database Solutions

### PostgreSQL
- FOSS; don't have to worry about licensing
- ACID Complient 
- Multiple transactions can run at the same time
- Supports Python, which the rest of the backend is coded in
- Strong library of extensions for features such as geospatial data
- Good support for popular file types such as ".json"
- Relational database, which has been popular and widely used for years

### MongoDB
- "NoSQL" (non-relational) database; allows for more ways to interpret, format, and use data
- Schema is flexible, allowing for easier changes in the data structure
- Supports a variety of programming languages (including Python)
- Handles document storage well (JSON-like objects)
- Very easy to set up a working prototype to interface with
- Scales well both horizontally and vertically

There are 100s of other options out there with their own pros and cons, and even these two options have several more niche features that may only come up much later down the line. However, in terms of getting a working product up fast and ensuring it continues to perform well down the line, these two seem like good options to choose from.
