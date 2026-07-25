# 🌌 AI Book Recommender Pro 🚀

This project is an AI-powered semantic book recommendation engine. Unlike traditional search bars that only look for exact matching words, this AI actually understands the *meaning*, *vibe*, and *context* behind your request. It works almost like a magical, futuristic gadget pulled straight from the 22nd century 🤖✨. Just type in the kind of adventure you are craving like "a cozy time-travel mystery" or "a dark fantasy with dragons" and the AI will scan its entire universe of data to find your perfect match.

Explore the live project here: **[🛸 Launch Live App on Hugging Face](https://pixiedust20-ai-book-recommender.hf.space/)**


## 🌠 Stellar Features

  * 🧠 **True Semantic Search:** Powered by advanced AI embeddings. It doesn't just read your words; it understands your intent.
  * 🎭 **Mood & Vibe Filters:** Filter your recommendations by specific tones (Joyful, Melancholic, Thrilling, Inspiring, Dark) and categories to pinpoint the exact emotional journey you want.
  * 💫 **Premium Sci-Fi UI:** A gorgeous, glass-morphism aesthetic with floating book cards, smooth animations, and dynamic hover effects.
  * 🖱️ **Custom Pixel Cursor:** A delightfully nerdy, space-themed custom cursor that activates the moment you enter the web app.
  * ⚡ **Lightning Fast:** Retrieves matches in milliseconds using a highly optimized vector database.


## 🛰️ The Technology Stack

This project was built using a powerful, modern tech stack designed for speed and intelligence:

  * **Python:** The core engine running the entire system 🐍
  * **LangChain:** The framework that connects our AI models and data together ⛓️
  * **HuggingFace (`all-mpnet-base-v2`):** The incredibly smart language model that translates human text into mathematical "embeddings" 🤗
  * **ChromaDB:** A specialized vector database that stores and searches through our AI embeddings instantly 🗄️
  * **Gradio:** The framework used to build our beautiful, interactive, and responsive web interface 🎨
  * **Pandas & NumPy:** For processing, cleaning, and managing the massive datasets of books 📊


## 🔭 How the AI Brain Works

Ever wonder how the AI actually finds the books? Here is the simple science behind the magic\! 👽

1.  **Text to Coordinates:** We take the summary of every single book and pass it through our HuggingFace AI model. The AI turns that summary into a long list of numbers (called a *vector*). You can think of these numbers as physical coordinates in a massive, invisible map in space. 🌌
2.  **Mapping Your Mind:** When you type a search query, the AI does the exact same thing to your sentence. It turns your words into coordinates on that same map.
3.  **Finding the Neighbors:** The ChromaDB database then measures the distance between your search coordinates and all the book coordinates. The books that are physically closest to your search on the map are the ones that have the most similar meaning\! It gathers the closest neighbors and beams them straight to your screen. 🚀


## 👩‍🚀 Installation: Run the Space Station Locally

Want to clone this repository and run it on your own computer? Follow these simple steps\!

**1. Clone the Repository**
Open your terminal and pull the code down to your local machine:

```bash
git clone https://github.com/your-username/ai-book-recommender-pro.git
cd ai-book-recommender-pro
```

**2. Install the Required Gear**
Make sure you have Python installed, then equip your system with the necessary libraries:

```bash
pip install -r requirements.txt
```

**3. Launch the Application**
Ignite the thrusters by running the main Python file:

```bash
python app.py
```

*Your terminal will give you a local URL (usually `http://127.0.0.1:7860`). Hold Ctrl (or Cmd) and click it to open the app in your browser\!*


## 📂 Project Anatomy

If you are looking through the files, here is a map of the territory so you don't get lost in the void:

### 🌟 The Core Application (The Final Product)

These four files are the absolute essentials required to run the web app smoothly on Hugging Face Spaces or your local machine.

  * `app.py` - The main brain and user interface of the application.
  * `requirements.txt` - The list of tools the server needs to install.
  * `Real_books.csv` - The clean, polished database containing all the book details, authors, and cover images.
  * `tagged_description.txt` - The raw text descriptions that the AI reads to build its vector map.

### 🧪 The Research Labs (Behind the Scenes)

I have also included the original Jupyter Notebooks and raw data files used during the development phase. You don't need these to run the app, but they are great if you want to see how the AI was trained\! 🔬

  * `data.exploration.ipynb` - How the messy raw data was cleaned up.
  * `sentiment.analysis.ipynb` - How the emotional tones (Joy, Fear, Sadness) were extracted from the books.
  * `vector.search.ipynb` - The original experiments testing the HuggingFace embeddings.
  * `book_cleaned.csv` & `books_with_categories.csv` - Stepping-stone data files used before finalizing the main database.


<div align="center">
<p>👾 <strong>Built by Nitika Padmakar & Rohini Bhalavi | © 2026</strong> 👾</p>
<p><em>Always keep exploring the universe of knowledge!</em> 🌠</p>
</div>
