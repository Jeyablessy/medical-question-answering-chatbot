# medical-question-answering-chatbot

An NLP-based Medical Question Answering Chatbot developed using Python and Machine Learning. It uses TF-IDF vectorization and Cosine Similarity to identify relevant questions from a medical dataset and retrieve the corresponding answers.

# Medical Question Answering Chatbot Using NLP

## Project Overview
The Medical Question Answering Chatbot is a Python-based application that allows users to ask questions related to medical information and receive relevant answers from a predefined medical dataset.

The chatbot uses Natural Language Processing (NLP), TF-IDF Vectorization, and Cosine Similarity to identify the most relevant question in the dataset and retrieve its corresponding answer.

## Project Objective
To develop an interactive chatbot that understands user questions and retrieves relevant medical information from a structured question-and-answer dataset.

## Key Features
- Accepts medical-related questions from users.
- Preprocesses text by converting it to lowercase and removing unnecessary characters.
- Converts text into numerical representations using TF-IDF.
- Uses Cosine Similarity to find the closest matching question.
- Retrieves the corresponding answer from the dataset.
- Displays a fallback message when no sufficiently similar question is found.
- Supports continuous conversations until the user exits.

## Technologies Used
- Python
- Pandas
- Natural Language Processing (NLP)
- Regular Expressions (Regex)
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

## Dataset
The chatbot uses a CSV file named `medical_dataset.csv`.

The dataset contains two columns:

- `question` – Contains medical-related questions.
- `answer` – Contains the corresponding answers.

## Working Process
1. Load the medical dataset using Pandas.
2. Clean and preprocess the questions.
3. Convert the questions into TF-IDF vectors.
4. Accept a question from the user.
5. Calculate similarity between the user question and dataset questions.
6. Identify the best matching question.
7. Retrieve and display its corresponding answer.
8. Return a fallback message if the similarity score is below the threshold.

## Example Interaction

**User:** What is doctor fee?

**Chatbot:** Consultation fees depend on the doctor and department. Please contact the billing counter for the latest fee list.

## Installation

Install the required libraries:

```bash
pip install pandas scikit-learn
```

## How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Upload `medical_dataset.csv`.
4. Run the notebook cells.
5. Enter your medical-related questions.
6. Type `exit` to end the conversation.

## Future Enhancements
- Develop a Streamlit-based chatbot interface.
- Expand the medical question-and-answer dataset.
- Improve question-matching accuracy.
- Add conversation history.
- Explore Generative AI and Retrieval-Augmented Generation (RAG) capabilities.

## Conclusion
This project demonstrates how NLP techniques can be used to build a simple question-answering chatbot that retrieves relevant medical information from a predefined dataset.

## Disclaimer
This chatbot is developed for educational purposes only. It provides information from the available dataset and is not a substitute for professional medical advice, diagnosis, or treatment.

## Author
Jeya Blessy
