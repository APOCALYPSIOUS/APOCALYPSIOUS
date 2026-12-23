# Hi, I'm Mohamed Ayoub Bihmane

AI engineer in Casablanca, Morocco. I build document AI and LLM systems for clients, from the first extraction prompt to the GPU server and the production pipeline that keep them running.

### Client work

My recent work is private, so clients, code and data stay unnamed. This is what I build.

**Document processing pipeline** · Python, OCR and vision models, Claude, Azure OpenAI, Qwen, Airflow, MinIO<br>
A pipeline that classifies scanned files page by page and extracts structured data from them.
- Two interchangeable modes: OCR followed by an LLM, or a vision model reading the page images directly
- Hallucination detection, field validation and matching against reference data
- Crash recovery and retries, scheduled runs, separate development and production releases
- Cost, latency and quality tracking in Prometheus, PostgreSQL and Grafana

**Multi-party report extraction** · Python, vision models, Celery, RabbitMQ<br>
Extracts the people and organisations named in long reports and links them to each other. Autoscaling workers process one document per task.

**AI-assisted inspection reports** · FastAPI, Claude, RabbitMQ, Azure Service Bus, Azure Container Apps<br>
A web application that turns site notes, photos and videos into a pre-filled form, then a drafted report exported to Word. I built the backend, including a job system with retries and recovery of failed jobs.

**Self-hosted LLM serving** · Python, SGLang, vLLM, Docker, NVIDIA GPUs<br>
A service that loads, unloads and serves open models such as Qwen on on-premises GPUs, including GPU assignment, image input and diagnosing hardware failures in production.

### What I work with

| | |
|---|---|
| **LLMs and vision** | Claude, Azure OpenAI, Qwen, structured extraction, retrieval-augmented generation, evaluation |
| **Model serving** | SGLang, vLLM, GPU monitoring |
| **Backend** | Python, FastAPI, Celery, Java, Spring Boot, Node.js |
| **Data and messaging** | PostgreSQL, MinIO, RabbitMQ, Kafka, MySQL, MongoDB |
| **Operations** | Docker, CI/CD, Airflow, Azure, Prometheus, Grafana |

### Personal projects

- **[Course enrolment microservices](https://github.com/APOCALYPSIOUS/microservices)**: Spring Cloud services with a gateway, service discovery, Kafka and tracing
- **[Telecom billing pipeline](https://github.com/APOCALYPSIOUS/spring-batch)**: a Spring Batch job that prices monthly phone usage
- **[Darija comment transliterator](https://github.com/APOCALYPSIOUS/Project)**: a JavaFX app that converts Latin-script Moroccan Arabic to Arabic script
- **[Task manager API](https://github.com/APOCALYPSIOUS/tachesapp)**: a REST API with Express, MongoDB and JWT
