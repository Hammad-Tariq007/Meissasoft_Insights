# Meissasoft Insights - Newsletter Signup Project

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/94047345?s=280&v=4" alt="Meissasoft Logo"/>
</p>

A simple, responsive **newsletter signup application** built with Node.js, Express, and Mailchimp API. Users can subscribe with their first name, last name, and email. The app handles subscription success and failure and is ready for deployment on platforms like **Render**.

---

## Features

- Newsletter signup form with first name, last name, and email
- Integration with **Mailchimp API** to store subscribers
- Success and failure feedback pages
- Static assets served from `public/` folder (CSS, images)
- Environment variables support with `.env` for API keys
- Deployable to free hosting platforms like **Render**

---

## Tech Stack

- **Backend:** Node.js, Express  
- **Frontend:** HTML, CSS  
- **API:** Mailchimp API v3  
- **Deployment:** Render  
- **Environment Management:** dotenv  

---

## Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/20064371-2e0d-4400-964c-8e9cef029c52" alt="Meissasoft Logo"/>
</p>

---

## Getting Started

### Prerequisites

- Node.js installed (v18+ recommended)  
- npm package manager  
- Mailchimp account and audience ID  

---

### Installation

1. Clone the repo:

```bash
git clone https://github.com/Hammad-Tariq007/Meissasoft_Insights.git
cd Meissasoft_Insights
```

2. Install dependencies:
```bash
npm install
```
3. Create a .env file in the root directory with your Mailchimp credentials:
```bash
MAILCHIMP_API_KEY=your-mailchimp-api-key
MAILCHIMP_SERVER=us9
MAILCHIMP_LIST_ID=your-mailchimp-list-id
PORT=3000
```
4. Start the server:
```bash
npm start
```
5. Open your browser and navigate to:
```bash
http://localhost:3000
```


<p align="center">
Made with ❤️ at Meissasoft
</p>
