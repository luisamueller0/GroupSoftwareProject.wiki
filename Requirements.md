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
