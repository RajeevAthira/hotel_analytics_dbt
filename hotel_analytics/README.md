Welcome to your new dbt project!

### Using the starter project

Try running the following commands:
- dbt run
- dbt test


### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices



--Define the metrics before building it
#1  Business questions:
    How does actual revenue compare to the approved budget, by property, department and fiscal quarter?
    Which booking sources, states and market segments drive room nights and revenue?
    What are occupancy and ARR by property and month?
#2  KPI definitions. Write each formula out:
    Occupancy % = room nights sold ÷ rooms available
    ARR = room revenue ÷ room nights sold
    Variance = actual − budget; variance % = variance ÷ budget
    Contribution % = segment revenue ÷ total revenue
#3  Rules you already know from the real project:
    Only approved budgets are used.
    The fiscal year runs April–March.
    Variance is measured against the original quarterly allocation.
    PMS revenue groups map to SubGL through a mapping table.