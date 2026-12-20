# Master Resume Library: Alex Rivera

> A fictional example. Every name, project and number here is made up, to show the
> format. Replace it all with your own.

## Header
- name: Alex Rivera
- email: alex.rivera@example.com
- github: github.com/example-alex
- linkedin: linkedin.com/in/example-alex

## Education
### Example State University
- degree: Bachelor of Science in Computer Science
- dates: Expected 2028
- coursework-pool:
  - Data Structures & Algorithms `algorithms` `java` `cpp`
  - Operating Systems `systems` `c`
  - Databases `backend` `sql`
  - Machine Learning `ai` `python` — status: Fall 2027 (show once the term starts)
- never show: GPA

## Technical skills pool
- **Languages:** Python `python` `ai`, Java `java` `backend`, C `c` `systems`,
  SQL `sql` `backend`, TypeScript `frontend`
- **Frameworks & Libraries:** Flask `python` `backend`, React `frontend`,
  pytest `testing` `python`, JUnit 5 `testing` `java`
- **Tools & Platforms:** Linux `linux` `systems`, Git, Docker `devops`,
  PostgreSQL `sql` `backend`, GitHub Actions (CI/CD) `devops` `testing`

## Projects

### P1: Campus Study-Room Booker
- role: Backend Developer
- dates: Jan 2027 – Apr 2027
- tags: `backend` `python` `sql` `api` `testing` `teamwork`
- tech: Python, Flask, PostgreSQL, Docker
- tech-pool: Python, Flask, PostgreSQL, SQL, Docker, pytest, GitHub Actions
- facts: course project, 4-person team. Alex built the booking API and database schema.
  60 pytest tests (team total). About 40 classmates used it during finals week.
- bullets:
  - **P1-1** `backend` `api` `python` — Built a Flask REST API for booking campus study
    rooms, with a PostgreSQL schema that prevents double bookings.
    - alt: Designed the PostgreSQL schema and Flask REST endpoints for a room-booking
      service, enforcing no double bookings at the database level.
  - **P1-2** `testing` `devops` — Set up GitHub Actions CI running a 60-test pytest suite
    on every pull request for a 4-person team.
- note: "about 40 users" only during finals week; never say "used by students campus-wide".

### P2: Tiny Memory Allocator
- role: Systems Programmer
- dates: Oct 2026
- tags: `c` `systems` `linux`
- tech: C, Linux, Valgrind
- tech-pool: C, Linux, Valgrind, GDB, Make
- bullets:
  - **P2-1** `c` `systems` — Implemented malloc/free in C with an explicit free list and
    block coalescing, verified leak-free with Valgrind.
- TODO: benchmark against glibc malloc?

### P3: Recipe Recommender
- role: Developer
- dates: Summer 2026
- tags: `python` `ai` `frontend`
- tech: Python, scikit-learn, React
- tech-pool: Python, scikit-learn, pandas, React, TypeScript
- bullets:
  - **P3-1** `ai` `python` — Built a content-based recipe recommender in Python with
    scikit-learn (TF-IDF on ingredients and cosine similarity).
  - **P3-2** `frontend` — Built a React front end for searching recipes and viewing
    recommendations.
- planned: deploy publicly (not done; never put on a resume)

## Work experience

### W1: Corner Café
- role: Barista
- dates: Jun 2025 – Present
- location: Springfield
- tags: `customer-service` `teamwork`
- bullets:
  - **W1-1** `customer-service` — Serve 150+ customers per shift in a fast-paced café,
    handling cash and card payments.
  - **W1-2** `teamwork` — Train new staff on drink preparation and opening procedures.

## Activities & interests
- **A1** `algorithms` — **ACM Programming Club** — Weekly contest participant
- **A2** `leadership` — **CS Society** — Workshop organizer, ran 3 intro-to-Git sessions

## Profiles

### backend — Backend / Data
- triggers: backend, API, REST, SQL, PostgreSQL, Flask, Java, server, database
- lead tags: `backend` `api` `sql` `testing`
- projects (default order): P1, P3, P2
- bullet picks: P1-1, P1-2 · P3-1 · P2-1
- languages line order: Python, SQL, Java, C, TypeScript
- coursework: Databases, Data Structures & Algorithms, Operating Systems
- activities: A2 first

### systems — Systems / C
- triggers: systems, C, Linux, memory, operating systems, embedded, performance
- lead tags: `systems` `c` `linux`
- projects (default order): P2, P1, P3
- bullet picks: P2-1 · P1-1, P1-2 · P3-1
- languages line order: C, Python, Java, SQL
- coursework: Operating Systems, Data Structures & Algorithms
- activities: A1 first

### general — General (fallback)
- use when: no profile clearly wins, or the role is generic
- projects (default order): P1, P2, P3
- bullet picks: main text of each bullet
- activities: all, original order
