# MedTrack360 🏥

A comprehensive pharmacy management ecosystem designed to track real-time medicine stock across regional pharmacies and prevent medication hoarding. 

This full-stack capstone project integrates a cross-platform mobile app for consumers, an offline-first desktop POS for pharmacists, and a web dashboard for administrative oversight.

### 🏗️ System Architecture
* **Consumer App (Flutter):** Mobile interface for patients to locate available medications in real-time.
* **Point of Sale (Flutter Desktop + SQLite):** Offline-first terminal for pharmacists to manage local inventory and sales, syncing automatically when online. Includes hardware integration for standard barcode readers.
* **Ministry Dashboard (React.js):** Web portal providing high-level oversight of national medication distribution and stock levels for a centralized government user.
* **Centralized Back-End (Node.js / Express):** RESTful API managing real-time data synchronization.
* **Database (PostgreSQL):** Relational database handling complex schema relationships for users, inventory, and transactions.

### 🚀 Key Features
* **Offline-First Synchronization:** POS terminal remains fully functional without an internet connection using local SQLite, buffering transactions for cloud sync.
* **Real-Time Tracking:** Prevents hoarding by maintaining accurate, network-wide stock visibility.
* **Streamlined Checkout:** POS supports standard barcode readers for efficient inventory management and fast sales processing.
