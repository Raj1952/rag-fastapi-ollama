# rag-fastapi-ollama
A dynamic Retrieval-Augmented Generation (RAG) system with multi-user support. Uses metadata filtering in ChromaDB to provide grounded, personal AI responses based on custom user profiles.


# Build a RAG API with FastAPI

**Project Link:** [View Project](https://learn.nextwork.org/thoughtful_turquoise_shy_bee/docs/ai-devops-api)

**Author:** Rajvardhan Jagtap  
**Email:** rajjagtap20320@gmail.com

---

---

## Introducing Today's Project!

In this project, I'm going to build a RAG pipeline using FastAPI and ChromaDB.

Doing this will help me truly understand how RAG works when you're building a real-world API. I’m diving into this because I love everything about AI and how it enables us to work way faster and more efficiently than ever.

### Key tools and concepts

The key tools I used for this project include FastAPI, ChromaDB, Ollama, and Swagger.

Through this build, I got hands-on with some massive concepts:
1. RAG (Retrieval-Augmented Generation): Giving LLMs a memory they can actually use.
2. Embeddings: Turning human language into math for semantic search.
3. Metadata Filtering: Keeping data organized and private in a multi-user environment.

### Challenges and wins

This project took me approximately 45 minutes. 

The most interesting part was definitely Embeddings! Seeing how text is turned into vectors to let the AI actually "understand" and search my profile was the coolest part of the whole build.

---

## Performing RAG Manually

In this step, I'm going to do a manual RAG demo to understand RAG.

RAG stands for:
*Retrieval 
*Augmented 
*Generation
Doing it manually first helps me understand the logic of how the AI finds info and uses it to answer, before I start building the actual API. It’s all about getting the foundation right.

![Image](http://learn.nextwork.org/thoughtful_turquoise_shy_bee/uploads/ai-devops-api_v3j7x5b9)

### Understanding the three parts of RAG

I performed RAG manually by giving the prompt some personal details.

It  breaks down into three simple parts:
1. Retrieval – Finding the context.
2. Augmentation – Adding that context in.
3. Generation – Using the context (the AI does this part).
Doing this manually first makes it easy to see how the AI "learns" my info before I automate the whole thing.

### Comparing the two AI models

The key difference I noticed is qwen2.5 is for chat/conversations, whereas nomic-embed-text is for semantic search.

I downloaded nomic-embed-text (~274MB), and it’s a totally different type of model. It doesn't chat, it just converts text into numbers (embeddings) so the system can actually search. It’s the secret to making the "Retrieval" part of RAG work.

---

## Building a Personal Knowledge Base

In this step, I'm going to create a personal profile, chunk the text, and store the embeddings in ChromaDB.

Embeddings are numerical representations of the meaning behind the text. It’s basically how the computer "understands" what the text is about by turning it into a bunch of numbers. I’m breaking my profile into smaller chunks so the system can find exactly what it needs, and then saving those numbers into ChromaDB so they're ready for search.

![Image](http://learn.nextwork.org/thoughtful_turquoise_shy_bee/uploads/ai-devops-api_g3h7m2r5)

### Creating the profile document

I’m using my personal profile so the AI can actually answer questions about me.

We'll use RAG to give the AI the personal profile as context. Without this, the local model has no idea who I am, but with RAG, it can "read" my info and give me personalized answers based on my actual life and interests.

### How semantic search finds relevant chunks

When I ask a question, ChromaDB converts my question into vectors and finds the chunks whose vectors are closest in high-dimensional space.

Semantic search! Instead of just looking for exact words, the system understands the actual meaning behind my question. This is how it picks the right part of my profile to answer me, even if I don't use the exact same phrasing.

---

## Creating the RAG API with FastAPI

In this step, I'm going to build an API that has an /ask endpoint.

It's going to answer questions using grounded answers! This means the AI isn't just yapping—it's actually using the data retrieved from my profile to stay on track and give accurate info about me.

I'll test it using Swagger UI, which makes it super easy to see the API in action and check the responses in real-time

![Image](http://learn.nextwork.org/thoughtful_turquoise_shy_bee/uploads/ai-devops-api_j5m1r8t2)

### How the /ask endpoint works

When a question comes in, my endpoint finds the most relevant chunks by querying ChromaDB, then passes those to the LLM to generate a grounded response.

It’s like giving the AI a "cheat sheet" (my profile) right before it answers, so it doesn't have to guess. This ensures the final answer is actually based on my data and not just general AI knowledge.

### Testing with Swagger UI

I tested my API by asking what my name and hobbies are.

The AI answered with the correct details! It was pretty cool to see it pull that specific info rather than giving a generic response.

The context used was the same context that we stored in ChromaDB. This proves the whole pipeline is working: the system successfully retrieved my profile chunks, fed them to the LLM, and generated a response grounded in my actual life.

---

## Extending to a Multi-User AI Directory

It allows us to add multiple profiles and give the AI more personalized context based on the specific user behind the API.

Instead of being a "one-size-fits-all" bot, the API becomes a personalized assistant for whoever is using it. By querying different collections or IDs in ChromaDB, we can make sure the LLM always has the right "cheat sheet" for the right person.

![Image](http://learn.nextwork.org/thoughtful_turquoise_shy_bee/uploads/ai-devops-api_d5g9k3n7)

### Adding the POST /documents endpoint

In this project extension, I added a POST endpoint that allows users to upload their own profiles directly through the API.

Metadata filtering is the game-changer here; it allows us to filter the context based on the specific user. So, if "User A" asks a question, ChromaDB only looks at "User A's" data. It keeps everything organized and private, making sure the AI only uses the right context for the right person.

![Image](http://learn.nextwork.org/thoughtful_turquoise_shy_bee/uploads/ai-devops-api_r8t2w6y1)

### Verifying multi-user filtering

In this project extension, I tested multi-user queries by first using no user filter, and then adding the user filter for a second test.

The filter works because it only retrieves relevant chunks for the specified user. This is possible because chunks were given user metadata when they were first stored in ChromaDB. Without the filter, the AI gets a mix of everyone's data; with it, the AI stays focused only on the person asking the question.

---

## Wrapping Up

I did this project today to learn how to implement a RAG pipeline from scratch.

Another skill I want to learn is more AI and automation. I'm focusing on building my hands-on skills in Generative AI, Agentic workflows, and Advanced Prompt Engineering. This project was just the first step in mastering how AI uses external data to become more powerful.

---

---
