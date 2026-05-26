# D3: Architecture & Tech

## Software Architecture (The "Inside")
The system is built on a service-oriented architecture designed for scalability and security.

### 1. Frontend Layer
- **Tech Stack:** React.js with Tailwind CSS for a modern, responsive dashboard.
- **Features:** Real-time data visualization (Chart.js), interactive reports, and an investor portal.

### 2. Backend Layer
- **Tech Stack:** Node.js with Express.js for high-concurrency API management.
- **Logic Engine:** Isolated modules for accounting logic, investor processing, and document generation.

### 3. Data Layer
- **Database:** PostgreSQL for relational data integrity (financial records, user accounts).
- **Caching:** Redis for accelerating dashboard performance and report generation.
- **Storage:** AWS S3 for secure document storage (Tripoli Hub pitch decks, financial reports).

### 4. Integration Layer
- **Tripoli Hub Connector:** Specialized adapters for syncing with external financial and risk documentation systems.
