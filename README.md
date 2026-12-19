# SQL Agent for MySQL (learning project)

I built this to understand how an AI "agent" actually works under the hood. You ask a question in Arabic or English, a Gemini model writes a SQL query, my code runs it on a MySQL database, and the model explains the result.

The point of the project is the loop in the middle (the "harness"), not the model. I wrote that part myself instead of using a framework.

Built by Mohamed Alaa, Data Analyst.

**Status:** work in progress. I have only tried it on a few questions so far, and I plan to test it properly (see "What I want to add next") and update this repo.

## How it works

1. I send the question to the model, together with the database schema.
2. If the model decides it needs data, it asks me to run a query through a `run_sql` tool.
3. My code runs the query and sends the rows back to the model.
4. The model answers in plain language. The loop stops after a maximum number of steps.

Every generated query is printed (`[SQL] ...`) so I can check it myself.

## Setup

1. Install MySQL 8 and the `sakila` sample database (it ships with MySQL Workbench's installer).
2. Create a read-only user in MySQL:

```sql
CREATE USER 'agent_ro'@'localhost' IDENTIFIED BY 'choose_a_password';
GRANT SELECT ON sakila.* TO 'agent_ro'@'localhost';
FLUSH PRIVILEGES;
```

3. Get a free Gemini API key from Google AI Studio and store it in an environment variable called `GEMINI_API_KEY`. Never put it in the code.
4. Install the libraries:

```
pip install -r requirements.txt
```

5. Open `sql_agent_mysql.ipynb` and run the cells in order. The MySQL password is typed into a hidden prompt, so it is never saved in the notebook.

## Security choices

- The agent connects with a MySQL user that can only `SELECT`, so even a bad query cannot change data.
- A second check in code rejects anything that does not start with `SELECT` or `WITH`.
- Results are capped at 50 rows.
- No keys or passwords are stored in this repo.

## Limitations (being honest)

- The model can write a wrong query and still answer with confidence. Always read the printed SQL.
- No memory between questions yet.
- Only tested on the sample `sakila` database.
- The free Gemini tier has rate limits and, as far as I know, may use inputs to improve Google products, so do not point this at private or company data.

## What I want to add next

- An accuracy test: 10 questions with known answers, and a score for how often the agent gets them right.
- Conversation memory.
- Testing it on a real dataset I cleaned myself.
