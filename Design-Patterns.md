# Singleton

**Pattern:**  
<img width="630" height="411" alt="Singleton Pattern" src="https://github.com/user-attachments/assets/3e8c8b85-eb7c-4a6e-bf5f-50b8f7e8caa5" />

**Our Implementation:**  
<img width="340" height="310" alt="Our Singleton Implementation" src="https://github.com/user-attachments/assets/3b24738f-466a-4425-a69a-c03e593231ae" />

**Used in:** `backend/src/database.ts`  

**Purpose:**  
The `Database` class is mainly responsible for establishing a connection to the actual database using Sequelize and for defining the corresponding models and foreign key relationships.  
There should only be one connection to the database throughout the entire application (otherwise, significant overhead could occur).  
To avoid this overhead, the database is implemented as a Singleton.

---

# Template Method

**Pattern:**  
<img width="560" height="480" alt="Template Method Pattern" src="https://github.com/user-attachments/assets/c1b4edbf-01cd-403b-b11a-3a830c792033" />

**Our Implementation (without parameters/return types)¹:**  
<img width="820" height="540" alt="Our Template Method Implementation" src="https://github.com/user-attachments/assets/f02fd8c0-cd68-4a63-8965-e7bd1005cd63" />

**Used in:** `backend/src/payment.ts` and all classes in the directory `backend/src/payment-services`  

**Purpose:**  
Each of the different payment services follows the same basic procedure: the country and payment details must be validated before the actual payment process begins.  
This sequence is consistent across all three payment services, but the **implementation of each step varies significantly** (due to different APIs, data formats, etc.).  
To avoid duplicating code and to allow for easy integration of new payment providers in the future, the **Template Method Pattern** is used.

This pattern works by defining the overall structure of the payment process in an abstract `PaymentController` class, while leaving the actual implementation of each step to its subclasses.  
Each subclass must implement these steps individually, but they do not change the general sequence of the payment flow.

---

¹Note: The method `synchedApiCall()` is now deprecated and no longer appears in the project.