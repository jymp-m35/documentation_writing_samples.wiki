h1. Create a stuffing request

Create a stuffing request to pre-advise and manage cargo stuffing to a container. For more information, see _Stuffing operation_.

When you create a stuffing request, you need to enter the following details:

* Request details, such as the invoice option, customer name, and contact details.
* Container details, such as the container number and quantity.
* Cargo details, such as the description, commodity information, package type, and quantity.
* Additional services required during stuffing, such as palletizing of cargo.

After you create the stuffing request, you can upload attachments, add more cargo details, and update other request details. 

NOTE: Currently, stuffing request only supports breakbulk cargo. Additional cargo types will be supported in future software updates.

h2. Prerequisites

Before you create a stuffing request, make sure of the following:
*The assigned cargo is received at the CFS facility using a cargo receive request. For more information, see _Cargo receive management_.
*The assigned container is nominated to a liner booking. For more information, see _Liner booking management_.

h2. Procedure

To create a stuffing request:

# Go to *GC/CFS > Request*.
# Click *Create Request*.
# Select *Stuffing* as the request type.
# Select *Export* as the request purpose.
# Enter the key request details in the following fields. Then, click *Next*.

| *Field* | *Description* | 
| *Customer* | The name of customer who requested the stuffing service  | 
| *Receive By / Nbr* | The booking or container number assigned to the stuffing request. If you only need to assign one container to the request, select Container and enter the container number. If you need to assign multiple containers from one booking, select Booking and enter the booking number |
| *Booking Operator* | The declared line operator in the associated liner booking. |
| *Vessel Visit* | The vessel visit associated with the liner booking. This field only appears when Receive By is set to Booking |

NOTE: Before you click *Next*, make sure to enter the correct key details. Once you go to the next page, you can no longer return to make corrections.

# Enter the additional request details in the following fields:
| *Field* | *Description* |
| *Invoice Option* | The invoice type of the stuffing request based on the payment method. If the invoice will be paid on the spot, select Prepaid. If the invoice will be paid at planned billing cycles, select Postpaid. |
# In the *Container Information* section, enter the quantity of the assigned container in the *Request Count* column.
# Fetch the records of the cargo assigned to the stuffing request:
## In the *Cargo Pickup Details* section, click *Action > Get Cargo Detail*.
## Click *Search By*, and then select *Generic Description*.
## Enter the description of the cargoes you want to nominate, and then click *Confirm*.










































































