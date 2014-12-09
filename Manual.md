# MobSOS Surveys Manual

In this manual, we describe how to use MobSOS Surveys both from the perspective of a regular end-user using the browser-based frontend and a developer using the RESTful API of the service.

## Using MobSOS Surveys in the Browser

In this short tutorial, we'll walk you through all steps necessary to create a survey using MobSOS Surveys' browser frontend. For now, we assume that MobSOS Surveys is available under the URL <http://localhost:8080/mobsos-surveys> and configured to use a given OpenID Connect provider for authentication.

Let's start with a simple scenario. Consider you have created the mobile app "AchSo!" in the context of the _Learning Layers_ project, registered it as a client with OpenID Connect and now want to evaluate it. In particular, you want to ask your end users about the _usability_ of your app. For this purpose, you plan to employ an established questionnaire instrument like the _System Usability Scale (SUS)_. Since MobSOS Surveys already ships with a list of established questionnaire instruments, including SUS, we're ready to create a survey:

1. Open your browser and go to <http://localhost:8080/mobsos-surveys/surveys>.
2. Click the __Sign-in__ button in the navigation bar on top. You'll be directed to the login page of the configured OpenID Connect provider. 
  2.0 Create an account, if necessary.
  2.1 Enter your credentials and click _Ok_.
  2.2 Give your consent to let MobSOS Surveys access your user information and click _Ok_. 
  2.3 You'll now be redirected to MobSOS Surveys.
3. Back in MobSOS Surveys, click the button _+ Create Survey_. A form will open up.
4. Enter your survey details (cf. screenshot below; TODO: add screenshot).
  4.1 Select a language for your survey.
  4.2 Enter a name for your survey. This name must be unique among all other surveys in the system.
  4.3 Enter the name of the organization that conducts the survey.
  4.4 Enter a description for your survey.
  4.5 From the dropdown list of resources select _AchSo!_
  4.6 Set reasonable begin and end dates for your survey.
  4.7 From the dropdown list of available questionnaires select _System Usability Scale (SUS)_
  4.8 Click the _Create_ button to create your new survey.
5. __Done!__

On successful survey creation you'll be directed to the dedicated page of your new survey (cf. screenshot below; TODO: add screenshot). You can now send the URL of this page to your end-users, such that they have the option to _participate_ and check _responses_ after having submitted a response. You as the organizer of the survey can bookmark this page to check _responses_.

## Participating in a Survey

TODO: write tutorial

## Checking Survey Responses

TODO: write tutorial

### Creating a Questionnaire

## Using the MobSOS Surveys RESTful API

In this short tutorial we'll explain how to use the MobSOS Surveys RESTful API from other applications. Basically, every operation supported by the browser frontend is powered by the RESTful API. Thus, as a developer you can use MobSOS Surveys programatically within your own applications. Pretty neat, huh? 

Let's again consider a simple scenario. Assume you have developed an app called "AchSo!" and you want to have some very simple, yet effective feedback mechanism built into the app in the form of a _5-star rating_ and a _free-text comment_. Again, MobSOS Surveys ships with a _simple feedback questionnaire_ form for this purpose. However, you do not want to direct your end-users to an external browser, but instead collect the feedback directly within your app and then transmit it to MobSOS Surveys programatically using its RESTful API.
  
1. Create a new survey (see tutorial above) and select the _Simple Feedback Questionnaire_ from the list of available questionnaires.
2. Collect 5-star rating and comment data in your app.
3. Let your app send an HTTP request of the following form:
```
TODO: add HTTP request
```


 
