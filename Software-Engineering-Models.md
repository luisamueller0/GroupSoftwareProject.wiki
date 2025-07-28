# **Class Diagrams**

## Backend Class Diagrams

### "Current State" (Snapshot approx. 23.06.23)
_(Click to enlarge)_  
[![Click to enlarge](https://github.com/user-attachments/assets/d9a7db17-ed59-4b67-8533-edf1ffd4933f)](https://github.com/user-attachments/assets/d9a7db17-ed59-4b67-8533-edf1ffd4933f)

This diagram models the class structure in the backend, which is mainly responsible for managing data and handling payment processes. The focus here is not on individual attributes/methods (which are taken directly from the current state of the code), but rather on the interaction between the classes:

Broadly speaking, the classes responsible for data management can be divided into three groups: the underlying `Database` class, the manager classes, and the controller classes.

The `Database` class is only responsible for setting up the connection to the actual database and its models. Since there should only be one such connection, it is implemented as a Singleton.

The various manager classes (`UserManager`, `TicketManager`, `LocationManager`, `EventManager`) each use an instance of this database class to access and modify their models. These instances are passed as attributes and modified through the manager's methods. Their goal is to handle reading and writing of semantically related data (e.g., `UserManager` handles creation, modification, and retrieval of users in the database).

The controller classes (`AuthController`, `TicketController`, `AttractionController`, `EventController`) use the respective manager classes to access the data. Their purpose is to define the API routes through which users, tickets, attractions, and events are queried or modified. For instance, the `getEvents` method in the `EventController` retrieves all events from the database via the `EventManager` and passes them to the frontend.  
Note that the `TicketController` class also uses the `UserManager`, since it must access user data internally.

Separate from these three groups is the `PaymentController` class, which exclusively handles API requests for the payment process. It contains three methods for the three possible payment providers to validate the country and data and to process the actual payment.

### Identified Issues in Current State

To make the changes in the "desired state" diagrams more visible, the current issues and weak points in the class structure are listed here:

- Some methods in the manager classes (e.g., `getEventsWithLoc(): void | string`) lack type safety and could use semantically appropriate return types.
- `TicketManager` contains methods that semantically belong to other classes (e.g., `getEventByTicket` should be in `EventManager`).
- The fact that `TicketController` also accesses the `UserManager` is somewhat inelegant.
- The `AuthController` includes too many functions, some of which are not clearly related to authentication (e.g., `getUserInfo`), reducing class cohesion.
- The `PaymentController` class contains three blocks of functionally identical methods that differ only by payment provider. This is not scalable or elegant.

---

### "Target State" – Proposal 1
_(Click to enlarge)_  
[![Click to enlarge](https://github.com/user-attachments/assets/661d0317-c27c-4422-908b-0b09639e8c2a)](https://github.com/user-attachments/assets/661d0317-c27c-4422-908b-0b09639e8c2a)

The first version of the desired state focuses mainly on the first four issues listed above. The changes are:

- All manager methods now use semantically meaningful and type-safe return types.
- Methods that were inappropriately placed in `TicketManager` have been moved to `UserManager` and `EventManager`.
- `TicketController` now only interacts with `TicketManager`. This manager now uses both the `UserManager` and `EventManager` internally to maintain functionality.
- The inappropriate methods in `AuthController` have been moved to two new classes: `UserInfoController` (for reading/modifying profile data) and `RegisterController` (for handling registration). `AuthController` is now strictly focused on authorization.  
  Notably, `RegisterController` uses `AuthController` to log in users after registration.

The rest of the diagram remains unchanged from the current state.

---

### "Target State" – Proposal 2

_(Click to enlarge)_  
[![Click to enlarge](https://github.com/user-attachments/assets/973454b6-cf51-41ba-b485-f36cde23f58b)](https://github.com/user-attachments/assets/973454b6-cf51-41ba-b485-f36cde23f58b)

The second proposal builds on the first and additionally addresses the issue with `PaymentController`.

Instead of one controller handling all providers, `PaymentController` is now an abstract class offering a generic payment process flow.  
Methods like `paymentApiCall` and `translateError` have default implementations, since their behavior is consistent across providers.  
Each provider now has its own subclass inheriting from `PaymentController`, implementing the remaining abstract methods.  
Additional parsing utilities are introduced to reduce code redundancy.  
This results in a cleaner, more flexible structure for managing payment providers.

---

# **Sequence Diagrams**
> These sequence diagrams and their accompanying descriptions were fully developed by me to illustrate key user flows within the application.

## Registration

_(Click to enlarge)_  
[![Click to enlarge](https://github.com/user-attachments/assets/1ca92fdf-76da-45a7-bb91-dba1e96a90a3)](https://github.com/user-attachments/assets/1ca92fdf-76da-45a7-bb91-dba1e96a90a3)

This diagram illustrates the user registration flow.

When a user accesses the `/register` route, the system first checks if the user is already logged in.  
If so, the user is redirected to the map and denied access to the registration page.  
If not logged in, the user may proceed.

After entering their data and clicking "Register", the input is validated.  
If there are errors, the user is prompted to correct them.  
This repeats until all inputs are valid.

Once validation succeeds, the data is sent to the backend.  
The backend checks whether the email already exists:  
- If yes: an error is returned, and the frontend informs the user.  
  The user can then either try a different email or proceed to login via "Already have an account?".
- If no: the user is created in the database and logged in automatically.  
  The user is then redirected to the map page.

---

## Payment Process

_(Click to enlarge)_  
[![Click to enlarge](https://github.com/user-attachments/assets/d7548ddc-8d6e-4140-8731-31e219471f89)](https://github.com/user-attachments/assets/d7548ddc-8d6e-4140-8731-31e219471f89)

This diagram illustrates the process of buying a ticket, where `PaymentAPI` refers to the interface for the chosen provider (Bachelorcard, HCIPal, SWPSafe).

The user begins by clicking the "Book 1 ticket" button.  
After selecting a provider, the user is redirected to the provider’s page to enter payment details.

From there, the process goes through **three nested validation steps**.  
While the user waits, the app sends a sequence of backend requests, which are forwarded to the provider.

The steps are:

1. The backend validates the **country** via `PaymentAPI`.  
   If the request fails or the country is not Germany, the process is aborted and an error is shown.

2. If the country is valid, the **payment details** are validated.  
   On failure, another error is shown.

3. If validation succeeds, the actual **payment** is processed similarly.

Only if **all three steps** succeed, the backend confirms the payment and returns success to the frontend.  
The user sees a confirmation message.  
They are then presented with two options: "See other events" or "View my tickets", leading to further interaction.