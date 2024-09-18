Welcome to the DecisionBox wiki!

We're glad you're here.  Please engage in feedback at https://github.com/fmops/decisionbox/discussions 

For Installation Details, please see the README.md in the repo of the version you're working with.

# Product Overview

The purpose of this product is to allow you to radically improve your LLM app so it gets smarter with more data.  Using DecisionBox, you'll be creating machine learning models, task-specific small classifiers to improve decisions and therefore app quality, and training them in minutes, with  no specialized data science skillset needed.  And you'll have data to prove your app is getting better the more it's used.

## The Problem

Building high-quality LLM applications often hinges on the accuracy of critical decision points within your app. While OpenAI function calls may suffice for quick prototypes, achieving production-level accuracy often necessitates laborious prompt engineering, which yields diminishing returns. Additionally, not every development team has the luxury of a dedicated data science team to support every app they build.

## The DecisionBox Solution

DecisionBox empowers developers to make high-accuracy decisions within their LLM apps that continuously improve with more data. It streamlines the data science process into a simple API, allowing developers to achieve business-critical outcomes without extensive data science expertise.

## SDK Benefits:

* High Accuracy Decisions: Make critical decisions within your app with confidence, knowing they're backed by a robust data science process.
* Continuous Improvement: As your app gathers more data, DecisionBox models learn and adapt, further enhancing decision accuracy.
* Ongoing Accuracy Metrics: Track and monitor decision accuracy to ensure your app meets your business objectives.
* Resource Efficiency: Simplify the data science process with an easy-to-use API, eliminating the need for specialized resources. Spend less time with brittle prompt engineering, more time building amazing apps.

# High Level Developer Journey

1. Install the DecisionBox SDK.
1. Replace Existing Code: Replace code using OpenAI function calls or structured outputs with simple API calls to DecisionBox wherever you have a critical decision in your app, for which you need accuracy analytics, and improvements over time. Initially we recommend you just instrument your existing decisions from your LLM service, so that you capture a baseline of decision quality, before calling your new Classifer.
1. Create Task-Specific Model: DecisionBox automatically creates small, task-specific models for each key decision point within your app.
1. Efficiently label response data to establish a baseline for accuracy.
1. Replace function calls, invoke your Classifer for each critical decision.
1. As the app is used, label further responses using the DecisionBox guided interface.
1. Now you can train your DecisionBox models and promote them to production to see immediate improvements in decision accuracy.
1. Share Metrics: Share accuracy metrics with stakeholders to demonstrate the impact of DecisionBox on your app's performance.

# Product Walk Through

## Creating A Decision Site

You'll want to create a Decision Site for a specific place in your code where you need to get telemetry on decision quality, and take command of improving this over time with more usage and data.   When you're prioritizing where to start, it's best to select decisions involving model routing, tool selection, or a decision which is highly pivotal to your app's success, which can benefit from human supervision and review.  Also consider where you need transparency from an audit perspective. Perhaps you got a quick prototype running by using a function call to a model server, but the responses aren't consistent, sometimes there might be AI hallucinations, or the stakes are so high with the output that you must be able to explain and ensure that future responses are higher quality.

Consider also where you've used prompt engineering to improve results to a degree, but that was painful.  And a one-time fix isn't sufficient.  You want to use a continuously learning model but under your keen eye.  In some cases you'd really like to show your stakeholder data so they see the impact of machine learning.  Lastly you  need consistency, ie, public model generations can vary greatly from one month to the next.

Decisions which can be implemented with perfect, repeatable quality through an algorithm are probably not a good choice.

So on the top screen, create your first Decision Site - give it a descriptive name which matches a notation such that you can locate it easily in code.  You can always change this name anytime with the Edit button.

As part of creating this Decision Site, you can specify the outputs or "choices" you're looking for from this decision point, with the Add Choice button.  What you're actually doing at this point is creating a baseline Classifier which will be automatically configured for you as the Decision Site is created.  The choices may be binary such as yes/no or red/green or multiple output such as always/sometimes/never.  Use "Add Choice" until you're satisfied then "Save Decision Site."  The next screen will show you a generic sample of how to use the API to submit data to the decision engine.

When you click OK you'll be returned to the listing of all the Decision Sites you've created.

## Creating Classifiers

Once you have a Decision Site, you'll want to create a Classifier to automatically assign data to a range of classes which you specify.  Later on, you'll evaluate these predictions and train the system.  But remember, a baseline Classifier was already created for you.   So what you do next depends on whether your objective is to improve decisions in an LLM-based app, or creating something fresh.

### If Modifying A Running App

Before you start improving decisions, you probably want to establish a baseline measure for the decision quality which you're getting from your existing function calls, so you can measure improvement as you transition to Machine Learning.  In this case, you'll want to use the API to send data to the decision engine, which will use the baseline classifier just created for you.  However you'll leave your function call in place for now.  As the app runs, whether this be with production data or synthetic testing, enough data can be gathered to establish a baseline metric for decision quality. 

After creating a new Decision Site, you can accept the default Classifier name "baseline" or make the name more descriptive.  To do this, click on the row listing your Decision Site, then List Classifiers, click on Baseline, then Edit.  Once data is being sent, it will appear under under Decisions.

### If Creating A New App

If you're creating a new application or a new decision point in any app, and you're ready to jump into machine learning to drive decision quality, then you can call the API to use your Classifier for the decision, and it will automatically be instrumented. In this case your first training run will establish baseline decision quality data.

## Working With Classifiers

A Decision Site is created with one default Classifier, but you may wish to evolve the classes of output defined over time.  Editing an active Classifier could create complications with regard to analytics trained with a previous version of the Classifier, so a given Classifier cannot be changed once created.   To implement changes, simply create a new Classifier associated with your Decision Site and use it going forward.  

Clicking on a Decision Site will show the number of Classifiers, and which are active at the present time.  To get more detail, click on List Classifiers.  Note the Status and Active fields indicate if a Classifier is ready or currently in use.  On this screen you can Delete a Classifier no longer needed.

To create a new Classifier using the UI, just click New Classifier, name it, and indicate the training parameters if you wish to change the defaults.  Epochs in Machine Learning refer to one pass of Training Data through the algorithm.  Keep in mind that higher numbers may improve quality, but take longer for training to run, which may be more expensive.  

If the Decision Engine has been sent data, and you have labelled the data, eligibility to start a Training run will be noted as the "Train" command appears next to a Classifier on the Classifier listing page.  Of course, training occurs asynchronously, so once you add work to the queue you will receive a confirmation if successfully submitted. 

If the training run is successful, you'll see the Promote command appear.  This means you may push the new model to production anytime you're ready.

To see changes in status for this page, you may need to refresh it.

## Data Labeling 

The power of supervised learning stems from data labelling. You may be in a position to do this yourself, or engage a subject matter expert with domain expertise regarding this type of decision.  Careful data labelling will ensure that your application's decisions continue to improve.  If your Classifier accuracy performance is not trending in the expected manner, you may wish to go back and re-label data, and/or delete outliers. 

Deleting records may be necessary if you see irrelevant data, you notice extraordinary privacy implications, excessive duplicates, or other reasons.  However, it's important to be cautious and generally avoid deleting records.  

Re-labeling may be needed if you notice a labeling error, or you have improved your understanding of the requirement of the decision itself.  Also, real-world data can change over time, which is known as concept drift.  Of course, if you re-label any data the model will not be updated until the next training event. 

## Decision Performance Analytics

On the Classifier Details page, once Training has occurred, you'll see the Last Trained date updated, current accuracy, and other metrics.  Note the graphs on the bottom of the page which indicate Training Loss Trace and Training Accuracy Trace.  

The Loss Trace visualizes the progress of the model's learning over the course of training the model.  A loss function quantifies the difference between the model's predictions and the "truth" as told by data labeling.  Loss will be charted on the y-axis and the x-axis represents time.  A desirable shape is up and to the right.

The bottom graph is the Training Accuracy Trace.  This plots how the accuracy of a model on the training data changes over the training process.  This is your overall indication of the ability of your Decision Site to correctly classify, or make predictions.  Again you'll want to see this steadily improving with more data (over time) as represented on the x-axis.

To inspect the Decision raw data, click on Decisions.  





