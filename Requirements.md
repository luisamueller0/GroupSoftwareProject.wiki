> Note: The following guidelines and process descriptions were originally provided by our project supervisors as part of the course documentation. The text has only been translated into English by me and remains unchanged in content.

# Provided Guidelines

- The **database must run in Docker**. The team is free to choose **PostgreSQL, MongoDB**, or any other technology.
- **Data** (attractions, events, user data, etc.) must be stored in a **database**.
- **No emails need to be sent** (e.g., during registration). Please observe the **acceptance criteria of the user stories**!
- The **Figma design does not have to be implemented 1:1**; the design prototype is a **suggestion** for how the project could look.
- The **website does not need to run directly on a smartphone**; it is sufficient to **simulate the smartphone size via browser developer tools** (see frontend development video).  
  It is helpful if the team agrees on one target screen size.
  - "**Responsive**" design (i.e., automatic adaptation to different screen sizes) can be **negotiated with the client for Sprint 3/4**.
  - If the project **needs to be tested on a smartphone**, the frontend can be started with the command:

    ```bash
    ng serve --host 0.0.0.0
    ```

    This makes the project accessible via the IP address (example:  
    if the development machine has the IP `192.168.0.2`, the website can be accessed from devices in the same network via  
    `http://192.168.0.2:4200`).

- If **pair programming** is used, the **Git commit message must mention all involved persons**!

---

# Process

- The requirements for **Sprint 1** (basic structure) and **Sprint 2** (map & events) are predefined.
- The requirements for **Sprints 3 and 4** must be defined by the team itself and negotiated with the **Product Owner** and the **client**.  
  The features should be based on the **extension suggestions** from the provided **UX design prototype**.

## Workflow Overview

### UX Design

- **UX Design 1**  
  Basic Structure, Map & Events

- **UX Design 2**  
  Extension Suggestions

### Software Engineering (SE)

- **Sprint 1**  
  Basic Structure  
  → *Initial Prototype*

- **Sprint 2**  
  Map & Events  
  → *Prototype for Interim Presentation*

- **Sprint 3**  
  Extensions  
  → *Extended Prototype*

- **Sprint 4**  
  Improvements & Testing  
  → *Prototype for Final Presentation & Submission*