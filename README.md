# CS-340 Client/Server Development Portfolio
### Reflection
How do you write programs that are maintainable, readable, and adaptable?

I develop clean, manageable code by breaking down responsibilities into reusable components, utilizing descriptive variable and function names, and providing comments when necessary to document my code. This class really showed me the value of writing modular code that can be reused for numerous applications.

The best illustration for this was the CRUD Python module that was built in Project One. Instead of putting the database functionality inside the dashboard application, I designed a separate class that handles all communication with MongoDB. This meant the dashboard code was significantly clearer, as it simply had to call the CRUD methods, instead of dealing with the database operations itself. If in the future the implementation of the database was modified I could update the CRUD module with a much less change to the dashboard application.

This same CRUD module may be readily utilized in future apps that need to access the same database and might be enhanced with more methods when new requirements arise.

### *How do you approach a problem as a computer scientist?*

I prefer to take problems and break down complex requirements into smaller doable jobs before I start implementation. For this project I first focused on establishing a robust database connection and then checked each CRUD process independently before merging them into the dashboard. Once the data layer was working as expected I added filtering, visualization and mapping features one at a time, verifying each feature before moving on.

Unlike other programming classes, this project was more about combining technologies than developing single programs. I had to think about how the database, Python code and client side dashboard all played together. For future projects I would continue to adopt this incremental development technique as it makes debugging a lot easier, and helps to make sure that each component works before adding more features.

### *What do computer scientists do, and why does it matter?*

Computer scientists build systems that collect , process and display information efficiently to solve problems in the real world . In this project, the dashboard turned a massive amount of animal shelter data into useful, easy-to-search, filter, and visualize information.

For an organization like Grazioso Salvare, this type of application decreases the amount of manual effort involved in finding appropriate rescue dogs, and gives workers quicker access to crucial information. Computer scientists produce tools that integrate databases, data visualization, and interactive interfaces to help improve decision-making, boost productivity, and allow organizations to spend more time on fulfilling their goal.
