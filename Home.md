
# ESTORE OVERVIEW
The Registrations, of each store is then bounded to each stores orders. This bounded Context is partially responsible for registration of each EStore Applicant, and the Data Entry Point for that Store Enter the Sales Items it intends to sell. In the Store Registration bounded Context, a (store owner) purchases a portion of the Data Customer base, it is this footprint which elaborates upon the entry point of the application.  

EStore the application relied heavily on DDD architecture, and lightly sprinkled the CQRS to manage the potential growth in the market of a Shared Customer Base platform that is known as yurEstore. 

The Registration process was created to painless as possible for new registrations. The ability to attach existing store users to that new store by the GPS location of the USER is one metric which allows each store yo be part of a network of stores which internally markets the small store to a wider market, thus breaking the localized mentality of small business platforms into a localized wide area of potential customers who were previously unaware of your business who buy food, and specialty retail items in that area. In addition to shared data marketing logistics, the store buyer now has access to all other stores in that area as they become targeted to shop within this network of stores.

Because the REGISTRATION is the first bounded context addressing my development. I has to implement some infrastructure elements of the system to support the domains functionality. These include command and event message bus and a persistence mechanism for aggregates.

The assitional features are including support for WAIT LISTING reservations, as well as, WAIT TIME ORDER in delivery. whereby requests for reserved tables are placed on a wait list if there are none available, (for walk-ups) and the reserved List of Reservations enables the business customer to set various types of opportunity to seating a guest, or in placing the order online for delivery.
