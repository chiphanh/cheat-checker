# Cheat Checker — Source Code Similarity Analysis

A full-stack application that processes programming submissions, analyses code similarity. The interactive data visualisation helps instructors identify potential plagiarism and make actionable decisions.

![Similarity Analysis Dashboard](docs/images/pccheck.png)

## Architecture & Tech Stack

![System Architecture](docs/images/tech-stack.png)

- **Backend:** Python, Django, REST APIs
- **Data processing:** Pandas, Dolos
- **Database:** PostgreSQL, Flyway
- **Frontend:** Next.js, React, TypeScript, Mantine
- **Infrastructure:** Docker, Docker Compose

## Data Pipeline

The application retrieves programming submissions, preprocesses source files, calculates pairwise similarity scores and persists the results in PostgreSQL for further analysis.

![Data Processing Workflow](docs/images/check_full.png)

## Data Analysis & Visualisation

- Statistics: Analyse the distribution of maximum similarity scores, including mean, median and upper quartile.
- Clustering: Group related submissions based on a configurable similarity threshold, allowing supervisors to investigate multiple similar submissions together.
- Code review: Compare source code side by side, inspect differences. Lectures can here decide if an individual submission as plagismed or not, patch decision is also supported.

![Interactive Code Comparison](docs/images/code_comp.png)

## Getting Started

Full submission processing requires access to the original Git repositories.

# basic cmds

`docker-compose` build
docker-compose build --no-cache: force full rebuild

# bring up application

docker-compose up

combine
docker-compose up --build

`docker-compose down`: bring down application

# iamge and container-related cmds

`docker images`: list all images
`docker rmi [image_id]`: remove image with id

To delete all containers including its volumes use,

`docker rm -vf $(docker ps -aq)`

To delete all the images,
`docker rmi -f $(docker images -aq)`
