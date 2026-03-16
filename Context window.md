Great topic — the context window is one of the most important (and most misunderstood) concepts in AI. Let's build the intuition from the ground up.

---

**What is a context window?**

Think of the context window as the AI's "working memory" — everything the model can _see_ at one moment. Unlike a human who has a lifetime of memories, an LLM can only look at a fixed-size window of text at a time. Anything outside that window simply does not exist to the model.

Here's what's actually inside that window when you chat with an AI:All three sections — system prompt, conversation history, and your current message — must fit together inside the window. The model processes all of it simultaneously every single time you send a message.

---

**Tokens = the unit of measurement**

Context window sizes are measured in _tokens_, not words or characters. As a rough guide: 1 token ≈ 4 characters of English text, so 100,000 tokens ≈ 75,000 words — about the length of a novel. Here's how popular models compare:---

**What happens when you exceed the context window?**

This is where it gets practically important. When a conversation grows longer than the window, something has to give. There are two common strategies:---

**How this connects to RAG (Retrieval-Augmented Generation)**

This limitation is exactly _why_ RAG exists. If you have a 1,000-page document, you can't dump it all into the context window. RAG is the clever workaround:Instead of stuffing the whole document into the context, RAG retrieves only the _relevant chunks_ and injects those. This way, the model always has a focused, relevant context even if your knowledge base is enormous.

---

**Why context window management matters for prompt engineering**

Since the context window is finite, how you use it matters a lot. Here are the practical rules:

|Situation|What to do|
|---|---|
|Long conversation|Summarize earlier parts manually before continuing|
|Attaching documents|Only include sections relevant to your question|
|System prompt|Keep it concise — it eats into every request|
|Few-shot examples|Use 2–3 examples, not 20|
|RAG systems|Tune the chunk size and top-k retrieval carefully|

The mental model is simple: the context window is a notepad of fixed size sitting in front of the model. Everything you want it to know must fit on that notepad. Everything off the notepad is invisible. Managing that space well — deciding what goes on the notepad — is one of the core skills of building effective AI applications.

Want me to go deeper on RAG, or on prompt engineering strategies to make the most of your context window?

Great choice! RAG is one of the most practically useful concepts in AI engineering. Let's go deep.

---

**What problem does RAG solve?**

LLMs are trained on data up to a cutoff date and have no knowledge of your private documents, company data, or recent events. Even if they did, you can't fit an entire knowledge base into a context window. RAG (Retrieval-Augmented Generation) solves both problems elegantly — it gives the model _just-in-time_ knowledge by fetching only what's relevant right before answering.

The analogy: instead of memorizing an entire library, the model gets a research assistant who runs to the shelves and brings back the 3 most relevant pages before the model speaks.

---

**Stage 1 — Indexing (done once, offline)**

Before any user asks a question, you prepare your knowledge base. This happens in two steps: chunking and embedding.Chunking is the art of splitting a document into pieces small enough to be meaningful but large enough to have context. Too small and each chunk loses context. Too large and you waste precious context window space. A common sweet spot is 256–512 tokens per chunk, with some overlap between adjacent chunks so ideas that span a boundary aren't lost.

---

**Stage 2 — Retrieval (happens at query time)**

When a user asks a question, the _same_ embedding model converts the question into a vector. You then find the stored chunks whose vectors are closest to the question vector. "Closest" means most semantically similar — not just keyword matches.This is the magic of semantic search — "password reset steps" and "How do I reset my password?" might share zero keywords, but they end up _near each other_ in vector space because they mean the same thing.

---

**Stage 3 — Generation (assembling the final answer)**

The top-k retrieved chunks are injected into the context window alongside the user's question. The LLM then reads both and generates a grounded answer.The LLM is also typically instructed in the system prompt to _only_ answer from the provided chunks — reducing hallucination significantly.

---

**The key design decisions in RAG**

These are the knobs you tune when building a RAG system:

|Decision|Trade-off|
|---|---|
|Chunk size (tokens)|Smaller = precise retrieval, less context. Larger = richer context, noisier retrieval.|
|Chunk overlap|More overlap = ideas don't get cut off. More overlap = redundant storage.|
|Top-k (how many chunks to retrieve)|More chunks = more coverage. But they eat context window budget.|
|Embedding model|Better model = better semantic matching. Also more expensive.|
|Re-ranking|A second model re-scores retrieved chunks for relevance. Better quality, adds latency.|

---

**Advanced RAG: beyond basic retrieval**

Basic RAG retrieves chunks and feeds them in. Advanced RAG adds smarter steps:Three powerful advanced techniques worth knowing:

**Query rewriting** — before searching, an LLM cleans up the user's question. "My login is broken" becomes "steps to fix login authentication failure," which retrieves much better results.

**HyDE (Hypothetical Document Embeddings)** — instead of embedding the question, you ask the LLM to write a _fake ideal answer_, then embed that. Since the fake answer looks like the kind of document you're searching for, it matches stored chunks far better than the raw question.

**Re-ranking** — after retrieval, a second smaller model reads each chunk and scores it for actual relevance to the question. You keep only the top scorers. This adds a second quality gate before anything enters the context window.

---

**Where RAG fits in the big picture**

RAG is the bridge between the fixed knowledge baked into model weights during training and the dynamic, private, up-to-date knowledge your application needs. Whenever you hear about a chatbot that "knows your documents," a legal AI that "searches case law," or a customer support bot that "reads your help center" — that's RAG underneath.

Want to go into prompt engineering next, or dive into how you'd actually build a RAG system in code?