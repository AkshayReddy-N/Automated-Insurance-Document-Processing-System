Automated Insurance Document Processing System
This project automates the extraction of key fields (Policy Number, Customer Name, Premium Amount, Dates) from unstructured insurance documents using OCR, NLP, and deep learning.

🚀 Demo
Run the interactive Gradio app in Colab: upload a PDF/image or paste insurance text.

Extracts entities and insurance-specific fields in real time.

🛠️ Tech Stack
PyMuPDF + EasyOCR for extracting text from scanned PDFs/images (OCR)

spaCy for Named Entity Recognition (NER)

Hugging Face Transformers for advanced entity detection (optional)

Regex for insurance-domain field extraction (Policy Number, Premium, etc)

Gradio for the app interface

📋 How to Run
Open the notebook in Google Colab.

Run all cells to install dependencies.

Upload an insurance document PDF (sample_insurance_policy.pdf is included for testing).

The OCR & NER pipeline automatically extracts text and entities.

Use the Gradio app at the end of the notebook for interactive extraction.

📝 Sample Output
Field	Value	Entity
Policy Number	POL123456789	-
Customer Name	John Doe	PERSON
Premium Amount	INR 25,000	MONEY
Start Date	01-Jan-2023	DATE
End Date	31-Dec-2023	DATE
🖼️ Screenshots
(Insert a screenshot of the Gradio demo running here!)

💡 Project Highlights
End-to-end pipeline: PDF → OCR → NER → custom insurance field extraction

Hybrid NLP: combines pretrained models with regex rules

Deployable demo with Gradio for rapid, hands-on testing

Easily extensible for more insurance or document types
