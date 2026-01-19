🚀 AX Journey: Web to AI Engineer
3년 차 웹 개발자의 AI Transformation(AX) 도전기입니다. > 단순히 AI를 사용하는 것을 넘어, 비즈니스 문제를 해결하는 실무형 AI 엔지니어로 성장하는 과정을 기록합니다.

📌 Vision
Web Native: 탄탄한 웹 개발 기본기 (JS/Java/Backend)

AI Powered: LLM과 RAG를 활용한 지능형 서비스 구현 능력

Problem Solver: 기술을 도구로 비즈니스 가치를 창출하는 역량

🛠 Tech Stack (Transition)
Category	Stack	Status
Languages	Java, JavaScript → Python	🟡 Learning
Frameworks	Spring Boot, React → FastAPI, LangChain	🟡 Learning
Databases	MySQL, PostgreSQL → ChromaDB, Pinecone	🟡 Learning
AI/LLM	OpenAI API, Prompt Engineering	🟡 Learning

📅 Learning Roadmap (2026)
[ ] Step 1: Python & AI Basics

[ ] Python 비동기 처리 및 데이터 가공 기초

[ ] OpenAI API / Claude API 연동 숙달

[ ] Step 2: RAG (Retrieval-Augmented Generation) 마스터

[ ] Vector Database (ChromaDB) 기초 및 실습

[ ] LangChain을 이용한 문서 기반 질의응답 시스템 구축

[ ] Step 3: AI 서비스 최적화 & 서빙

[ ] 프롬프트 엔지니어링 고도화 (Few-shot, CoT)

[ ] LLM 응답 속도 최적화 (Streaming, Caching)

🧪 Experiments & Insights *****
공부하면서 겪은 시행착오와 해결 과정을 기록합니다. 

1. RAG 성능 개선 실험 (예시)

문제: PDF 문서를 읽어올 때 표(Table) 데이터를 AI가 인식하지 못함.

시도: 단순 Text Splitter 대신 Unstructured 라이브러리를 사용해 레이아웃 분석 적용.

결과: 표 형태의 데이터에 대한 답변 정확도 40% 향상.

2. 비용 및 속도 최적화 (예시)

문제: 모든 요청을 GPT-4로 처리하니 비용과 응답 속도가 부담됨.

시도: 단순 분류 작업은 GPT-3.5-Turbo(또는 GPT-4o-mini)로, 복잡한 추론은 GPT-4로 분기 처리.

결과: 운영 비용 약 60% 절감.

graph TD
    subgraph "Frontend (Web)"
        A[User Query] --> B[React/Next.js Interface]
    end

    subgraph "AX Backend (FastAPI)"
        B --> C{Orchestrator: LangChain}
        C --> D[Embedding Model]
        D --> E[(Vector DB: ChromaDB)]
        E -->|Retrieve Context| C
        C --> F[LLM: GPT-4o / Claude 3]
    end

    F -->|Streaming Response| B

📂 Projects
[Project 1] My-Internal-Doc-Chatbot 🤖

설명: 사내 위키와 PDF를 학습하여 답변해 주는 RAG 기반 챗봇

Tech: Python, FastAPI, LangChain, ChromaDB, OpenAI

Key Feature: 소스 문서 출처 표시 기능, 스트리밍 응답 UI 구현