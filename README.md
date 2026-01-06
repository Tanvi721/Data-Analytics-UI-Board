# 📊 AI-Powered Conversational Excel Analytics Chatbot

An interactive **AI-driven data analytics chatbot** built using **n8n**, **OpenAI**, and **Google Sheets**, designed to explore and visualize the famous **Titanic dataset** through natural language queries.

Users can ask questions like *"How many survived?"* or *"Show survival by class"*, and the system dynamically generates **statistical summaries, charts, and filters** in real time.

---

## 📌 Project Overview

This project combines **workflow automation**, **AI reasoning**, and **data visualization** to create a conversational analytics experience. Instead of manually filtering dashboards, users interact with the dataset using chat-based queries.

The chatbot:

* Understands natural language questions
* Fetches data from Google Sheets
* Generates survival statistics
* Displays visualizations such as **pie charts** and **bar charts**
* Allows filtering by passenger class, age group, and survival status

---

## 🧠 Key Features

* 💬 **Chat-based Data Analysis** using an AI Agent
* 📊 **Automatic Visualizations** (Survival vs Death, Class-wise survival)
* 🧩 **Dynamic Filters** (Adults, Children, Missing Age Handling)
* 🔗 **Google Sheets Integration** as a live data source
* 🔄 **n8n Workflow Automation** for seamless orchestration
* 🧠 **Memory Support** for conversational context

---

## 🏗️ Architecture & Workflow

1. **User sends a message** via chat UI
2. **n8n Webhook** triggers the workflow
3. **AI Agent** interprets the query using OpenAI Chat Model
4. **Google Sheets node** fetches Titanic dataset rows
5. **AI Agent processes & summarizes data**
6. **Visualizations are rendered** dynamically in the UI

---

## 🛠️ Tech Stack

* **n8n** – Workflow automation & AI Agent orchestration
* **OpenAI Chat Model** – Natural language understanding & reasoning
* **Google Sheets API** – Dataset storage & retrieval
* **Thesys.dev Chat UI** – Embedded analytics chatbot interface
* **JavaScript / JSON** – Data handling & workflow logic

---

## 📊 Visualizations Included

* ✅ Survival vs Death (Pie Chart)
* ✅ Survival Count Cards
* ✅ Class-wise Survival Comparison (Bar Chart)
* ✅ Interactive Filters (Adults / Children / Missing Ages)

---

## 📂 Dataset

* **Source:** Titanic Passenger Dataset
* **Attributes Used:**

  * Passenger Class
  * Survival Status
  * Age
  * Gender

Stored and accessed via **Google Sheets**.

---

## 🚀 How to Run the Project

1. Import the workflow into **n8n**
2. Configure:

   * OpenAI API credentials
   * Google Sheets credentials
3. Connect the **Chat Webhook URL** to the frontend (Thesys / Embed UI)
4. Activate the workflow
5. Start chatting and exploring data 🎉

---

## 📌 Use Cases

* Conversational Data Analysis
* AI-powered Dashboards
* No-code / Low-code Analytics Solutions
* Educational Data Science Projects
* Portfolio Project for AI, Data & Automation Roles

---

## 📸Output

<img width="1920" height="1080" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/6ad6a43f-5086-4a38-b653-e3eda0f58229" />
<img width="1920" height="1080" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/12c88018-0f4d-4a21-9c57-c6364e798869" />
<img width="1920" height="1080" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/0132cd7f-74d3-4932-88b0-caa6007e79ce" />
<img width="1920" height="1080" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/76348d7f-adc2-47f3-a288-a646ed858a93" />
<img width="1920" height="1080" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/2bcf0819-1db6-4535-ac58-be722ca40e08" />


* n8n AI Agent Workflow
* Chat-based Survival Insights
* Interactive Visualizations
* Filters & Group Results

---

## 🌟 Future Enhancements

* Add gender-based survival analysis
* Export charts as images or reports
* Multi-dataset support
* Advanced statistical insights

---

## 👩‍💻 Author

**Tanvi Pramod Barve**
Data Analyst | AI & Automation Enthusiast

---

⭐ *If you like this project, don’t forget to star the repository!*
