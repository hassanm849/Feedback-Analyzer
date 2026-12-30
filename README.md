# Feedback Analyzer

A desktop-based product feedback and sentiment analysis application built with Python, Natural Language Processing (NLP), and Tkinter.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)
![NLP](https://img.shields.io/badge/NLP-Sentiment_Analysis-blue)
![GUI](https://img.shields.io/badge/GUI-Tkinter-green)

## Overview

Feedback Analyzer helps organize and analyze customer feedback for different products using a pretrained sentiment analysis model.

The application combines natural language processing, graphical user interface development, persistent data storage, and data visualization to transform textual customer feedback into understandable sentiment reports.

## Features

- Interactive desktop interface using Tkinter.
- Product selection and customer feedback submission.
- Automatic positive and negative sentiment classification.
- Confidence scores for sentiment predictions.
- Persistent feedback storage using CSV files.
- Administrator login and reporting interface.
- Product-specific sentiment analysis.
- Text-based reports, pie charts, and bar charts.

## System Architecture

```mermaid
flowchart TD
    A[Customer Feedback] --> B[Tkinter Interface]
    B --> C[Hugging Face Sentiment Pipeline]
    C --> D[Sentiment and Confidence Score]
    D --> E[CSV Storage]
    F[Administrator] --> G[Reporting Interface]
    E --> G
    G --> H[Text Reports]
    G --> I[Pie and Bar Charts]
```

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Core application development |
| Tkinter | Graphical user interface |
| Hugging Face Transformers | Sentiment classification |
| PyTorch | Model inference |
| Matplotlib | Data visualization |
| CSV | Persistent data storage |

## Repository Structure

```text
Feedback-Analyzer/
├── zerobit_main.py
├── zerobit_analyzer.py
├── zerobit_admin.py
├── zerobit_product.py
├── zerobit_report_generator.py
├── zerobit_feedbacks.csv
├── zerobit_products.csv
└── README.md
```

| File | Description |
| --- | --- |
| zerobit_main.py | Application entry point |
| zerobit_analyzer.py | GUI and sentiment analysis |
| zerobit_admin.py | Administrator functionality |
| zerobit_product.py | Product management |
| zerobit_report_generator.py | Reports and visualizations |
| zerobit_feedbacks.csv | Stored feedback records |
| zerobit_products.csv | Product information |

## Getting Started

### Clone the repository

```bash
git clone https://github.com/hassanm849/Feedback-Analyzer.git
cd Feedback-Analyzer
```

### Install dependencies

```bash
pip install transformers torch matplotlib
```

Ensure that Tkinter is available in your Python installation.

### Run the application

```bash
python zerobit_main.py
```

An internet connection may be required during the first execution to download the pretrained sentiment analysis model.

## Application Workflow

1. Select a product from the available product list.
2. Enter customer feedback.
3. Submit the feedback for sentiment classification.
4. View the predicted sentiment.
5. Access accumulated feedback and visualizations through the administrator interface.

## Contributors

- Hassan Mujtaba
- Bareera Hanif
- Areeba Atif

Developed collaboratively as an academic project.

## Future Improvements

- Multilingual sentiment analysis.
- Database-based storage.
- Improved authentication and credential management.
- Neutral sentiment classification.
- Exportable analytical reports.
- Web-based user interface.

## Project Status

Academic prototype demonstrating the integration of NLP,
desktop application development, and data analytics.

The existing authentication implementation is intended for
demonstration purposes and requires improvements before
production deployment.
