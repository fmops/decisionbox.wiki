1. Install the DecisionBox SDK.
1. Replace Existing Code: Replace code using OpenAI function calls or structured outputs with simple API calls to DecisionBox wherever you have a critical decision in your app, for which you need accuracy analytics, and improvements over time. Initially we recommend you just instrument your existing decisions from your LLM service, so that you capture a baseline of decision quality, before calling your new Classifer.
1. Create Task-Specific Model: DecisionBox automatically creates small, task-specific models for each key decision point within your app.
1. Efficiently label response data to establish a baseline for accuracy.
1. Replace function calls, invoke your Classifer for each critical decision.
1. As the app is used, label further responses using the DecisionBox guided interface.
1. Now you can train your DecisionBox models and promote them to production to see immediate improvements in decision accuracy.
1. Share Metrics: Share accuracy metrics with stakeholders to demonstrate the impact of DecisionBox on your app's performance.
