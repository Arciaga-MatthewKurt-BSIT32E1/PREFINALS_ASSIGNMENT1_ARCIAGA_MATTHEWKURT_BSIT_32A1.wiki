1. Onion Architecture: (Yes/No) 

Have you heard of the Onion Architecture principle in software design?
 Answer: Yes
 

2. MVC Pattern: (Yes/No) 

Are you familiar with the Model-View-Controller (MVC) pattern for building web applications?
  Answer: Yes
 

3. Web API: (Yes/No) 

Do you understand the concept of building RESTful APIs using [ASP.NET](http://asp.net/) Core Web API?
 Answer: Yes


Application & Bottlenecks:
Onion Architecture:
 
1. Benefits: (1-3 keywords)
Briefly list some key benefits of using Onion Architecture in .NET Core projects. (e.g., separation of concerns, testability)
  Answer: Flexibility, Maintainability, Scalability
 
2. Bottlenecks (Encountered): (Yes/No and Briefly Explain)
Have you encountered any challenges with Onion Architecture in your projects? If so, briefly describe the bottleneck(s). (e.g., Increased complexity for simple projects, difficulty finding developers familiar with the pattern)
   Answer:  As a college student with limited experience in Onion Architecture, some of the biggest challenges include getting the hang of its complex ideas like dependency rules and how different parts of an application should interact. It's tough to figure out how to organize and connect different layers correctly, and how to fit common tools and frameworks into this structure. There aren't many simple examples or resources aimed at beginners, which makes it hard to understand why this complex setup is useful for smaller projects.

 
MVC:
 
1. Components: (1-3 keywords each)
Briefly describe the roles of the Model, View, and Controller in the MVC pattern.
  Answer: Commands, Data & Logic
 
2. Bottlenecks (Encountered): (Yes/No and Briefly Explain)
Have you encountered any challenges with tight coupling between Model and Controller in MVC projects? If so, briefly describe the issue(s). (e.g., Difficulty in unit testing controllers, logic changes rippling through the application)
 Answer: Yes, when the Model and the Controller in MVC projects are too closely linked, it causes issues. For example, it's hard to test controllers by themselves without involving the whole model, which complicates testing. Also, when you change something in the model, it often means you have to change things in the controller too. This can make maintaining the application more difficult and increase the chance of bugs. 
 
 
Web API:
 
1. Differences from MVC: (Yes/No and Briefly Explain)
Can you differentiate between traditional MVC applications and Web APIs? Briefly explain the main difference.
 Answer: Yes, Traditional MVC applications create web pages that people can view in their browsers. They use a system where the controller manages data between the user interface and the database.
 
2. Bottlenecks (Encountered): (Yes/No and Briefly Explain)
Have you encountered any performance challenges with traditional MVC applications compared to Web APIs? If so, briefly describe the scenario(s). (e.g., Frequent page refreshes causing performance overhead, complex data exchange requiring a more lightweight approach)
 Answer: Yes, In MVC, every time a user does something that requires a new piece of data, the whole webpage might need to reload. This takes up a lot of time and data because the server has to rebuild and resend the whole page. On the other hand, Web APIs are quicker for this because they only send the needed data in a simple format, like JSON, without reloading the whole page.