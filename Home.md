Welcome to the DecisionBox wiki!

We're glad you're here.  Please engage in feedback at https://github.com/fmops/decisionbox/discussions 

For Installation Details, please see the README.md in the repo of the version you're working with.

RESTful API specification at: https://decisionbox.blueteam.ai/swaggerui 

# Product Overview

The purpose of this product is to allow you to radically improve your LLM app so it gets smarter with more data.  Using DecisionBox, you'll be creating machine learning models, task-specific small classifiers to improve decisions and therefore app quality, and training them in minutes, with  no specialized data science skillset needed.  And you'll have data to prove your app is getting better the more it's used.

## The Problem

Building high-quality LLM applications often hinges on the accuracy of critical decision points within your app. While OpenAI function calls may suffice for quick prototypes, achieving production-level accuracy often necessitates laborious prompt engineering, which yields diminishing returns. Additionally, not every development team has the luxury of a dedicated data science team to support every app they build.

## The DecisionBox Solution

DecisionBox empowers developers to make high-accuracy decisions within their LLM apps that continuously improve with more data. It streamlines the data science process into a simple API, allowing developers to achieve business-critical outcomes without extensive data science expertise.

## SDK Benefits

* **High Accuracy Decisions**: Make critical decisions within your app with confidence, knowing they're backed by a robust data science process.
* **Continuous Improvement**: As your app gathers more data, DecisionBox models learn and adapt, further enhancing decision accuracy.
* **Ongoing Accuracy Metrics**: Track and monitor decision accuracy to ensure your app meets your business objectives.
* **Resource Efficiency**: Simplify the data science process with an easy-to-use API, eliminating the need for specialized resources. Spend less time with brittle prompt engineering, more time building amazing apps.

## High Level Developer User Journey

1. Install the DecisionBox SDK.
1. Replace Existing Code: Replace code using OpenAI function calls or structured outputs with simple API calls to DecisionBox wherever you have a critical decision in your app, for which you need accuracy analytics, and improvements over time. Initially we recommend you just instrument your existing decisions from your LLM service, so that you capture a baseline of decision quality, before calling your new Classifer.
1. Create Task-Specific Model: DecisionBox automatically creates small, task-specific models for each key decision point within your app.
1. Efficiently label response data to establish a baseline for accuracy.
1. Replace function calls, invoke your Classifer for each critical decision.
1. As the app is used, label further responses using the DecisionBox guided interface.
1. Now you can train your DecisionBox models and promote them to production to see immediate improvements in decision accuracy.
1. Share Metrics: Share accuracy metrics with stakeholders to demonstrate the impact of DecisionBox on your app's performance.