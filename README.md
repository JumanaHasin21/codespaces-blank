Chat with your PDF

Upload a PDF and ask questions about it. Answers are generated from the passages retrieved from your document, and the app shows which passages were used. Built with Retrieval-Augmented Generation (RAG).

Live demo: https://codespaces-blank-y6x3.onrender.com/

Features
Upload by click or drag and drop (PDF, up to 20 MB)
Page, character and chunk counts after upload
Preview of how the PDF was split into chunks
Sources under each answer, with match percentage and distance
Says "Not in your notes" when the retrieved passages do not contain the answer
How it works
Read: extract the text with unpdf
Cut: split into overlapping chunks (100 characters with 20 overlap for short text under 3,000 characters, otherwise 1,000 with 200 overlap)
Store: embed each chunk with Xenova/all-MiniLM-L6-v2 on the server and keep it in memory
Search: embed the question and rank chunks by cosine distance
Ask: send the closest 2 chunks and the question to openai/gpt-oss-20b on Groq
Tech stack

Node.js · Express · Multer · unpdf · Transformers.js · Groq SDK · HTML, CSS and JavaScript

Run locally

Requires Node.js 22 or later and a free Groq API key.

bash
git clone https://github.com/JumanaHasin21/codespaces-blank.git
cd codespaces-blank
npm install
echo "GROQ_API_KEY=your_key_here" > .env
node --env-file=.env server.js

Open http://localhost:3000. The first upload is slower because the embedding model is downloaded.

When deploying (for example on Render), set GROQ_API_KEY in the environment settings and use npm start.

Project structure
File	Purpose
server.js	Web server and RAG pipeline
public/index.html	User interface
app.js	Command-line walkthrough of the same pipeline
the_lamp_in_the_window.pdf	Sample PDF
Limitations
Scanned or image-only PDFs have no readable text
Processed PDFs are held in memory (up to 20) and are lost on restart
Each question is answered independently
