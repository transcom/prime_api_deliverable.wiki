
| **Term** | **Definition** |
| :------: | ----------|
| CAC | Common Access Card. Standard identification for active duty uniformed Service personnel, Selected Reserve, DoD civilian employees, and eligible contractor personnel. |
| Counseling | Involves the Prime determining which shipments make sense based on the customer’s entered info in the MTO, and scheduling pick-up dates. The Prime will return shipment(s) to MilMove for approval by the TOO after counseling. |
| ETag | Value that uniquely identifies the state of an object. It will change every time the object is updated. Updates to an object will require that this ETag be passed in with the If-Match header. Client should store the value. |
| GHC | Global Household Goods Contract |
| If-Match | Key/Value pair passed in the header of a PUT or PATCH request. The value is the same as the ETag. Optimistic locking is implemented via the `If-Match` header. If the header does not match the value of the ETag resource on the server, the server rejects the change with a `412 Precondition Failed` error. |
| Move Order | Comes from a Service e.g. Army, Air Force, Navy, etc. and authorizes a customer to Move from one location to another. |
| Move Task Order (MTO) | A Move Task Order is the task order MilMove sends to the Prime contractor to order the work for a particular customer move. This includes the management fee, counseling, packing, line-haul & delivery. |
| Payment Request | Request sent by the Prime for reimbursement of a set of Service Items on an MTO. A Payment Request can have anywhere from 1 Service Item, to all of the Service Items on a single MTO. |
| Prime | The winning contractor who will manage all the military moves. |
| Service Item | Services the Prime can bill for. Must be approved by the TOO before the Prime can submit a payment request (MilMove will auto-reject without pre-approval). There are three types of service items: MTO-level service items, standard service items and accessorial service items. |
| Accessorial Service Items | There are three accessorials in the GHC: Crating, Shuttle Service, and Storage in Transit (SIT). The Prime has to request these service items with a justification and the TOO has the option to approve or deny them.  |
| MTO-Level Service Items | Overhead fees that fall into two categories: Management Services Fee, added to all MTOs by the TOO, and Counseling Fee, added to MTOs by the TOO if the Prime is doing the counseling. |
| Standard Service Items | Service items that are standard to a particular type of shipment. These service items are added to the MTO when the shipment is approved. If a shipment is canceled before the pack date, these service items should be un-approved. |
| Task Order | A generic term for ordering services from a contractor. Move Task Orders is a type of Task Order. |
| TIO | Task Invoicing Officer. Responsible for evaluating payment requests to make sure the Prime has provided the proof services were performed. |
| TOO | Task Ordering Officer. Responsible for generating Task Orders and ‘ordering’ shipments and service items such as crating, shuttle service and SIT. |
