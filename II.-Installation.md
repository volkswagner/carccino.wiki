Carccino heavily relies on the DocTypes and functions of ERPNext. Thus, ERPNext must be installed before installing ERPNext. The process of installation is as follows:

1. Install ERPNEXT by running the following commands in the bench console (ref: [https://github.com/frappe/erpnext](https://github.com/frappe/erpnext)):  
   1. ```bench get-app https://github.com/frappe/erpnext```  
   2. ```bench \--site \<sitename\> install-app erpnext```  
2. Install Payments by running the following commands in the bench console (ref: [https://github.com/frappe/payments](https://github.com/frappe/payments)) :  
   1. ```bench get-app https://github.com/volkswagner/carccino```  
   2. ```bench \--site \<sitename\> install-app carccino```  
   3. ```bench \--site \<sitename\> migrate```  
   4. ```bench \--site \<sitename\> build```
   5. ```bench restart```