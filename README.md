# CS-340-Client-Server-Development

## Reflection

### How do you write programs that are maintainable, readable, and adaptable?

Writing maintainable, readable, and adaptable software starts with **modularity and separation of concerns**. In Project One, encapsulating all MongoDB database operations (Create, Read, Update, Delete) inside a dedicated Python CRUD module allowed Project Two's dashboard to interact with the database through clean, reusable method calls rather than embedding raw database queries throughout the UI code.

The primary advantage of this approach is that it isolates database logic from presentation logic. If the database schema, credentials, or underlying storage implementation changes in the future, the CRUD module provides a centralized location for managing database interactions, reducing the number of changes required throughout the application. Clear naming conventions, docstrings, and consistent error handling also make the code easier to debug and understand. In the future, this CRUD Python module could be reused as the backend data layer for a REST API (such as Flask or FastAPI), a command-line administration tool, automated data-ingestion scripts, or another application that needs to interact with MongoDB.

### How do you approach a problem as a computer scientist?

As a computer scientist, I approach a problem by breaking complex client requirements down into manageable, testable components. For Grazioso Salvare, that meant translating their rescue-dog criteria, such as Water Rescue, Mountain or Wilderness Rescue, and Disaster or Individual Tracking, into structured database queries and mapping those queries to interactive dashboard components like a data table, geolocation map, and breed-distribution chart.

Unlike earlier assignments in other courses that often focused on isolated algorithms or single-file programs, this project required integrating multiple technologies—Python, MongoDB, and Dash—into a cohesive client/server architecture. In future database projects, I would continue to start by thoroughly mapping client requirements to data schemas and indexing strategies early in the design phase, validating edge cases and empty query results, and building reusable data-access layers that keep the system flexible as client needs evolve.

### What do computer scientists do, and why does it matter?

Computer scientists design, build, and optimize software systems that turn raw data into actionable tools. That matters because modern organizations generate large volumes of information that are difficult to use effectively without structured storage, reliable retrieval, and intuitive interfaces.

For a company like Grazioso Salvare, this type of project transforms a static spreadsheet or raw database into a fast, interactive decision-support tool. By filtering rescue candidates by specific training criteria, visualizing their locations on a map, and analyzing breed breakdowns at a glance, staff can spend less time manually sorting records and more time matching the right dogs with search-and-rescue operations.
