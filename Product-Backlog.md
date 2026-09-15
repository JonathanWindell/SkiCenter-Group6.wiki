## Product Backlog (User Stories) & Techical Enablers

**User Stories**
| ID | Role | User Story | Priority | Sprint | Assignee | Estimate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **US002** | Booking Admin | As a Booking admin, I want to manually enter customer information, so that I can handle bookings made by customers via email or phone. | 1 | 1 | n/a | 5 |
| **US001** | System Admin | As a System admin, I want to make changes to season prices without altering code, so that the system is easily updated for upcoming seasons. | 2 | 2 | n/a | 8 |
| **US007** | Ski-shop Emp | As a Ski-shop employee, I want to manage, add, and archive articles, so that the inventory accurately reflects what is available or broken. | 2 | 2 | n/a | 3 |
| **US003** | Booking Admin | As a Booking admin, I want to create a booking and link customer, accommodation, and equipment, so that the entire booking is consolidated. | 1 | 2 | n/a | 13 |
| **US004** | Booking Admin | As a Booking admin, I want to mark guests as checked in or out, so that I have a clear overview of occupancy and cleaning needs. | 3 | 3 | n/a | 5 |
| **US005** | Booking Admin | As a Booking admin, I want to see the booking status quickly, so that I can determine if it is preliminary, confirmed, paid, or cancelled. | 1 | 3 | n/a | 3 |
| **US012** | Booking Admin | As a Booking admin, I want to be able to change or cancel a booking, so that I can handle the customer's booking history and correct mistakes. | 1 | 3 | n/a | 3 |
| **US008** | Ski-shop Emp | As a Ski-shop employee, I want to add ski equipment to a customer's existing booking, so that it can be paid on the room. | 1 | 3 | n/a | 5 |
| **US006** | Marketing Mgr | As a Marketing manager, I want to approve credit limits for companies, so that I can tailor agreements and mitigate financial risks. | 1 | 4 | n/a | 5 |
| **US009** | Ski-shop Emp | As a Ski-shop employee, I want to print lists of members for each lesson, so that the ski instructor can use it for planning. | 2 | 4 | n/a | 2 |
| **US010** | Finance Emp | As a Finance employee, I want to extract invoicing data, so that I can easily get an overview and import it into our financial system. | 2 | 4 | n/a | 3 |
| **US011** | Marketing Mgr | As a Marketing manager, I want to extract reports and statistics, so that I can monitor operations and analyze historical data. | 1 | 4 | n/a | 3 |

**Technical Enablers**
| ID | Description | Priority | Sprint | Assignee | Estimate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IF001** | **Database design and ER modeling:** Create conceptual and logical ER diagrams based on the business requirements (Customers, Units, Bookings, Equipment, Transactions). | 1 | 1 | n/a | 8 |
| **IF002** | **Solution Architecture & EF Core:** Set up a multi-layered architecture in Visual Studio. Configure `DbContext` for connection to the MS SQL database using connection strings and EF Core migrations. | 1 | 1 | n/a | 13 |
| **IF003** | **Role-based Authentication (RBAC):** Implement basic authentication and authorization for the defined roles in the system. Use a standard hashing method to ensure secure password storage. | 1 | 1 | n/a | 8 |