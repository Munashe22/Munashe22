## Introducing Myself
***
![alt text](https://github.com/Munashe22/Munashe22/blob/main/github_readme_header.png?raw=true)

Hello, I'm Munashe. I am a Data Scientist focused on applied AI: agentic LLM systems, deep learning, and large-scale data analysis, with a background in management consulting and analytics.

- Building agentic and retrieval-augmented (RAG) LLM systems with LangGraph, Amazon Bedrock and Glean, including verification of claims against cited sources
- Training and evaluating deep learning, computer vision and reinforcement learning models in Python (PyTorch)
- Processing large datasets with Spark (PySpark) on AWS, and shipping the results as Streamlit dashboards
- Statistical modeling and experiment design in Python and R (regression, forecasting, boosting)
- SQL and API data collection, with dashboards in Tableau, Power BI and Metabase

# Tools

- Languages: Python, R, SQL
- GenAI and agents: LangGraph, Amazon Bedrock, Glean; RAG and agentic RAG; agent evaluation and observability (Langfuse); claim verification and guardrails
- ML: PyTorch, scikit-learn; deep learning, computer vision, reinforcement learning
- Data engineering: PySpark, dbt, AWS (S3, Spark clusters), H3 geospatial indexing, Git, Docker
- Visualization: Tableau, Power BI, Metabase, Streamlit

# Projects

### DevAccess: Can an Agent Give Swahili Speakers Cited Answers From English Development Data?

Much of the public record on development is published in English and split between long reports and separate datasets, so people who work in Swahili, for example, can't easily use it. DevAccess is a multi-agent system, built in LangGraph, that answers Swahili questions with cited Swahili answers. A Supervisor coordinates four agents that plan the request, retrieve from the UN SDG database, World Bank climate data and project reports, and check each drafted claim against its evidence before it is shown. On 50 held-out questions it passed 43 (86%) against 36 (72%) for each RAG baseline. Promising but not yet conclusive: that run followed a fix made after seeing earlier results, and the gap is not statistically significant. In progress: replacing the fixed retrieval route with model-driven tool use.
[Project Repo](https://github.com/Munashe22/DevAccess)
<a href="https://github.com/Munashe22/DevAccess/blob/main/deliverables/poster/DevAccess-poster.pdf" style="color:blue;">See The Poster</a>

### Capsplit: Did Reinforcement Learning Teach the Model Something New?

When reinforcement learning improves a policy, it either does more often what it could already do (reliability) or learns to reach what it effectively couldn't before (capability). Success rate and pass@k can't tell the two apart. Capsplit splits a policy's gain into those two parts at a stated sampling budget, tested exactly in grid worlds and a small sequence task, then on a 0.5B language model. The method recovered all 624 planted answers, though that check isn't blind, and the language-model result was inconclusive.
[Project Repo](https://github.com/Munashe22/Capsplit)
<a href="https://github.com/Munashe22/Capsplit/blob/main/report/final_report.pdf" style="color:blue;">Read The Paper</a>

### ACLED-Mapped: How Many People Live Near Fatal Conflict?

A scalable spatial analysis of civilian exposure to fatal armed conflict, built to update ACLED's Conflict Exposure Calculator with newer population data. The pipeline joins geocoded conflict events to high-resolution population grids (WorldPop and GHS-POP) using PySpark on AWS, then estimates how many people live within 1, 2, or 5 km of fatal events each year, and how sensitive those estimates are to event-location precision and buffer size. Case study: Myanmar, 2020–2025. Includes a demo interactive Streamlit dashboard.
<a href="https://munashe22.github.io/ACLED-Mapped-Report/" style="color:blue;">Read The Report</a>
[Project Repo](https://github.com/Munashe22/ACLED-Mapped)

### Do Gen Z Have It Tough? The U.S. Economy Over the Years

An evidence-driven mini-analysis examining whether Gen Z (born ~1997–2012) faces worse economic prospects than prior generations. Using historical data, the project compares three core needs—healthcare, housing, and food security—across generations (1960–present) to assess whether Gen Z is worse off; findings point to worsening housing affordability, unequal healthcare burdens, and persistent food insecurity for vulnerable groups.
<a href="https://munashe.georgetown.domains/US-Economy-Mini-Viz/" style="color:blue;">See The Website</a>
[Project Repo](https://github.com/Munashe22/US-Economy-Boomers-Millenials-GenZ)

### Barbados Traffic Prediction using Neural Networks
Predicting traffic using computer vision to identify the root causes of traffic in a Barbados roundabout. Full data science pipeline leveraging Pytorch, YOLO model, Random Forest models, and other machine learning techniques.
[Project Repo](https://github.com/Munashe22/Barbados-Traffic-Prediction-Using-Deep-Learning/tree/main)

### Understanding Cancer Outcomes: Breast vs. Cervical Cancer
The project investigates survival patterns in breast and cervical cancer using data from The Cancer Genome Atlas (TCGA). Patients with the same diagnosis often experience different outcomes based on factors such as age, cancer stage, treatment received, and other clinical variables. Understanding these patterns can support improvements in patient care and the personalization of treatment strategies. Full Data Science pipeline leveraging Python (including parametric machine learning, classic regression, and boosting methods for prediction)
<a href="https://munashe.georgetown.domains/DSAN-5000-Project/" style="color:blue;">See The Website</a>
[Project Repo](https://github.com/Munashe22/Understanding-Cancer-Outcomes-Breast-vs-Cervical)

### Global Analysis of Sentiment and Bias in News Headlines
The world changed dramatically during and after the COVID-19 pandemic: dramatic shifts to online platforms, growing distrust of traditional news media, rising reliance on social media, and self-reinforcing negative feedback loops from recommendation algorithms. These changes raise an important research question: how is the news landscape evolving in the U.S. compared with the rest of the world? News headlines are among the most influential aspects of journalism. They shape a reader’s first impressions, guide opinions, and circulate through news recommendation algorithms. Unfortunately, this increasing reliance on headlines has also been exploited to inject or reinforce media biases.
<a href="https://github.com/Munashe22/Sentiment-and-Bias-in-Headlines/blob/main/eda/sentiment.png" style="color:purple;">See a viz</a>
[Project Repo](https://github.com/Munashe22/Sentiment-and-Bias-in-Headlines)

# Connect with me

- [LinkedIn](https://www.linkedin.com/in/munashe-mhlanga/)

# Additional Info

- Languages: English, Shona, Ndebele, Zulu, French
- Interests: Soccer, Basketball, Formula 1, Muay Thai, Hiking
