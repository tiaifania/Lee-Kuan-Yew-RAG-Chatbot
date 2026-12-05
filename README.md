# Lee-Kuan-Yew-RAG-Chatbot

Technical Approach & Implementation Notes

1. Technical Approach: Retrieval-Augmented Generation (RAG)
The chatbot was developed using a Retrieval-Augmented Generation (RAG) approach. Instead of training a language model from scratch or fine-tuning it with a large dataset, the system uses an existing Large Language Model (LLM) combined with a curated knowledge base containing documents related to Lee Kuan Yew.
When a user submits a question, the system searches the knowledge base for relevant passages and retrieves the most semantically related information. These passages are then provided to the LLM as additional context to generate a response. This approach helps the chatbot answer questions using documented historical information rather than relying entirely on the model's pre-existing knowledge.
A customized system prompt is also used to guide the model's responses. It instructs the chatbot to simulate Lee Kuan Yew's communication style, including his direct, pragmatic, and analytical approach. The chatbot is encouraged to respond in the first person when discussing historical events he personally experienced, while avoiding fabricated memories, opinions, or quotations. It is designed as a historical persona simulation, not as an authentic representation of Lee Kuan Yew.

2. Data Sources
The knowledge base consists of six PDF documents containing speeches, interviews, and written material related to Lee Kuan Yew:
  1. Lee Kuan Yew – Speeches – HKU Honorary Graduates*
  2. Lee Kuan Yew: The Man and His Ideas*
  3. Transcript of the Speech by the Prime Minister Mr. Lee Kuan Yew in English at the Serangoon Gardens Circus on Saturday, 11th December, 1965*
  4. Transcript of Speech by the Prime Minister, Mr. Lee Kuan Yew, at a Convocation Dinner of the University of Singapore, held at Adelphi Hotel on 19th June, 1967*
  5. Transcript of Speech by the Prime Minister, Mr. Lee Kuan Yew, at a Dinner held at the Tanjong Pagar Community Centre, in Honour of National Servicemen on 15th September, 1968*
  6. Transcript of an Interview Given by the Prime Minister, Mr. Lee Kuan Yew, at NZBC House on 11th March, 1965*

Additional online references were used to support the research and collection of relevant materials:
- [Prime Minister's Office Singapore – Mr. Lee Kuan Yew](https://www.pmo.gov.sg/about-us/past-prime-ministers/mr-lee-kuan-yew/)
- [EBSCO – Lee Kuan Yew Biography](https://www.ebsco.com/research-starters/biography/lee-kuan-yew/)
- [Petir – Lee Kuan Yew's "Never Fear" Speech](https://petir.sg/1965/09/12/lky-never-fear-speech/)
- [Inroads – An Interview with Lee Kuan Yew](https://inroadsjournal.ca/an-interview-with-lee-kuan-yew/)
Priority is given to speeches, interviews, and other first-hand materials because they provide direct examples of Lee Kuan Yew's arguments, perspectives, and communication style.

3. Model Choices and Local AI Environment
The system uses the following locally hosted AI components:
- LLM: Qwen3 4B – Generates conversational responses based on the user's question, retrieved documents, and the customized persona instructions.
- Embedding Model: nomic-embed-text – Converts document passages and user queries into numerical vectors to support semantic similarity search.
- AI Runtime: Ollama – Runs the language and embedding models locally without requiring external model API calls.
- RAG Platform: AnythingLLM – Manages the chatbot workspace, document ingestion, retrieval process, and integration with the local models.
- Vector Database: LanceDB – Stores document embeddings and enables similarity-based retrieval.
The main reason for choosing a locally running AI environment was to avoid depending on external AI model APIs, particularly their usage quotas, rate limits, and per-token costs. This makes it possible to experiment with prompts, test the chatbot repeatedly, and process questions without consuming a paid API balance.
The trade-off is that local inference relies on the computer's available hardware resources. The chatbot may take longer to generate responses, especially when running on a computer with 16 GB of RAM and integrated graphics rather than a dedicated GPU. Although this setup reduces dependence on external API limitations, it still has hardware and model context-window constraints.

4. Technical Architecture and Implementation
The implementation follows this workflow:
Document Ingestion → Text Extraction and Chunking → Embedding Generation → Vector Storage → Semantic Retrieval → LLM Response Generation

1. Document ingestion: The six PDF documents are uploaded to the AnythingLLM workspace to establish the chatbot's knowledge base.
2. Text extraction and chunking: The platform extracts the document text and divides it into smaller passages so that relevant information can be retrieved more efficiently.
3. Embedding generation: The `nomic-embed-text` model converts each passage into a vector representation that captures its semantic meaning.
4. Vector storage: The generated embeddings are stored in LanceDB for subsequent similarity searches.
5. Semantic retrieval: When a user submits a question, the system converts it into an embedding and searches for the most relevant passages from the knowledge base.
6. Response generation: The retrieved passages, user question, and customized system prompt are passed to Qwen3 4B through Ollama. The model then generates a response that follows the intended persona and uses the retrieved information as its primary reference.

The system can be summarized as:
User Question → AnythingLLM Retrieval → LanceDB → Relevant Document Passages → Qwen3 4B (Ollama) + System Prompt → Generated Response

5. Evaluation Methods
The chatbot is evaluated through manual functional and qualitative testing. A collection of test questions is used to examine whether the system can retrieve relevant information and generate appropriate responses.
The evaluation focuses on the following criteria:

- Retrieval Relevance: Whether the retrieved document passages are relevant to the user's question.
- Historical Accuracy: Whether the generated response is consistent with the information available in the source documents.
- Contextual Faithfulness: Whether the response is grounded in the retrieved information rather than introducing unsupported details.
- Persona Consistency: Whether the chatbot maintains Lee Kuan Yew's intended communication style, including directness, pragmatism, and analytical reasoning.
- Response Quality: Whether the answer is clear, coherent, relevant, and sufficiently informative.
- Source Attribution: Whether the chatbot identifies its supporting documents when appropriate.

Test questions cover several topics, including Singapore's separation from Malaysia, national development, leadership, education, economic policies, and hypothetical contemporary issues.
During initial testing, the chatbot's response to the question *"Why did Singapore separate from Malaysia?"* was more like an academic historical explanation, using third-person descriptions instead of the intended first-person conversational style. Based on this observation, the system prompt was refined to encourage first-person responses while maintaining historical accuracy and avoiding fabricated statements.
This evaluation approach helps identify weaknesses in document retrieval, response generation, and persona consistency, providing a basis for further improvements.
