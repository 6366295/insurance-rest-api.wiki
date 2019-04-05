Design document for the software in this repository. The end result should be a piece of end-2-end software, where customers can apply for some generic insurance.

# Change History

# Participants

List of participants of using this software

* Customer
* Insurance Company

# Functional Requirements

Insurance Company: 
* They have insurance products
* They need to add those products to the system
* They need to see customers data and what products they have applied for

Customer:
* They want to apply for insurance
* They need to see what products the insurance company have (options etc.)
* They need to see own data and what products they have applied for

# Context Diagram

The software makes use of the REST architectural style, which inherently uses the Client/Server design pattern. Benefit of such a design is that it makes it easy to add more clients to the system.

![](https://raw.githubusercontent.com/6366295/insurance-rest-api/master/images/ContextDiagram.png)

# Technical View - Insurance REST API

The API gets a request from a client, API responds.

![](https://raw.githubusercontent.com/6366295/insurance-rest-api/master/images/TechnicalView.png)
