# Messaging between Vaults of Different Types

I create a new demo in the context of e-commerce (I call it V-Commerce) [1], where each vault can have different types. Each actor/vault can have one of these types; Customer, Shop, Warehouse, or Courier. Of course, every type of vaults has its unique services which can be called by other types. Some of the available services are:

1.    Customer: ***getBillingAddress***, ***getShippingAddress***.
2.    Shop: ***getItems***, ***createOrder***.
3.    Warehouse: ***getItemQuantity***, ***receiveGoods***, ***issueGoods***, ***getOutboundAddress***.
4.    Courier: ***deliverGoods***, ***trackDelivery***.

![VCommerce Sequence Diagram](https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/master/images/vcommerece.svg)

In this demo's context, the Warehouse is run by another company independent from the Shop. The Shop decided to do so since it doesn't have enough resources to manage its own inventory. So it outsourced its inventory to an inventory company.  So the scenario of the demo runs as follow. 

The Shop issues a goods receipt order to the Warehouse indicating that goods are arriving and it should prepare to receive the goods. This is done by calling the ***receiveGoods*** service. When the goods are received by the Warehouse, their quantities are automatically increased. The ***receiveGoods*** returns a *GoodReceiptConfirmation* telling the Shop what and how many items are actually received. 

A Customer then visits the online store of the Shop and decides to browse the available items. The activity invokes the ***getItems*** service of the Shop. The service also calls another service that belongs to the Warehouse; the ***getItemQuantity*** to get the up-to-date stock of each item requested by the Customer. The Warehouse returns the items and their quantities to the Shop. The Shop then passes the information to the Customer. 

The Customer decides to create an order by invoking the Shop's ***createOrder*** service (the payment process of this order is excluding to simplify the demo). The Shop receives the order and does some validation (e.g., the availability of the ordered items). If everything is okay, the Shop proceeds by invoking the Warehouse's ***issueGoods*** service, basically, telling the Warehouse to prepare and issue the items (reduce the items' quantities) and move them to the shipping port/picking station. Once the goods issues order has been confirmed by the Warehouse, a *goodsIssueConfirmation* is sent back to the Shop. 

After that, the Shop creates a shipping order and then calls the Courier's ***deliverGoods*** service. The shipping order contains the public keys of the Customer and Warehouse. These keys are to be used by the Courier to get the outbound address of the Warehouse to pick up the goods and the shipping address of the Customer to deliver them. This service returns a tracking code to the Shop. The Shop attaches the tracking code to a *CustomerOrder*, the returned document of the ***createOrder*** service called by the Customer. Therefore, the Customer can also track the delivery.  

I have to make two main changes to accommodate communication between vaults of different types.

1.    I have to introduce annotation *@vaultage(requester = "names of classes")*  to an operation/service to indicate the receiver classes of the service. Otherwise, the generator doesn't know for which classes it should generate the **MessageHandler* for the operation in **MessageResponseHandler* class (in *gen* directory) [2]. If not, we would have the message response handler in every class of vaults. For example, the *@vaultage(requester="Customer, Shop")* on the  *trackDelivery(String trackingId)* operation indicates only classes Customer and Shop that are able to receive the delivery status response returned by a Courier [3]. 

2.    The type of requester is changed from vault Class to String in **MessageRequestHandler* in [4]. The old version is the commented lines. This is to accommodate that vaults can message each other regardless of their types.

**Some New Challenges:**

1.    What if the return value of a service/operation is returned to the requester in partial. For example, in the ***createOrder*** service above, the Shop has to wait to get the tracking order from the Courier before sending the *CustomerOrder* to the Customer. In the real world, a customer might receive different documents separately at different times (e.g., invoice, payment receipt, delivery track code, etc.) after submitting an order. One solution is to use composite operations/services.

2.    We can use blockchain technology to protect transactions, such as the transactions mentioned above. For example, the quantities of items should be protected from tampering. Hyperledger Fabrics [5] can be a good solution for this case since it is designed for the business context [6].

3.	In the current implementation, we develop different types of vaults in the same project. There could be a condition where the different types of vaults are developed separately in different projects by different teams or organisations. How do we address this? One solution is to export a versioned Jar file that contains the interface of a vault. Other teams can use it to integrate the vault into their projects. In consequence, should the Vaultage message also contain the type/class of the sender vault? It helps to determine the class/type of the sender.

**References**

1.    https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.demo.vcommerce/model/vcommerce.emf#L1-L133
2.    https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.generator/generator/ResponseMessageHandler.egl#L41
3.    https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.demo.vcommerce/model/vcommerce.emf#L55
4.    https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.generator/generator/RequestMessageHandler.egl#L23-L25
5.    https://github.com/hyperledger/fabric-sdk-java
6.    https://www.edureka.co/blog/hyperledger-vs-ethereum/#:~:text=The%20most%20essential%20distinction%20between,leverages%20blockchain%20technology%20for%20business