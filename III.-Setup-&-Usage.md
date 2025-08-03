Template docs must be created first, as Repair Order imports data to populate some fields. Once the template docs are set up, Repair Orders can be generated and the workflow can start off.

## Making a Service Template

Service Template is a template doc that defines a service type offered by the company.

1. Create a new Service Template doc.  
2. Enter a float value for the qty field. The float value represents time in hours and minutes — the hours is the number before the decimal and the minutest is after.  
3. Select an Item for the ```service_item``` field. The Item will function as the service charge when the Repair Order is invoiced.  
4. Write details about the template under ```template_description``` if needed.  
5. Associate Items with the service in the ```parts_and_supplies``` table.  
6. Save the doc.

## Making a Checklist Template

Checklist Template is a template doc that functions as a blueprint for inspection checklists.

1. Create a new Checklist Template doc.  
2. Select an Item for the ```labor_item``` field. The Item will represent the inspection charge when the Repair Order is invoiced.  
3. Enter an ```amount``` for the fee field. This will be the rate of the Item in the Sales Invoice.  
4. Add at least one entry for the ```checklist_template_items``` table.  
5. Save the doc.

## Setting Up Carccino Settings (Optional)

Default values can be set for the Service Template and Repair Order so repetitive data don’t need to be entered multiple times.

* To autopopulate the ```price_list``` field in a new Service Template, set a value for the ```default_price_list field``` in Carccino Settings.  
* To automatically check/uncheck the ```is_billable``` field in a new Service Template Part/Supply, tick/untick the ```default_is_billable``` field in Carccino Settings.  
* To autopopulate the ```workshop``` field in a new Repair Order, set a value for the ```workshop``` field in Carccino Settings.


## Making a Vehicle Model

A Vehicle Model consists of a make and model. The Make and Model are also DocTypes of their own with single fields that determine their ID/name.

1. Create a new Vehicle Model doc.  
2. Select a doc or create a new one for the ```model``` field.  
3. Select a doc or create a new one for the ```make``` field.  
4. Save the doc.

## Creating a Customer Vehicle

A Vehicle Model can be linked to a Customer through the Customer Vehicle DocType. The Customer Vehicle will then be used for making a Repair Order.

1. Create a new Customer Vehicle doc.  
2. Select a doc or create a new one for the ```customer``` field.  
3. Enter the ```license_plate_number``` and the ```year```.  
4. If necessary, set a value for the vehicle ```color```, ```type```, ```engine_number```, ```chassis_number``` and ```VIN```.  
5. Save the doc.

## Making a Repair Order

The Repair Order is the main DocType that documents the whole process of the repair. 

1. Create a new Repair Order doc.  
2. Choose a Customer Vehicle to automatically fill in the ```customer```, ```make```, ```model```, ```license_plate```, and ```year``` fields. Other fields may also be filled if they are set in the selected ```customer_vehicle```.  
3. Under the ```complaints``` table, add a customer statement.  
4. Add ```service``` and ```parts_and_supplies``` by clicking the ‘Add Service and Parts from Template’ button. Customize the import by doing the following:  
   1. From the *Select a Template* pop-up, choose a Service Template to fill in the ```service_items``` and ```parts_and_supplies``` tables.  
   2. Edit the ```quantity``` for ```service_item``` and ```parts_and_supplies``` as needed.  
   3. Click the ‘Add’ button.  
5. Save the doc. Saving at this step is crucial as it is required for adding a checklist.   
6. Add an inspection checklist by deriving from a template or by adding a row in the ```checklists``` table. To derive from a template, click the ‘Add Checklists’ button and do the following:  
   1. From the *Select Checklists* pop-up, check the row/s of the Template the checklist/s will be based on.  
   2. Click the ‘Add’ button.   
7. Fill in the ```faults```, ```driver_statement``` and ```repair_advisor_instructions``` fields if necessary.  
8. Save the doc again.

## Completing a Repair Order

The Repair Order is only considered complete once the services are rendered and the inspections are accomplished.

1. Open the Repair Order doc to complete.  
2. Mark the services and inspections complete by:  
   1. navigating to the *Active Services* section and ticking the checkbox of all the Service Template pills; and  
   2. navigating to the ```checklists``` table and tick all the ```is_completed``` checkbox to mark a checklist as complete.  
3. Finally, set the ```status``` to Completed.  
4. Save the doc.

## Invoicing

When a Repair Order is complete, it will be ready for invoicing.

1. Open the Repair Order doc to invoice.  
2. Click the ‘Create Sales Invoice’ button.  
3. The page will be redirected to an unsaved Sales Invoice. Verify the information and save the doc.  
4. Submit the doc. If payment is sent, create a Payment Entry against it. Doing so will close the Repair Order.  