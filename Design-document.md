[LiquidLight Node Editor]

Introduction:
This project is a general program that allow to manage data flow. It can be adapted by the admins to achieve any goal.
It is based on a node editor, with boxes linked with eachother. 
The idea is to offer a general interface that companies can use and extend to achieve any goal they have. 
The node editor will be made of an admin dashboard where the company can define nodes that will run javascript code.
These nodes will the available to the end users who will use them to design node graph, routing the information throug nodes to achieve the transformation they need.
The node definition will allow us to specify the inputs, outputs, internal function as well as rendering of the node.

System architecture:
That app will be based on a single frontend, a single backend and a database.
The frontend will be based on React with Next, typescript and use react-flow as the node library.
The backend will be a C# .Net 6 app based on the clean architecture, EntityFramework, MediatR and SignalR.
The database will be a SqlServer database; it will store the data for users, node templates, company style and allow for multiple companies un a single DB.

Detailed design:
	Technology stack:
		Frontend: React, Next, TypeScript, react-flow
		Backend: C# .Net 6, Clean Architecture, EntityFramework, MediatR, SignalR
		Database: SqlServer
Data storage:
	The SqlServer database will store data for users, node templates, and company styles.
	The database will support multiple companies in a single instance, with data separated by company.
	EntityFramework will be used as the ORM to interact with the database.
User authentication and authorization:
	The backend will handle user authentication using the industry-standard JSON Web Tokens (JWTs) approach.
	The backend will also implement role-based authorization to control access to different parts of the system.
	The frontend will communicate with the backend using secure HTTP (HTTPS) to protect user data.
User interface design:
	The user interface will be based on React and use the Next framework for server-side rendering and performance optimization.
	The user interface will use the react-flow library to provide the node editor functionality, including creating, linking, and managing nodes.
	The user interface will support customization by the company to match their branding and style guidelines.
API design:
	The backend will expose a RESTful API for the frontend to interact with.
	The API will use JSON as the primary data format for requests and responses.
	The API will use JWTs for authentication and authorization, with different endpoints requiring different levels of access.
Third-party integrations:
	The system may integrate with external services to provide additional functionality, such as machine learning or data visualization.
	These integrations would be handled through the API, with the backend making calls to the external service and returning the results to the frontend.
	Any necessary authentication and authorization for the external service would be handled by the backend.
Performance and scalability:
	The system will be designed to handle a high volume of requests and large amounts of data.
	The backend will implement caching and other performance-enhancing techniques to ensure the system remains responsive.
	The system will be designed to be horizontally scalable, with the ability to add additional instances of the backend and frontend to handle increased load.
	