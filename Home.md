**Welcome to the ProyectoIntegrador1-EAFIT Wiki!**
1. Introduction

1.1. Purpose
The purpose of this application is to facilitate the commercialization of agricultural products and livestock auctions, acting as an intermediary between farmers and larger franchises. The platform will provide tools to manage sales, facilitate communication between buyers and sellers, and optimize transportation and logistics processes.

1.2. Scope
This software will cover two main functionalities:

Intermediation in the sale of agricultural products
Farmers will be able to register and publish their products.
Buyers will be able to view available products and place orders.
Delivery logistics will be facilitated through coordination with transporters.
Intermediation in livestock auctions
Online auctions will be enabled for buying and selling livestock.
The application will allow real-time bidding management.
Communication between buyers and sellers will be facilitated.
Transportation of sold livestock will be arranged.
The application will benefit both small producers and large franchises, improving commercialization and reducing traditional intermediaries.

1.3. Product Overview
1.3.1. Product Perspective
This system will integrate with external tools for payment management, logistics, and communication, ensuring that transactions are secure and efficient. Additionally, it will interface with transportation systems to coordinate the delivery of products and livestock.

1.3.2. Product Functions
User registration (farmers, buyers, and transporters).
Publication of agricultural products with prices and availability.
Management of livestock auctions with real-time bidding.
Messaging platform for communication between buyers and sellers.
Logistics coordination for the delivery of products and livestock.
1.3.3. User Characteristics
The platform users include:

Farmers and small producers with basic technology knowledge.
Buyers and franchises with experience in agricultural trade.
Transporters who will facilitate the delivery of products and livestock.
The interface will be intuitive so that any user can use the application without advanced technical experience.

1.3.4. Limitations
Dependence on an internet connection to access the platform.
Logistical restrictions in rural areas with difficult access.
Government regulations on the commercialization of livestock and agricultural products.

1.4. Definitions
Auction: A process in which buyers place bids for a product or livestock, and the highest bidder wins.
Intermediary: A platform that facilitates connections between sellers and buyers without owning the products.
Bid: An offer made by a buyer in an auction.
Logistics: Planning and execution of the transportation of products or livestock.

2. References
Agricultural product commercialization regulations.
Regulations on livestock sales and transportation.
Online payment technologies.
Security standards for web applications.

3. Specific Requirements
3.1. External Interfaces
User Interface: Web and mobile application with intuitive navigation.
Payment Interface: Integration with payment gateways such as PayPal or Stripe.
Messaging Interface: Real-time chat for user communication.
Logistics Interface: Connection with transportation services to coordinate deliveries.
3.2. Functions
At least 20 functional requirements will be defined, including:

User registration and authentication.
Product publication and inventory management.
Creation and management of auctions.
Real-time notifications for bids and purchases.
Online payment processing.
Coordination of product and livestock transportation.

3.3. Usability Requirements
Accessible interface for users with little technological experience.
Platform optimized for mobile devices.
Online support and assistance system.
Integration with voice assistants for ease of use.
Interactive guides for registration and platform usage.

3.4. Performance Requirements
Support for at least 1,000 concurrent users.
Transaction processing in less than 2 seconds.
Low latency in real-time bid updates.
Automatic data backup every 24 hours.
System availability of 99.9%.

3.5. Logical Database Requirements
Relational database structure for products, users, and transactions.
Record of bid and purchase history.
Referential integrity between users, products, and transporters.
Encryption of sensitive data such as credentials and payments.
Data retention policies for 5 years.

3.6. Design Constraints
Compliance with security standards for e-commerce.
Compatibility restrictions with browsers and mobile devices.
Dependence on third-party services for payments and logistics.

4.0.
(Video recordings are missing but will be completed within the next day.)

5.0. Functional Requirements (FR)
User Module
FR01 - User Registration: The system must allow farmers, buyers, and transporters to register with an email and password.
FR02 - User Authentication: Users must log in with their email and password, with an account recovery option.
FR03 - Profile Management: Users can edit their profile, including personal information and preferences.
Product Sales Module
FR04 - Product Publication: Farmers can upload product information, including name, price, quantity, and description.
FR05 - Product Catalog: Buyers can browse and filter products by category, price, and location.
FR06 - Order System: Buyers can add products to a cart and generate a purchase order.
FR07 - Purchase Notifications: The system will send notifications to the seller when a buyer places an order.
Livestock Auctions Module
FR08 - Auction Creation: Farmers can create auctions with livestock information, base price, and duration.
FR09 - Real-Time Bid Management: Buyers can place bids in real-time and view bid history.
FR10 - Automatic Auction Closing: The auction will end when the time expires, and the highest bidder will be notified.
FR11 - Auction Purchase Confirmation: Once the auction ends, the seller can accept or reject the sale to the highest bidder.
Logistics and Transportation Module
FR12 - Transporter Registration: Transporters can register and offer transportation services.
FR13 - Transporter Assignment: The system will suggest available transporters for product or livestock delivery.
FR14 - Delivery Tracking: Users can track the delivery status in real-time.
FR15 - Delivery Notifications: Alerts will be sent to buyers and sellers about the transportation status.
Payments and Security Module
FR16 - Payment Gateway Integration: The system will allow electronic payments through platforms such as PayPal or Stripe.
FR17 - Invoice Generation: Upon completing a purchase, a digital invoice will be automatically generated for both the buyer and seller.
FR18 - Fraud Protection: Security measures will be implemented to prevent fraudulent transactions.
Communication Module
FR19 - Real-Time Chat: Buyers and sellers can communicate via an integrated messaging system.
FR20 - Support and Assistance: A support system will be available where users can request help or report issues.
Additional Notes
Weekly meetings have been scheduled with the team for Saturdays at 4 PM, and records will be kept here.


