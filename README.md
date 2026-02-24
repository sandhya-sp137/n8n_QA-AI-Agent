<h1 align="center">🤖 QA AI Agent using n8n</h1>

<h3 align="center">
Chat-Based AI Agent • Memory Enabled • Database Retrieval • OpenAI Powered
</h3>

---

## 📌 Project Overview

This project implements a **QA AI Agent** built using n8n.

The agent:
- Receives chat messages
- Uses OpenAI to generate intelligent responses
- Retrieves relevant data from a database
- Maintains conversation memory
- Responds contextually and dynamically

It acts as an intelligent assistant capable of handling stored Q&A data efficiently.

---

## 🛠️ Tech Stack

- ⚡ **n8n** – Workflow Automation Platform  
- 🤖 **OpenAI Chat Model** – Natural Language Processing  
- 🧠 **Simple Memory (v2)** – Context Handling  
- 🗄️ **Database Tool (fetch-qa-from-db)** – Data Retrieval  
- 💬 **Chat Trigger** – Real-time Message Handling  

---

## 🔄 Workflow Architecture

```
When Chat Message Received
            ↓
         AI Agent
            ↓
   ┌────────┼────────┐
   ↓        ↓        ↓
OpenAI   Memory     Database
 Model   (v2)       Tool
            ↓
     Context-Aware Response
```

---

## 🧠 Workflow Explanation

### 1️⃣ When Chat Message Received  
Triggers the workflow whenever a new chat message is sent.

### 2️⃣ AI Agent  
Acts as the central decision-making node.

It connects to:
- OpenAI Model
- Memory System
- Database Tool

### 3️⃣ OpenAI Chat Model  
Generates intelligent responses based on:
- User query
- Retrieved database content
- Stored memory context

### 4️⃣ Simple Memory (v2)  
Stores conversation history to maintain context across interactions.

### 5️⃣ fetch-qa-from-db Tool  
Retrieves relevant Q&A data from the database when needed.

---

## 📊 Example Use Case

User asks:  
> How to become an AI and ChatGPT expert?

Agent will:
1. Search database for related entries  
2. Use OpenAI to enhance response  
3. Maintain context in memory  
4. Deliver structured and helpful answer  

---

## 🎯 Key Features

- ✅ Chat-based AI interaction  
- ✅ Memory-enabled conversation  
- ✅ Database-backed responses  
- ✅ Context-aware AI replies  
- ✅ Modular workflow design  
- ✅ Scalable architecture  

---

## 🚀 How to Use

1. Import workflow JSON into n8n  
2. Configure:
   - OpenAI API Key  
   - Database credentials  
3. Activate the workflow  
4. Send a test chat message  
5. Monitor execution logs  

---

## 📷 Workflow Screenshot

## 📷 Workflow Screenshot

<p align="center">
  <img src="https://raw.githubusercontent.com/sandhya-sp137/n8n_QA-AI-Agent/4987bf9e006da7b96798bb68321318edf22d69bd/Screenshot%202026-02-24%20224956.png" width="800"/>
</p>

---

## 📌 Future Improvements

- Add multi-database support  
- Implement vector search  
- Add user authentication  
- Integrate analytics dashboard  
- Add response feedback system  

---
