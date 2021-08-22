> > > COMP1682 Final Report

> > > Commercial sales website .Net core
> > > Pham Van Minh Duc
> > > Supervisor: **Hoang Nhu Vinh**
> > > 		**Tran Trong Minh**
> > > URL: Insert your web address here (if applicable)

> > > Final Year Report
> > > COMP1682 Final Year Project

> > > Program Title: BSc Hones Computing

> > > Word count: 10.000 (Minimum)
 
Abstract
Covid-19 happened to change consumption trends and was a very reasonable excuse for an explosive online shopping environment. Victory will belong to the business that changes quickly and seizes the fastest opportunity.
According to other reports and one of the online shopping news websites, vneconomy.vn had an electronic article about the latest Nielsen survey launched at the Online Marketing Forum 2020. It shows that the number of online shoppers increased by 25%, while in traditional channels such as supermarkets, markets, and grocery stores, the increase was 7%, 3%, and 6% respectively (LOAN, 2020). Not only that, according to the latest report of the tuoitre.vn newspaper on April 20, 2021, the tax rate increased to nearly 31%  (HỒNG, 2021), and a newer report of dangcongsanvietnam.vn on May 5, 2021, total budget revenue from tax equal to 41.9% of the estimated estimate  (PHƯƠNG, 2021). Therefore, for this tax increase, sellers must pay each tax dong at the warehouses of the delivery units that transport goods to consumers.
Therefore, this website is mainly aimed at customers with small sales in Vietnam or around the world, as well as reducing cumbersome procedures of websites such as Tax code, Sales registration Complex goods, Register for a sales license. By buying directly from agents and customers with small sales.
In addition, the website's e-commerce platform has a strong SEO effect, linking many social networking sites and multi-channel sales such as Facebook, Twitter, Instagram, etc. Besides, the system is also aimed at freelancers who do not have stable jobs or part-time jobs. This system is also a bridge for these people, and the next purpose of the system is to help administrators and editors easily manage their inventory. That way the administrator can know how much stock is in the city's warehouse and what areas are missing and can send the item to the warehouse to be able to serve customers.
 
Acknowledgements
I hereby acknowledge all other assistance involved in this project and have helped me complete the project in the best way.
First, on the school side, I would like to thank the following people:
•	Nguyen Huu Quang - IT Officer at Greenwich University Vietnam in Da Nang. He helped me a lot in the project direction and outlined the entire direction of my project from basic to advance.
•	Hoang Nhu Vinh, and Tran Trong Minh - Teacher at Greenwich University Vietnam in Da Nang. He has always helped me throughout the learning process, the direction of the project, helped me review and evaluate my report, and helped me complete the project and gain new knowledge in the field during the completion of the project.
Second, to my friends at the University of Greenwich Vietnam campus in Da Nang. Undeniably, your efforts have contributed a very small, but huge part to me, which is my group "graduating together." It was you who helped and advised me to complete the project.
Third, on the side of the company that I am working for is IZI Software Development Company. I would like to express my sincere thanks to the members of the company who helped me to complete this project. Moreover, you guys have contributed a great deal to me during the project implementation, such as teamwork skills, customer communication skills .Net core development skills, etc.
In the end, it's my family who are a huge part of helping me to be where I am today. Of course, there's no denying a special person whose name I can't name, she has always given me strength, confidence, and has always helped me through all the difficulties I've been through.

 
Table of contents
Abstract	2
Acknowledgements	3
Table of table	8
Table of figures	9
1. Introduction	10
1.1 Background	10
1.2 Aim	11
2 Objectives	11
2.1 Understand the progress of your project members	11
3.2 Manage problems that arise in the project	11
3.3 Make sure to comply with customer requirements	12
3. Approach	13
3.1 Justification of the suitability of a Methodology or a Framework followed.	13
4. Literature Review	17
4.1 Approach to literature searching	17
4.2 Web Technologies	17
4.3 Database Technologies	18
4.4 Software Development Architecture	19
4.5 Development Methodologies	19
4.6 Designing human-computer interaction	20
4.7 Tools	21
4.8 Market analysis	22
5. Legal, Social, Ethical and Professional Issues and Considerations	23
6 Requirements	24
6.1 Analysis of requirements	24
6.2 Existing Solutions	26
6.2.1 Solution 1: Optimize the interface, focus on the product	26
6.2.2: Solution 2: Optimize product descriptions	27
6.2.3: Solution 3: Optimize the contact information section	27
6.2.4: Solution 4: Optimize and show enough incentives for customers	28
6.2.5: Solution 5: Optimize the price and shipping cart part	28
6.2.6: Solution 6: Optimize customer reviews and comments	28
6.2.7: Conclusion	29
7. Business Requirements	29
7.1 Overall Picture	29
7.2 Functional Requirements with MoSCoW prioritisation	31
7.3 Non-functional Requirements	31
8 Design	31
8.1 Architecture	31
8.2 High Level Design	31
8.2.1	Assumptions	32
8.2.2	Overall	32
8.2.3	Endpoints	32
8.2.4	3rd party Services	34
8.3 Technology choices	34
8.3.1 Front End	34
8.3.2 Back End	34
8.3.3 Mobile App	34
8.4 Use case Diagram	34
8.4.1 Primary and Secondary Use-case scenario	37
8.5 Entity Relationship Diagrams	38
8.5.1 Physical design	39
8.6 Wireframes for prototypes	39
8.7	Class Diagram	39
8.8	Activity Diagram / Sequence Diagram	39
9 Implementation	40
9.1 Database	40
9.2 Front End	40
9.3 Back End	40
9.4 Deployment	43
9.5 Images	45
10. Testing	46
11. Evaluation	47
11.1 Summarised Key findings from the project	47
11.2 Recommendations for future development	47
11.3 Project Evaluation	47
14.4 Personal Evaluation	47
11.5 Conclusion	47
11.5.1 What went well?	47
11.5.2 What did not go well?	47
11.5.3 What have I learned from this project?	47
11.5.4 Future development	47
Bibliography	48
Appendix A – Project Proposal	50
Appendix B	51
Appendix C	52

 
Table of table
Table 1 Endpoint API	42

 
Table of figures
Figure 1 Overall Picture	30
Figure 2 High Level Design	31
Figure 3 Use case for customer	35
Figure 4 Use case for admin	36
Figure 5 Secondary Use-case scenario	37
Figure 6 Entity Relationship Diagrams	38
Figure 7 Class Diagram	39
Figure 8 Model-View-Controller	42

 
1. Introduction
1.1 Background
Covid-19 happened to change the consumer trend and was a very reasonable excuse for the online shopping environment to explode. Winning will belong to the business that changes quickly and seizes the fastest opportunity.
According to other reports and one of the websites reporting on the online shopping situation, vneconomy has had an electronic article about the latest survey by Nielsen launched at the Online Marketing Forum 2020. It showed that the number of online shoppers increased by 25%, while in traditional channels such as supermarkets, markets, and groceries, it increased by 7%, 3%, and 6%, respectively  (LOAN, 2020).
In addition, technology is developing day by day; the shopping needs of people are also constantly increasing according to the data collected by reports. So, when seeing this important issue, as well as satisfying a lot of the functions of the people. Therefore, Gadaryoh Company (**) wants to develop a web-based system to meet everyone's shopping needs. Besides, the name of this project is “Commercial sales website .Net core” which Gadaryoh Company chose to name. This is the system used by Gadaryoh's HR department. Besides, we will have 4 roles in this system as administrator, editor, member, and guest.
Besides, due to the increasing demand for development and procurement, as well as the ratio of traditional purchases increasing with negligible quantity as the Nielsen report pointed out. Especially supermarkets, markets, and groceries give vendors very little source of income. Therefore, the e-commerce website will primarily target these people and also freelance Shipper customers.
Moreover, this e-commerce website system itself will also solve the warehouse management problem. More specifically, in its warehouse management, it will manage the entire warehouse, covering many different provinces and regions. The administrator has the authority to manage all products in this warehouse, including inventory and imports in stock, as well as knowing which products in-stock will have which, and which are out of stock. From there, provide products to other warehouses to supply to other customers. Hence, from delivering stock in the warehouses, the editors of each city and region will receive the inventory and inventory from the administrator.
** Gadaryoh Company is a bogus company name and it was coined by some of the company's brothers and sisters, for information security reasons.
1.2 Aim
The purpose of a commercial website is to minimize the complexity of cumbersome sales procedures. Besides, the next purpose of the system is also towards free shippers, without a stable job or part-time work. This system is also a bridge for these people. Finally, it makes it easy for administrators to manage their warehouses.
2 Objectives 
2.1 Understand the progress of your project members
2.1.1 Daily Meeting every morning
The daily morning meeting is an important team meeting and is also one of the Scrum processes. Also, it helps each member of my project team to know what his / her daily work is going to do.
Besides, the Scrum Master in my company keeps short meetings on the development team for a limited time of 15 minutes per day and only asks only 3 questions with each team member.
•	What work did you accomplish yesterday?
•	What are you going to do today?
•	Do you have any problems at work that need help?
2.1.2 Support to help solve problems in the working process
While working on a project, members of the development team will sometimes encounter difficult issues, at which point we will take note of the difficult issues in the project. Next, at the end of the day will solve the difficult problems. 
3.2 Manage problems that arise in the project
3.2.1 Divide the product into small functions according to each sprint
Divide the small functions in the project into each Sprint for implementation. In addition, when breaking it down, we will easily grasp how the product is doing, and if there are problems during implementation, it will be easy to handle.
3.2.2 Create group reviews of weekly functions for all to understand
At the end of each week, we will review the entire code of each member so that everyone on the team understands the problem, and if there are mistakes we will avoid the same mistakes. In addition, the product review in the project will help members see bugs, and all members will evaluate and help fix them, and it will help the product become more complete.
3.2.3 Organize weekly functional demos
Weekly product demos to see what the product has done, what needs to be fixed, and in which direction to make the project less risky.
3.3 Make sure to comply with customer requirements
3.3.1 Organize demo sessions for customers
Organize testing sessions for customers to always ensure that we have done according to customer requirements. Also, doing this demo with the product owner will help the product owner see if his product is correct, and it will also keep us from going too far on the project.
3.3.2 Synthesize questions about functional requirements to ask customers
We will synthesize the questions about the member's functional request to send to the customer, avoiding cases of unreasonable duplication of the submitted questions. 
3. Approach
3.1 Justification of the suitability of a Methodology or a Framework followed.
Angular: Let's start by looking at the information that Angular is a very clean architecture, and there will be three important elements to make an Angular: Class, dependency, and MVVM model (Model - View - View / Model).
Next, we should know that it will always use the ES6 class, and this is a bunch of very special properties so that it can automatically build all its important constructs. Furthermore, let's assume that now we want to create an Angular component. Then we'll create a class and add some essentials, or now we want to create an Angular module, and we will also create a class and add some necessary properties. So we can conclude that Angular will provide the artefact for us or mean a structure so that we can build each feature for the application.
In addition, its dependency is extremely powerful and only used when the application is needed, and while it is important to integrate the dependency, it is like an HTTP or Router, we just need to add it inside the constructor of the class.
The MVVM model also helps Angular gain an advantage in building client-side applications. Usually, there are 3 main things to pay attention to: the user interface, the source code that controls the interface, and the data model for an interface. Angular with MVVM completely distinguishes the above elements thanks to the MVVM model
The view is defined in a template that contains the HTML for a given component. The template can be the entire Layout or any piece in that Layout.
Models are defined as properties of the component class. Can be understood as data, based on that for the View to use to implement the view/model is the class that manages both the view as well as the model. The part of the code that will handle data retrieval, and perform user interactions on the view.
By applying the positives of the above components, Angular makes application development easier and more efficient. Core angular features
•	Data-binding: Automatically synchronizes data between model and view
•	Scope: These are connection objects between Controller and View
•	Controller: These are JavaScript functions that handle in conjunction with the Scope controller
•	Service: As I mentioned above, AngularJS uses APIs built from web services (PHP, ASP) to manipulate the DB.
•	Filters: Filters out the elements of an array and returns the new array
•	Directives: mark up DOM elements, that will generate custom HTML tags
•	Templates: display information from the controller, this is a component of views
•	Routing: switch between actions in the controller
•	MVC: Model divides separate components into Model, View, and Controller. This is a pretty cool model, but in Angular it's slightly reworked to resemble MVVM.
•	Deep Linking: This allows you to encode the state of the application in URLs so that it is bookmark able to search engines.
•	Dependency Injection: Angular makes it easier for developers to create apps to develop, understand, and test easily.
.Net: .Net Framework it will be run mainly only on Microsoft Windows developed by the famous technology company Microsoft. In addition, a special ability of it will interact with any programming language and there will be a very large class library called Framework Class Library (FCL). The .Net Framework executes programs in a software environment called the Common Language Runtime (CLR). This is an application virtual machine that provides services such as: memory management, security, and exception handling. Therefore, .NET Framework will always generate for us from 2 environments FCL and CLR. In addition, FCL provides user interfaces, database connectivity, data access, cryptography, network communication, digital algorithms, and web application development and web design. Programmers create software using combinations of libraries and .net source code. In addition, Microsoft has also created an integrated development environment of .Net which is Visual Studio.
The .Net Framework was created to accomplish the following goals:
•	To provide users with an object-oriented programming language that is compatible with most object storage and implementation codes.
•	To reduce software deployments and conflicts, promote secure code execution, and eliminate performance issues of scripting or interpreting environments by providing a code execution environment.
•	To make the developer experience consistent across multiple applications such as: web-based applications, Windows-based applications.
•	The .NET Framework can integrate with any other code, so it is possible to build all communication on industry standards. The universal runtime is the foundation of the .NET Framework, which provides core services such as: threading and removing, memory management, and promoting robustness and security. The basic principle of that runtime is the very concept of code management. Managed code targets runtime, unmanaged code doesn't target runtime.
The .NET Framework starts the runtime with managed code and can host it with unmanaged code to create a software field that has both managed and unmanaged features. The .NET Framework not only provides the server runtime but also supports runtime development. The NET Framework class library is a collection of all kinds of reusable that are tightly integrated with the common runtime. It is the object-oriented engine that provides the kinds of features from which managed code is executed. This not only makes the .NET Framework easy to use but also reduces the time to combine features.
For example: the libraries in the .NET Framework collections implement a set of interfaces from which you can develop your assemblies. And you can even combine it perfectly with the libraries of the .NET Framework.
From an object-oriented library of the .NET Framework that allows you to accomplish tasks such as: Data collection, string management, database aggregation, and file access. The .Net is used a lot in web design and specifically ASP.NET C#. This is a complicated language, so only professional web design services have .NET expert staff. The web app is an array that is done a lot by .NET. This is an array that other languages can hardly do perfectly and securely with .net.
 
4. Literature Review
4.1 Approach to literature searching
The project was found and developed at the software development company IZI, as well as the person who made it, the person who wrote this report, has been practicing and working here. This web development project was just a chance meeting with a customer and was trusted and assigned by the company and the customer to develop this project. In addition, this is the part of the report that will introduce the technologies, tools, frameworks, and architectures to be able to develop the most complete system possible. So, now let's go into detail one by one.
4.2 Web Technologies
The special thing in this project is the use of Asp .Net Core MVC, which is a programming platform developed by a large technology corporation, Microsoft. Therefore, it has a strong processing speed, fast page load speed as well as extremely high reliability. Besides, the C# programming language was developed and conceived by Microsoft's C and C++. Therefore, it is an essential part of the .NET Framework. In addition, this project will also integrate UI frameworks, CSS, and database solutions in real-time, restful API will use .Net Core, the project will save on cloud computing platform with docker, etc.
First of all, it is important to understand that the important part of this project is not just finishing the project and closing it as quickly as possible. It requires a lot of focus on managing and configuring the web server, learning the required technologies, logically linking, focusing, and developing to be able to connect them together, this maybe it will help to optimize its overall speed and performance.
In addition, according to Wikipedia, the web has stood the test of time and has been around for nearly 30 years and British scientist Tim Berners-Lee invented the first hypertext protocol for World Wide Web circa 1990 (Wikipedia, 2021). Immediately, in the 1990s the web was very developed. In addition, according to recent data reported by nghenhinvietnam.vn, more than 4.6 billion people are using the Internet globally since January 2021, and it is expected to increase (Hải, 2021).
Therefore, e-commerce websites on the web platform, especially the web, have developed a long process of nearly 30 years. However, the significant growth can be attributed to the rise of technology and the use of the internet by mobile phones, leaving developers with mobile-first development and design. Therefore, it helps to make the user experience better with today's technology era. But it is a fact that using it brings about efficiency and productivity, but it must be developed for cross-platform use. Easier to understand, if developing for Android, the iOS platform will not be usable. Therefore, a separate application must be developed to use it.
In addition, web development must combine many tools and use them. So this is a combination of many growth factors in technology and mobile for the best possible web usage.
4.3 Database Technologies
The first thing to note is that the project has one basic function, but it is equally important for the whole project, which is the ability to store and retrieve all kinds of data. Therefore, part of this project will always revolve around being able to use technologies that can help it in retrieving and storing the data contained in the product. In addition, it is imperative to successfully design the database, especially when it comes to security and efficiency work.
It is a fact that in 1970 Edgar F. Codd developed and designed the database. In addition, according to Wikipedia, a lot of academics have done the work of classifying systems in database management, and by 1980 relational databases had become popular (wikipedia, 2021).
In addition, in the 1980s databases were popular and the data related to this model were only columns and tables, and mostly used SQL to be able to write and query data furthermore, by the year 2000 there was a non-relational database which became more popular called NoSQL, because of the use of other types of query languages. In addition, NoSQL has the advantage of using schemas of one type which is unstructured data because it efficiently stores a cache in so many different ways.
4.4 Software Development Architecture
The important thing in this project will be based on a lot of different concepts when programming to be able to create a quality and reliable product. So the programming language and the stack will be used and applied when working on the project, which is very important and needs to be highly focused and streamlined with each other to be an extensible and scalable easy integration. In addition, doing this requires extensive experience and knowledge of the architecture of the software involved and the ability to enable the system to be deployed optimally and logically.
4.5 Development Methodologies
Interestingly, today we have a lot of methods used to develop software, and we can use and apply them to design and develop a complete system. In addition, we always have a fairly well-known methodology, the waterfall model, and it is also one of the oldest known models today. Not only that, we should know that it has a lot of different logical stages and will only happen in a certain sequence like a previous stage is done then only the next stage can start. Hence, some stages in its requirement are as follows Requirement, Design, Implementation, etc. We should note that it only works well when there is clear and well-understood information and is not suitable for the type of project that threatens to change the process.
There are problems with the waterfall method, but the opposite of it is that the interesting thing about the Agile method is that it can compensate for the shortcomings of the problem with the waterfall model. Its goal is to have more optimal adaptive methods of communicating with users continuously. Therefore, this is a very interesting thing and a lot of favourable benefits in potentially changeable projects.
Besides, when developing Agile it is also one of the terms to describe several methods used for development and uses its principles as an outline of the Agile manifesto. In addition, it has four main manifesto values:
1.	Interact with individuals across complete processes as well as various tools comprehensively.
2.	Documentation on the working software will be comprehensive.
3.	Interaction and cooperation are always concerned during the negotiation process in each other's contract.
4.	Always implement changes comprehensively and respond to them throughout the process compared to implementing only according to a given plan.
Therefore, we should know that the most popular Agile methodology is Scrum, DSDM, etc.
4.6 Designing human-computer interaction
First of all, every success of the project when developed and implemented is noticed, as well as being very careful about all the principles in the design of the interaction while using. In addition, the interface when designing will be optimized so that the UI (User Interface) and UX (User Experience) throughout the entire project in a simpler, more user-friendly way, and it will be based on many of the different principles outlined in the HCI method.
In addition, there is an HCI expert, Nielsen, who introduced 10 heuristics in 1994 in use for user interface design. Not only that, these 10 heuristics are always used during the measurement of the end-user needs, and the 10 heuristics will be listed below as a guideline to test the project's capabilities in this case.
1.	It is required that the status bar in the system be displayed
2.	Must be consistent in the system as well as outside, which means the real world.
3.	Always have control, as well as user freedom
4.	Guaranteed Standard, and it’s Consistency
5.	Make sure to prepare contingency plans when errors occur
6.	Noting the whole rather than recalling
7.	Always have flexibility throughout the process and achieve high efficiency
8.	Simple design is imperative
9.	Users can easily identify and correct errors that occur
10.	Always have the right to help and prepare relevant documents
Moreover, Nielsen has always calculated and argued that using and mastering other elements of the user interface is not the same as mastering it. Therefore, it requires us to grasp the so-called key components. Therefore, Nielsen has 5 components and calls it 5 core components, specifically as follows: Always learning, effective, remembering, making mistakes, and satisfaction. Not only that, Nielsen believes that the most important ability is Learning because his main concept is that the system must be easy to understand. Therefore, when the user experiences it must be easy and the user must learn and easily memorize it. Besides, Utilities are also one of the important parts because he thinks that they must be specific and work as calculated and serve the original purpose given. In addition, when designing must determine it must be useful and must follow the guiding principles.
4.7 Tools
Tools to be able to develop this project during implementation include: Github, Trello, visual studio, diagrams, Figma, etc. This is one of the well-known tools, with high stability throughout the project implementation, as well as with safety and avoiding as many risks as possible.
4.8 Market analysis
According to the electronic report of brandsvietnam, there was an electronic report indicating that Google Asia Pacific Partner, in 2016, our country had about 2.5 million businesses and small and medium-sized shop owners, including 2,462,000 units sold offline and 338,000 units sold online (Mai, 2018).
Vietnam's e-commerce revenue in 2017 grew by 35%, in terms of this growth rate, in the world Vietnam is only behind Thailand and Malaysia. In addition, according to Andrews’s research, there was recently a report saying that Vietnam is currently evaluated as one of the fastest-growing e-commerce markets, second only to Indonesia (Hiến, 2020). With high and continuous growth from 2015 onward, many people think that in 2020, the scale of Vietnam's e-commerce market is likely to reach 13 billion USD. This is completely reasonable when there are 68 million Internet users out of a total of 97 million people in Vietnam, which is the driving force behind the strong development of e-commerce. Besides, an E-commerce website has been and is the most popular sales trend worldwide today. Especially after the global disaster called COVID-19, selling on e-commerce websites has become even more essential for businesses to survive and develop in the digital age. : Taobao, Amazon, Tiki, sendo, etc.
With such positive data, it is also one of the very good conditions for retail and small business investors to shift their investment into the business segment, opening shops on e-commerce platforms.
To mention the E-commerce platforms, it is necessary to take a look at the 4 big giants that are "dominating" the market in Vietnam, which are Tiki, Lazada, Shopee, and Sendo.
Entering Vietnam's e-commerce market is not easy for retailers because the consumption habits of Vietnamese people are very different from the general situation.
Specifically, more than 80% of customers prefer to ship COD, which means that customers only pay when they see the goods and receive the goods.
This proves that customers still keep the habit of using cash and do not have the habit of paying online for many objective reasons. In addition, the fact that customers only prioritize COD shipping also shows that they don't put much faith in the quality of products purchased online in general and on E-commerce platforms in particular.
In short, the e-commerce website platform has also quite a potential to develop. If you grasp the psychology of customers and develop from those small factors, it can grow explosively. Moreover, in general, the shipping fee is also a big part of the customer's choice as well as the common ground and profit for small businesses.
5. Legal, Social, Ethical and Professional Issues and Considerations
The legal, social, ethical and professional cases below me will provide some specific provisions in the law as follows:
•	Under the constitution and laws of the Socialist Republic of Vietnam on the issue of intellectual property rights under Article 225, a fine of between 50 million and 300 million Vietnam Dong will be imposed, and a prison term of between 1 and 5 years in prison, if the rights of the author and related things are infringed.
•	Following article 159 of the penal code of the Socialist Republic of Vietnam regarding the confidentiality of correspondence, the safety of correspondence, telephone, telegram, or other cases of abuse and exchange of information Privacy or any other person's personal information, will be fined between 20 million and 50 million Vietnam Dong and imprisonment of 1 to 3 years imprisonment.
•	According to the terms and regulations as well as the amended and supplemented constitution on issues related to cyber security of the Socialist Republic of Vietnam including: cyber-attacks, cyber espionage, attacks on public information, etc. Those who violate will depend on the level of administrative or criminal handling, if causing damage, they must compensate according to the provisions of law.
In addition to the above issues, and many other legal provisions, we will strictly comply with the laws. In addition, there are some following laws we will also comply with
•	Law and contract terms
•	Information security law
•	Data protection law 
6 Requirements
6.1 Analysis of requirements
•	Function of login and registration: An important function indispensable for a professional website or application. In addition, this function helps users to create an account from buyers to save their purchase history and can comment and rate products.
•	Provide product information: Most customers today want to consult in advance information related to products and services such as: origin, model, selling price, warranty, delivery policy item, supplier address, etc. Next is contact to order. Therefore, for a website or a professional sales application, the first function must be to post and provide complete information about products and services for sale.
•	Search function: For any website or sales application, the search function is indispensable. When the number of products is high, customers only focus on one product, the search function helps users to access their products quickly in a short time based on keywords.
•	Product category classification function: For the most current sales website or application, large websites have a large number of products and a variety of types, making customers confused in searching and choosing, the function Categories help users categorize products quickly and specifically.
•	Sort function: This function helps users to sort products alphabetically, by price, and update time to help buyers find their products faster, and suitable for the money they need.
•	Cart function: The main feature of the shopping cart function is to help shoppers easily order their favorite items by entering personal information including full name, address, phone number, and some other requirements. Next, the information will be transferred to the seller, and the steps to check the order, delivery, payment will be done.
•	Remove products from the cart: The main feature of this function is to help shoppers easily remove unwanted products from the cart.
•	Increase or decrease the number of products in the cart: When the buyer wants to buy a large or small amount of products, the search for products to add to the cart takes too long. The function of increasing and decreasing the number of products in the cart helps users to increase the number of products added to the cart flexibly and quickly without losing much time.
•	Online payment function: It can be said that this is a necessary basic function for today's professional sales websites or applications, especially large sales websites. Therefore, customers can easily pay without waiting in line in front of ATMs or transaction counters to withdraw money and pay for goods.
•	Function to display product description images: For users to easily find a suitable product and ensure it is as desired, a website or a sales application needs to have this function and it helps Users can easily identify the product they want.
•	Discount promotion function: Aim to stimulate customers, increase customer conversion rate, and boost revenue. Therefore, during the development period, the indispensable promotion function helps your old customers, who will come back after the next purchase.
•	Product evaluation and comment: A product that is rarely used by many people, the rating and commenting function will do the job of building up the reputation and quality of the product.
•	Function to display related products: When customers navigate to a certain product, but they have not decided on that product choice, the function of suggesting related products helps users have a new choice, and maybe the user is also searching.
•	Contact and feedback function: A website or a small and large sales application must always have a user feedback function to help users respond to their opinions about products or services. Therefore, we can improve and meet user needs.
•	Function to link with social networks: Helps users to share their favorite or favorite products with friends and family. Therefore, this is also helping the company to widely distribute its products to the outside.
•	The function of managing the list of orders being placed: Helps buyers easily track the orders they have placed before.
•	Received order management function: Helps buyers manage their previous orders
•	Canceled order management function: This function is to manage the orders you have previously ordered for some reason. So you can re-order this canceled order
•	Order cancellation function: This function features when the buyer has a problem or changes his mind, the buyer can cancel the order he has placed.
6.2 Existing Solutions
6.2.1 Solution 1: Optimize the interface, focus on the product
When a buyer visits a website or sales application, the first thing that comes into the eyes of the user is the interface. Therefore, if you want to sell products, the interface must be beautiful, professional, and the image is clear.
Advantages:
•	Beautiful, professional interface to attract buyers
•	Users can easily find the products and content they want
•	Feel the easy-to-use interface without distractions when searching for products
Defect:
•	Focusing too much on the product can make some other ingredients go silent
6.2.2: Solution 2: Optimize product descriptions
Run ads or introduce products, the main purpose of which is also to lead users to the detailed product description page. The detailed product description helps users better understand the product and its benefits to the user. They will buy.
Advantages:
•	Users understand the benefits of the product
•	Create prestige and quality in products
•	Give buyers a feeling of wanting to read and see the product
Defect:
•	The number of customers is many, the preferences of each person's interface are sometimes different. So it is difficult to optimize the interface for each customer.
6.2.3: Solution 3: Optimize the contact information section
Another way to help increase credibility with customers is to display your phone number prominently on all pages, preferably at the top of the website. This lets people know you're not shady and they can buy from you with confidence. It also gives them the feeling that if there's any problem with your product or store, it's just a phone call away and they'll be there.
Advantages:
•	Create safety for buyers.
•	Users can get advice or Q&A immediately.
Defect:
•	Who uses contact information to affect the website and the company
6.2.4: Solution 4: Optimize and show enough incentives for customers
You can see that the top e-commerce sites today, all display policies/incentives that are beneficial to customers, such as free shipping, refund policy, etc. flexible payment... It's a great way to attract shoppers, give them extra motivation, and a good reason why to buy from your website.
Advantages:
•	Customers can quickly see the products on promotion
•	Attract customers
6.2.5: Solution 5: Optimize the price and shipping cart part
Things that are ambiguous and unclear will always be in a wave of scepticism and scepticisms. Therefore, displaying the price and shipping fee, users feel confident and know if the price they spend is suitable and within their ability.
Advantages:
•	Helping users to be proactive in finance
•	Create user's peace of mind about shipping costs without worrying about being scammed at the last minute of receiving goods.
Defect:
•	Product information changes constantly, sometimes the cart has not been updated yet
6.2.6: Solution 6: Optimize customer reviews and comments
If you already know that product reviews can improve sales by up to 18%, Oneup Web research shows that customer reviews and testimonials are considered a factor important in purchasing with 40.9% of respondents answering
Advantages:
•	Build product quality
•	Create buyer credibility
•	Increase product purchase rate
•	See user demand this item
Defect:
•	Bad comments can affect the product
•	Harassment or spam affects other shoppers.
6.2.7: Conclusion
Advantages:
•	Bring products to users fastest
•	Doesn't take much time, is flexible and proactive
•	Fast order processing
•	Flexibility in time, proactive shopping
•	Quick payment via e-wallets
Defect:
•	Non-internet security is less secure, easy to be penetrated
•	Customers cannot determine exactly what they want to buy
•	Customers can't see the product before paying 
7. Business Requirements
7.1 Overall Picture
 











Figure 1 Overall Picture
1.	Customer: customers who use the website's services
2.	Place an order on the website: Products ordered by the user along with user information retrieved from the database system are sent.
3.	Payment: User payment method will be checked and verified by the 3rd party translation system and authenticated by the user's account information if the user makes an online payment.
4.	Seller: The seller accesses his order management system to see the list of orders that the user has ordered. The seller is responsible for checking the order and confirming the user's order.
5.	Statistical system: Its sole task is to calculate the orders and processing, as well as the company's sales statistics. Next, is the job of forwarding the product to the shipper.
6.	Shipper: The company shipper will check the orders to be delivered and receive the orders.
7.	Product: These are the products that have been received by the shipper
8.	Process the order: The order processing process is constantly updated so that users know where their order has arrived.
9.	Delivery:  Deliver the goods the fastest and update the system to indicate that the order has been successfully delivered
7.2 Functional Requirements with MoSCoW prioritisation
7.3 Non-functional Requirements
8 Design
8.1 Architecture 
8.2 High Level Design









Figure 2 High Level Design
8.2.1	Assumptions 
8.2.2	Overall
8.2.3	Endpoints
Endpoint	What	Method
api/v1/ProxyApi/SelectAllByWhat	407	POST
api/v1/ProxyApi/SelectAllByWhat	500	POST
api/v1/ProxyApi/SelectAllByWhat	600	POST
api/v1/ProxyApi/SelectAllByWhat	700	POST
api/v1/ProxyApi/SelectAllByWhat	704	POST
api/v1/ProxyApi/SelectAllByWhat	708	POST
api/v1/ProxyApi/SelectAllByWhat	709	POST
api/v1/ProxyApi/SelectAllByWhat	710	POST
api/v1/ProxyApi/SelectAllByWhat	711	POST
api/v1/ProxyApi/SelectAllByWhat	712	POST
api/v1/ProxyApi/SelectAllByWhat	713	POST
api/v1/ProxyApi/SelectAllByWhat	714	POST
api/v1/ProxyApi/SelectAllByWhat	800	POST
api/v1/ProxyApi/SelectAllByWhat	1009	POST
api/v1/ProxyApi/SelectAllByWhat	1010	POST
api/v1/ProxyApi/SelectAllByWhat	1011	POST
api/v1/ProxyApi/SelectAllByWhat	1017	POST
api/v1/ProxyApi/SelectAllByWhat	1100	POST
api/v1/ProxyApi/SelectAllByWhat	1101	POST
api/v1/ProxyApi/SelectAllByWhat	1104	POST
api/v1/ProxyApi/SelectAllByWhat	1107	POST
api/v1/ProxyApi/SelectAllByWhat	1500	POST
api/v1/ProxyApi/SelectAllByWhat	2004	POST
api/v1/ProxyApi/SelectAllByWhat	2014	POST
api/v1/ProxyApi/SelectAllByWhat	2107	POST
api/v1/ProxyApi/SelectAllByWhat	2200	POST
api/v1/ProxyApi/SelectAllByWhat	2500	POST
api/v1/ProxyApi/SelectAllByWhat	2600	POST
api/v1/ProxyApi/SelectAllByWhat	2607	POST
api/v1/ProxyApi/SelectAllByWhat	2813	POST
api/v1/ProxyApi/SelectAllByWhat	2814	POST
api/v1/ProxyApi/SelectAllByWhat	2815	POST
api/v1/ProxyApi/SelectAllByWhat	2816	POST
api/v1/ProxyApi/SelectAllByWhat	2817	POST
api/v1/ProxyApi/SelectAllByWhat	2818	POST
api/v1/ProxyApi/SelectAllByWhat	2819	POST
api/v1/ProxyApi/SelectAllByWhat	2820	POST
api/v1/ProxyApi/SelectAllByWhat	2912	POST
api/v1/ProxyApi/SelectAllByWhat	2913	POST
/api/upload	 	POST
https://www.sandbox.paypal.com/xoplatform/logger/api/logger	 	POST
https://c.sandbox.paypal.com/v1/r/d/b/p1	 	POST
https://c.sandbox.paypal.com/v1/r/d/b/p2	 	POST

8.2.4	3rd party Services
8.3 Technology choices
8.3.1 Front End
8.3.2 Back End
8.3.3 Mobile App
8.4 Use case Diagram
Figure 3 Use case for customer
 
























Figure 4 Use case for admin 
8.4.1 Primary and Secondary Use-case scenario
 


















Figure 5 Secondary Use-case scenario 
8.5 Entity Relationship Diagrams




















Figure 6 Entity Relationship Diagrams  
8.5.1 Physical design
8.6 Wireframes for prototypes
8.7	Class Diagram








Figure 7 Class Diagram
8.8	Activity Diagram / Sequence Diagram
 
9 Implementation
9.1 Database
9.2 Front End
9.3 Back End
Endpoint	What	Method
api/v1/ProxyApi/SelectAllByWhat	407	POST
api/v1/ProxyApi/SelectAllByWhat	500	POST
api/v1/ProxyApi/SelectAllByWhat	600	POST
api/v1/ProxyApi/SelectAllByWhat	700	POST
api/v1/ProxyApi/SelectAllByWhat	704	POST
api/v1/ProxyApi/SelectAllByWhat	708	POST
api/v1/ProxyApi/SelectAllByWhat	709	POST
api/v1/ProxyApi/SelectAllByWhat	710	POST
api/v1/ProxyApi/SelectAllByWhat	711	POST
api/v1/ProxyApi/SelectAllByWhat	712	POST
api/v1/ProxyApi/SelectAllByWhat	713	POST
api/v1/ProxyApi/SelectAllByWhat	714	POST
api/v1/ProxyApi/SelectAllByWhat	800	POST
api/v1/ProxyApi/SelectAllByWhat	1009	POST
api/v1/ProxyApi/SelectAllByWhat	1010	POST
api/v1/ProxyApi/SelectAllByWhat	1011	POST
api/v1/ProxyApi/SelectAllByWhat	1017	POST
api/v1/ProxyApi/SelectAllByWhat	1100	POST
api/v1/ProxyApi/SelectAllByWhat	1101	POST
api/v1/ProxyApi/SelectAllByWhat	1104	POST
api/v1/ProxyApi/SelectAllByWhat	1107	POST
api/v1/ProxyApi/SelectAllByWhat	1500	POST
api/v1/ProxyApi/SelectAllByWhat	2004	POST
api/v1/ProxyApi/SelectAllByWhat	2014	POST
api/v1/ProxyApi/SelectAllByWhat	2107	POST
api/v1/ProxyApi/SelectAllByWhat	2200	POST
api/v1/ProxyApi/SelectAllByWhat	2500	POST
api/v1/ProxyApi/SelectAllByWhat	2600	POST
api/v1/ProxyApi/SelectAllByWhat	2607	POST
api/v1/ProxyApi/SelectAllByWhat	2813	POST
api/v1/ProxyApi/SelectAllByWhat	2814	POST
api/v1/ProxyApi/SelectAllByWhat	2815	POST
api/v1/ProxyApi/SelectAllByWhat	2816	POST
api/v1/ProxyApi/SelectAllByWhat	2817	POST
api/v1/ProxyApi/SelectAllByWhat	2818	POST
api/v1/ProxyApi/SelectAllByWhat	2819	POST
api/v1/ProxyApi/SelectAllByWhat	2820	POST
api/v1/ProxyApi/SelectAllByWhat	2912	POST
api/v1/ProxyApi/SelectAllByWhat	2913	POST
/api/upload	 	POST
https://www.sandbox.paypal.com/xoplatform/logger/api/logger	 	POST
https://c.sandbox.paypal.com/v1/r/d/b/p1	 	POST
https://c.sandbox.paypal.com/v1/r/d/b/p2	 	POST
Table 1 Endpoint API













Figure 8 Model-View-Controller
9.4 Deployment
Docker's job is to help build a virtualization mechanism, like running some virtual machines (VMware) that you're used to. The purpose is to create a separate environment (operating system, software, etc.) to easily manage, maintain, and move packaged software and code. An easier way to understand is that the command "docker run ..." will help run a "virtual machine" from a compressed file (containing the operating system, software, code ...) that has been created.
Content	Instruct
Install SQL Server Image	docker pull mcr.microsoft.com/mssql/server:2019-latest
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<YourStrong@Passw0rd>" `
   -p 1433:1433 --name sql1 -h sql1 `
   -d mcr.microsoft.com/mssql/server:2019-latest
Guide parameters	•	-e "ACCEPT_EULA=Y": Set the variable ACCEPT_EULA to any value to confirm your acceptance of the End User License Agreement. Required settings for SQL Server images.
•	-e "SA_PASSWORD=<YourStrong@Passw0rd>": Specify your strong password that is at least 8 characters long and meets SQL Server password requirements. Required settings for SQL Server images.
•	p 1433:1433: Map TCP port on host environment (first value) to TCP port in a container (second value). In this example, SQL Server is listening on TCP 1433 in the container, and this is exposed to port 1433 on the server.
•	--name sql1: Specify a custom name for the container instead of a randomly generated name. If you run more than one container, you cannot reuse the same name.
•	h sql1: We will be able to name all the container servers and it will be a lot clearer, if we can't specify what it is, it will default to the container ID is a randomly generated system GUID.
•	mcr.microsoft.com/mssql/server:2019-latest: Ubuntu Linux SQL Server 2019 container image.
View docker container	docker ps -a
Access to SQL Server containers	•	Using docker exec -it, this is the command that we can start a bash shell, and can interact inside all running containers. Also, in the following example sql1 is the name specified by the --name parameter when you create the container.
•	docker exec -it sql1 "bash"
•	Once we're inside the container, let's immediately hook it up to the local one with sqlcmd. Besides, Sqlcmd it won't be in a path and won't by default, so we have to specify only the full path.
•	/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<YourNewStrong@Passw0rd>"
Web Server on Docker	Deploying a web server is somewhat simpler. You need to prepare your source code in a directory and have the full config to SQL Server above.
Install nginx	•	docker pull nginx
•	Now run the following command, which is the same as the one above, but now we have added -v to create the binding mount volume. This will locally mount our local ~/site-content directory to the container running at:/usr/share/nginx/html.Run the command
•	docker run -it --rm -d -p 8080:80 --name web -v ~/site-content:/usr/share/nginx/html nginx
•	Open your browser and navigate to http://localhost:8080

9.5 Images
 
10. Testing
 
11. Evaluation
11.1 Summarised Key findings from the project
11.2 Recommendations for future development
11.3 Project Evaluation
14.4 Personal Evaluation
11.5 Conclusion
11.5.1 What went well?
11.5.2 What did not go well?
11.5.3 What have I learned from this project?
11.5.4 Future development
 
Bibliography
abit. (2020, 12 28). Chi phí ship Tiki khi mua hàng là bao nhiêu? Câu trả lời ngay tại đây! Retrieved 12 28, 2020, from https://blog.abit.vn: https://blog.abit.vn/chi-phi-ship-tiki/
Hải. (2021, 1 28). Số lượng người dùng Internet trên thế giới đạt 4,66 tỷ. Retrieved 1 28, 2021, from https://nghenhinvietnam.vn: https://nghenhinvietnam.vn/tin-tuc/so-luong-nguoi-dung-internet-tren-the-gioi-dat-466-ty-73789.html
Hiến, N. (2020, 3 26). Báo cáo Digital Marketing Việt Nam năm 2020: Quy mô thị trường có thể lên đến 13 tỷ USD! Retrieved 3 26, 2020, from https://andrews.edu.vn: https://andrews.edu.vn/bao-cao-chi-so-thuong-mai-dien-tu-viet-nam-2020/
HỒNG. (2021, 4 20). TP.HCM thu thuế thu nhập doanh nghiệp quý 1 tăng 6.136 tỉ đồng, cao nhất 5 năm. Retrieved 4 20, 2021, from https://tuoitre.vn/: https://tuoitre.vn: https://tuoitre.vn/tp-hcm-thu-thue-thu-nhap-doanh-nghiep-quy-1-tang-6-136-ti-dong-cao-nhat-5-nam-20210420194455301.htm
LOAN. (2020, 11 2). Bùng nổ mua sắm online thời Covid-19. Retrieved 11 2, 2020, from https://vneconomy.vn: https://vneconomy.vn/bung-no-mua-sam-online-thoi-covid-19-20201102124838357.htm
Mai, V. n. (2018, 12 30). [Video] Nhìn lại 20 năm hệ sinh thái bán hàng online. Retrieved 10 30, 2018, from https://www.brandsvietnam.com: https://www.brandsvietnam.com/congdong/topic/9987-Video-Nhin-lai-20-nam-he-sinh-thai-ban-hang-online
PHƯƠNG. (2021, 5 5). Thu ngân sách từ thuế tăng ở 3 khu vực. Retrieved 5 5, 2021, from https://dangcongsan.vn/: https://dangcongsan.vn/kinh-te/thu-ngan-sach-tu-thue-tang-o-3-khu-vuc-579779.html
Wikipedia. (2021, 6 11). World Wide Web. Retrieved 6 11, 2021, from https://vi.wikipedia.org: https://vi.wikipedia.org/wiki/World_Wide_Web

 
Appendix A – Project Proposal
 
Appendix B
 
Appendix C










	
