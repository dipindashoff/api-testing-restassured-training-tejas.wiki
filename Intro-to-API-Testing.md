What is an API?
An API, or Application Programming Interface, is a set of definitions and protocols that allow one application to communicate with another application.
APIs can be exposed through local files (such as a JAR file in a Java program, .H file in C/C++ programs, etc.) to allow two local applications to communicate with each other. This doesn’t require a network as the two applications are communicating within a single device.
What is a Web Service?
A Web service is a way for two machines to communicate with each other over a network. 
All Web services are APIs but all APIs are not Web services!
A web server running on a computer listens for requests from other computers. When a request from another computer is received, over a network, the Web service returns the requested resources. This resource could be JSON, XML, an HTML file, Images, Audio Files, etc.

What is REST API?
REST stands for REpresentational State Transfer.
It means when a RESTful API is called, the server will transfer to the client a representation of the state of the requested resource via HTTP protocol.

E.g. when a developer calls Instagram API to fetch a specific user (the resource), the API will return the state of that user, including their name, the number of posts that user posted on Instagram so far, how many followers they have, and more.
The representation of the state can be in a JSON format, and probably for most APIs this is indeed the case. It can also be in XML or HTML format.
E.g. Google Map embedded in 3rd party websites – play search API
Key terms:
Client — the client is the person or software who uses the API. It can be a developer, for example you, as a developer, can use Twitter API to read and write data from Twitter, create a new tweet and do more actions in a program that you write. Your program will call Twitter’s API. The client can also be a web browser. When you go to the Twitter website, your browser is the client who calls Twitter API and uses the returned data to render information on the screen.
Resource — a resource can be any object the API can provide information about. In Instagram’s API, for example, a resource can be a user, a photo, a hashtag. Each resource has a unique identifier. The identifier can be a name or a number.

The six parameters are:
API endpoint*
Method*
Rest Endpoint*
Headers*
Params
Data (Payload)
*required
What is Endpoint?
What the server does when you, the client, call one of its APIs depends on 2 things that you need to provide to the server:
An identifier for the resource you are interested in. This is the URL for the resource, also known as the endpoint. In fact, URL stands for Uniform Resource Locator.
The operation you want the server to perform on that resource, in the form of an HTTP method, or verb. The common HTTP methods are GET, POST, PUT, and DELETE.
E.g.
Endpoint = Unique Phone number; 
Where baseURL = Country code, resource = STD Code, parameter = Phone Number
Endpoint Syntax: baseURL/resource?parameters 
Reference: 
https://rapidapi.com/blog/api-vs-web-service/?utm_source=google&utm_medium=cpc&utm_campaign=DSA&utm_content=1t1&gclid=Cj0KCQiArdLvBRCrARIsAGhB_syT2KlEbUWu89BWC3SnsDFpopfsnHz_gTZOFMi2urbtq2jluolnsAMaAlbsEALw_wcB
https://blog.yellowant.com/rest-api-calls-made-easy-7e620e4d3e82
HTTP Methods
CRUD
C - Create -> POST (create)
R - Retrieve -> GET
U - Update -> PUT (create + update)
D -  Delete -> Delete

Download POSTMAN (Rest Client) from Chrome Apps as a plugin or as a desktop client from Postman website.
URI = URL (EndPoint URL) + Service URL
https://youtu.be/Vnx2uBtn_bQ?list=PLFGoYjJG_fqp891lruz5fCRPWsDtEXJky&t=2202
