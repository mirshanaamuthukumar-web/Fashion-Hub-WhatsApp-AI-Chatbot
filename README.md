# Fashion-Hub-WhatsApp-AI-Chatbot
# 👗 Fashion Hub – WhatsApp AI Chatbot

## 📌 Project Overview

**Fashion Hub – WhatsApp AI Chatbot** is an AI-powered shopping assistant developed using n8n workflow automation, Google Gemini, and Google Sheets.

The chatbot helps customers explore fashion products and retrieve real-time product information from a Google Sheets inventory database.

Customers can ask questions about available products, and the AI assistant retrieves product details such as product name, category, price, available sizes, colours, and stock quantity.

The main objective is to provide customers with a simple, interactive, and automated shopping assistance experience.

## 🎯 Project Objectives

- Develop an AI-powered fashion shopping assistant.
- Automate product information retrieval.
- Integrate Google Sheets as a product inventory database.
- Provide accurate product details to customers.
- Reduce manual work in answering product-related queries.
- Improve the online shopping experience through conversational AI.

## 🧠 Technologies Used

- **n8n** – Workflow automation
- **Google Gemini AI** – AI-powered conversational assistant
- **LangChain AI Agent** – AI agent management
- **Google Sheets** – Product inventory database
- **WhatsApp Shopping Assistant Concept** – Conversational shopping experience

## ⚙️ Workflow Architecture

The project contains three main components:

### 1. Chat Trigger
- Receives customer messages.
- Starts the chatbot workflow.
- Passes customer queries to the AI Agent.

### 2. AI Agent
- Understands customer shopping queries.
- Communicates with the Google Gemini model.
- Retrieves product information using the Google Sheets tool.
- Generates responses using actual inventory information.

### 3. Google Gemini Chat Model
- Processes natural language queries.
- Understands customer requests.
- Generates conversational responses.
- Helps provide relevant product information.

### 4. Google Sheets Inventory Tool
- Connects to the Fashion Hub Products spreadsheet.
- Retrieves product records.
- Provides inventory details to the AI Agent.
- Acts as the product information source.

## 🔄 Workflow Process

1. Customer sends a message through the chat interface.
2. Chat Trigger receives the message.
3. AI Agent processes the customer's request.
4. Google Gemini understands the shopping query.
5. AI Agent accesses the Google Sheets inventory tool.
6. Product information is retrieved from the database.
7. AI Agent prepares a response using the retrieved information.
8. Customer receives the product details.

## 🛍️ Product Information Provided

The chatbot can display the following information:

| Field | Description |
|---|---|
| Product ID | Unique product identification |
| Product Name | Name of the fashion product |
| Category | Product category |
| Price (INR) | Product price in Indian Rupees |
| Available Sizes | Available product sizes |
| Available Colours | Available product colours |
| Stock Quantity | Available inventory quantity |

## ✨ Key Features

- AI-powered shopping assistance
- Natural language interaction
- Google Sheets integration
- Automated product information retrieval
- Product availability checking
- Product price and stock information
- Accurate inventory-based responses
- Conversational customer support

## 💡 Example Customer Queries

Customers can interact with the chatbot using questions such as:

- Show me all available products.
- What products are available in the inventory?
- Show me the product details.
- What is the price of a particular product?
- Which sizes are available?
- What colours are available?
- How many items are currently in stock?

## 🔐 Data Accuracy

The chatbot is configured to use Google Sheets as its product information source.

It follows these important rules:

- Does not invent product names or prices.
- Does not generate imaginary stock quantities.
- Retrieves product information from the inventory.
- Displays available product details.
- Informs customers when product information is unavailable.

## 🔮 Future Enhancements

- Direct WhatsApp Business API integration.
- Product image sharing.
- Shopping cart functionality.
- Order placement and tracking.
- Customer registration.
- Payment gateway integration.
- Personalized product recommendations.
- Automated order confirmation messages.

## ⚠️ Current Implementation

The current workflow uses the n8n Chat Trigger as its input interface. Direct WhatsApp messaging requires an additional WhatsApp Business API or supported messaging integration.

## 👩‍💻 Project Category

**Artificial Intelligence | Generative AI | Chatbots | Workflow Automation | E-Commerce**

---

**Developed to demonstrate the integration of conversational AI, Google Gemini, Google Sheets, and n8n for automated fashion shopping assistance.**
