> Note: This feedback was originally written by our project supervisors as part of the official evaluation and has only been translated into English by me. The content is unchanged and fully reflects the original assessment.

# Interim Presentation
_Note: Product impression and presentation were rated on a scale from 1–5_

- **Product Impression**: 5 / 5  
- **Presentation**: 5 / 5  

**Comments**:
- Everything was great

---

# Feedback on Software Engineering Models / Refactoring

_Note: This feedback is based on the submitted Software Engineering models and a rough overview of the project structure. It is therefore not comprehensive. Please go through your entire codebase and project structure again for proper refactoring._

- The proposed structure and the discussion of current issues are **very good**.
- The use of the Singleton pattern for the database is fine; however, be aware that it can be problematic for unit testing. Consider replacing or mocking it, e.g., using [sequelize-mock](https://sequelize-mock.readthedocs.io/en/stable/).
- For better scalability, consider **decoupling** the database models. It's not very elegant that the database class `database.ts` is aware of all models.
- The proposal regarding the payment providers is also very good. Instead of generic options, you should consider adapting the constructor for each payment method and applying a design pattern (which you likely already use, but just need to name explicitly).
- In some cases, you may have **too many components**. For example, are `single-event` and `single-past-event` really so different that the code duplication is justified?
- (For future development) It's generally recommended to keep **variables, CSS classes, etc.** (like `nichtHilfreichGold`) consistently in **English**.
- Leaflet needs to be instantiated multiple times across different pages. Can the code be **reused** here?

---

# Final Presentation
_Note: Product impression and presentation were rated on a scale from 1–5_

- **Product Impression**: 5 / 5  
- **Presentation**: 5 / 5  
