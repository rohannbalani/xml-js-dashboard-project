# 🐶 Ginger - Dog Breed Info Portal

## 📌 Project Overview
This project was developed as part of **ITC5202 - XML and JavaScript (Professor: Prekshya)**.  
It is an interactive and visually appealing **web application** that allows users to explore, search, and learn about various dog breeds using **real-time API data** from **TheDogAPI**.

The portal provides:
- A **dashboard/homepage** as the main entry point  
- A **data listing page** with dynamically retrieved breed data  
- **Sorting options** (A–Z, Z–A)  
- A **detail view page** with extended breed information  
- A **search feature** with partial + case-insensitive matching  
- A **dark theme with consistent styling** for smooth user experience  

---

## 🚀 Features Implemented
1. **Dashboard / Home Page** – Welcoming message & navigation bar.  
2. **Breed Listing Page** – Dynamic cards with breed name, image, and temperament.  
3. **Sorting** – Ascending/descending sorting by breed name.  
4. **Detail Page** – Displays breed description, origin, temperament, weight, lifespan, and fun facts.  
5. **Breed Groups Page** – Aggregates and displays breed counts per group in a styled table.  
6. **Search Functionality** – Case-insensitive, supports partial matches.  
7. **Styling** – Consistent theme, mobile responsive, dark mode design.  
8. **Team Members Page** – Profile cards with student info and photos.  

---

## 🌐 API Used
- **[The Dog API](https://thedogapi.com/)**  
  - Open-source & free for educational use  
  - Provides breed data, images, and categories  
  - Supports multiple endpoints for search, listing, and detail retrieval  
  - Actions taken:  
    - Created developer account  
    - Generated API key  
    - Tested endpoints with Postman  

---

## 👥 Team Members & Contributions
**Group 12 – Ginger**

| Name          | Student ID  | Contribution |
|---------------|-------------|--------------|
| **Rohan Balani** | N01684022 | - **Home Page (index.html):** Designed landing page with dark theme & responsive layout.<br>- **Listing Page (listing.html):** Fetched all breeds from TheDogAPI, created dynamic breed cards, implemented search (partial + case-insensitive) & sorting (A–Z, Z–A).<br>- **Team Members Page (members.html):** Added profile card. |
| **Divyam Grover** | N01728773 | - **Breed Groups Page (breed-groups.html):** Aggregated breeds by group and displayed dynamically in a styled HTML table with API error handling.<br>- **Detail Page (detail.html):** Fetched and displayed breed details with fun facts.<br>- **Team Members Page (members.html):** Added profile card. |

---

## ⚙️ Technologies Used
- **HTML5**  
- **CSS3** (responsive dark theme)  
- **JavaScript (ES6+)**  
- **Fetch API (AJAX)**  
- **JSON Data Parsing**  
- **The Dog API**  

---

## 📂 Project Structure
├── index.html # Dashboard / Home Page
├── listing.html # Breed Listing Page
├── detail.html # Breed Detail Page
├── breed-groups.html # Breed Groups Page
├── members.html # Team Members Page
├── css/
│ └── styles.css # Main styles (dark theme, responsive)
├── js/
│ ├── app.js # Core logic
│ ├── search.js # Search functionality
│ ├── sort.js # Sorting logic
│ └── api.js # API calls
└── README.md # Documentation
