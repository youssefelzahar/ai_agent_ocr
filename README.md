# 🤖 Automated invoice extraction from drive(Internship Project at Fixed Solutions)

This project is an **AI-powered automation agent** developed during my internship at **Fixed Solutions**. It extracts structured data from **invoice PDFs** uploaded by drivers, using a combination of OCR, AI parsing, and Google integrations — all orchestrated through **n8n**.

---

## 🚀 Project Objective

> Automate the extraction of invoice data from PDFs uploaded by drivers and save the structured output into **Google Sheets** for reporting and tracking.

---

## 🛠️ Tech Stack

- **n8n** – Workflow automation platform
- **Google Drive Trigger** – Detects new invoice PDFs in a shared folder
- **Google Drive Download** – Retrieves the PDF file
- **Mistral.ai OCR** – Extracts text from invoice PDFs
- **Gemini API** – Parses and extracts structured invoice data
- **Custom Code Node** – Transforms extracted data into tabular format
- **Google Sheets API** – Saves the cleaned data

---

## 🧠 Workflow Overview

1. **Trigger:**  
   The workflow starts when a driver uploads a PDF invoice to a monitored Google Drive folder.

2. **Download File:**  
   The PDF is automatically downloaded using the Google Drive node in n8n.

3. **OCR Processing:**  
   The file is passed to **Mistral.ai** for OCR (Optical Character Recognition).

4. **Data Extraction:**  
   The OCR output is sent to the **Gemini API**, which intelligently extracts invoice fields.

5. **Formatting:**  
   The data is formatted using a code node to match the following schema:

   - `vendor_name`
   - `invoice_number`
   - `invoice_date`
   - `invoice_total`
   - `item_name`
   - `item_quantity`
   - `item_unit_price`
   - `item_total`

6. **Data Storage:**  
   The final structured data is saved into a **Google Sheet**.

---

## 📊 Sample Output (Google Sheets)

| vendor_name | invoice_number | invoice_date | invoice_total | item_name  | item_quantity | item_unit_price | item_total |
|-------------|----------------|--------------|----------------|------------|----------------|------------------|------------|
| ACME Corp   | INV-2025-001   | 2025-08-01   | 150.00         | Widget A   | 10             | 5.00             | 50.00      |
| ACME Corp   | INV-2025-001   | 2025-08-01   | 150.00         | Widget B   | 5              | 20.00            | 100.00     |

---


---

## ✅ Benefits

- **Zero manual data entry**  
- **Faster invoice processing**  
- **Less human error**  
- **Centralized data in Google Sheets**

---

## 🧑‍💻 Developed By

**Youssef Elzahar**  
Intern – AI & Data Scientist  
[GitHub](https://github.com/youssefelzahar) | [LinkedIn](https://www.linkedin.com/in/youssef-elzahar/)
 

---





