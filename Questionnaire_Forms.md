# Questionnaire Forms

MobSOS Surveys allows users to author their own questionnaire forms. At the current stage, authoring questionnaire forms boils down to editing an XML file in an external text editor. At later stages, MobSOS Surveys should receive an own Web frontend for authoring questionnaire forms. In this document, we explain how to write own questionnaire forms, and rest assured: it's not that complicated at all, once you understand the simple XML format.

## Questionnaire Form Structure

A questionnaire form in MobSOS Surveys is basically a sequence of _pages_.

Each page contains exactly one piece of information/item. Thereby, we take into account that questionnaire forms should be rendered on mobile devices with limited screen space. This limitation should already be considered during questionnaire form design.

The following example could serve as a template for a questionnaire form. It contains one information page with general instructions. In the following, you as a questionnaire form author would now add more pages with actual items. All different possible page types are explained in detail in the following section. 

You might recognize the special strings `{USER.NAME}` and `{SURVEY.RESOURCE}`. These are part of MobSOS Surveys' special adaptation feature, which is described at the end of this tutorial.

``` xml
<?xml version="1.0" encoding="utf-8" ?>

<qu:Questionnaire 
  xmlns="http://dbis.rwth-aachen.de/mobsos/questionnaire.xsd"
  xmlns:qu="http://dbis.rwth-aachen.de/mobsos/questionnaire.xsd" 
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <qu:Page name="Instructions" xsi:type="qu:InformationPageType">
    <qu:Instructions>
      Dear {USER.NAME}! Please complete the following questionnaire on 
      the quality of {SURVEY.RESOURCE}. Completion takes about 5 minutes.
    </qu:Instructions>
  </qu:Page>

  <!-- more pages -->
	
</qu:Questionnaire>
```

## Question Pages

In this section, we provide detailed instructions on how to author individual pages for your questionnaire.

MobSOS Surveys supports the following page types:

* _Information Page_: a page simply showing information (e.g. introduction).
* _Free Text Question Page_: a page featuring an open item (e.g. comments)
* _Ordinal Scale Question Page_: a page featuring an ordinal scale item (e.g. 1 (low) - 5 (high)).
* _Dichotomous Question Page_: a page featuring a dichotomous scale item (e.g. yes/no)

### Information Pages

An information page is given by an element `qu:Page` with type `qu:InformationPageType`. It has one attribute `name` and one element `qu:Instructions` containing instructional text. Information pages can be placed at any point in a questionnaire. You might consider using this type of page to further structure your questionnaire form and divide it in blocks.

```xml
<qu:Page xsi:type="qu:InformationPageType"
         name="Instructions - Usability">
  <qu:Instructions>
    The following block of items is about the usability of ...
  </qu:Instructions>
</qu:Page>
```

### Free Text Question Pages

A free text question page is given by an element `qu:Page` with type `qu:FreeTextQuestionPageType`, a `name` attribute and a `qu:Instructions` element. Since this page type contains an item to be responded to, it features an additional _question identifier_ attribute `qid`, which must be unique among all other pages of your questionnaire. Furthermore, an optional attribute `required` allows you to specify if a response is _mandatory_ or _optional_. If not specified, a response is assumed to be optional.

```xml
<qu:Page xsi:type="qu:FreeTextQuestionPageType"
         name="Your Comments" 
         qid="MQ.1" 
         required="true">

  <qu:Instructions>
    Please give us your comments.
  </qu:Instructions>

</qu:Page>
```

### Ordinal Scale Question Pages

An ordinal scale question page is given by an element `qu:Page` with type `qu:OrdinalScaleQuestionPageType`, a `name` attribute, a `qu:Instructions` element, a question identifier attribute `qid` unique among all other pages of your questionnaire, and an optional `required` attribute to specify if a response is _mandatory_ or _optional_. Additionally, you have to specify the following attributes:
* `minval`: minimal value at the lower scale end 
* `minlabel`: label for the minimal scale value
* `maxval`: maximal value at the higher scale end
* `maxlabel`: label for the maximal scale value

```xml
<qu:Page xsi:type="qu:OrdinalScaleQuestionPageType"
         name="Usability" 
         qid="SUS.3"
         minval="1" 
         maxval="5"
         minlabel="strongly disagree" 
         maxlabel="strongly agree"  
         required="true">
  <qu:Instructions>
    I thought the app was easy to use.
  </qu:Instructions>
</qu:Page>
```

### Dichotomous Scale Question Pages

Actually, this type of question page asks for one of two possible values, thus being a special case of the ordinal scale question page type. Thus, it only requires the `minlabel` and `maxlabel` attributes. Values are coded as `0` and `1` respectively.

```xml
<qu:Page xsi:type="qu:DichotomousQuestionPageType"
         name="Demographics - Technical Literacy" 
         qid="MQ.D.TL"
         minlabel="yes" 
         maxlabel="no"> 
  <qu:Instructions>Do you own a smartphone?</qu:Instructions>
</qu:Page>
```

## Syntax for Question Identifiers

The values for `qid` question identifier attributes only have one constraint: they must be unique within the same questionnaire. However, a certain practice has developed, which makes reading survey responses easier during analysis: 

* Use a short character sequence as prefix (e.g. _MQ_ for "My Questionnaire" or _SUS_ for "System Usability Scale"), followed by a `.` and some suffix identifying the particular items. 
* In the suffix, you can use numbers, or again short character sequences (e.g. _MQ.1_ for the first question item in "My Questionnaire". You can also use dots to sub-structure items belonging to the same concept. For example, you could use _MQ.US.1_ for the first item in a block of items on usability or even _MQ.US.LE.3_ for the third item in a block of questions on learnability, in turn being a sub-concept of usability.

However, complicated structures might be an indicator of bad questionnaire form design. Keep your questionnaire form simple and flat in structure to not overburden your end-users!

## Adaptation with Special Placeholders

In the initial example, you might have recognized the special strings `{USER.NAME}` and `{SURVEY.RESOURCE}`. These are part of MobSOS Surveys' adaptation feature to be described in this section.

Consider the case that you want to use the same questionnaire form in a couple of different surveys, e.g. on different mobile apps. What you could do is to author a questionnaire form for each app, create a new questionnaire in MobSOS Surveys for each app, and then create a new survey for each app using the respective questionnaire. However, it would be much easier to reuse the same questionnaire for multiple apps and surveys. Furthermore, you might want to adapt the questionnaire form to the user that completes it in the context of a survey. 

If you want to adapt your questionnaire to a given survey and user, MobSOS Surveys offers an _adaptation_ concept using special _placeholders_ you can author into your questionnaire. If a questionnaire form is administered to an end user in the context of a survey, MobSOS Surveys will automagically replace these placeholders by actual values. 

So let's elaborate the initial example a bit with more placeholders:
```
<qu:Page name="Instructions" xsi:type="qu:InformationPageType">
  <qu:Instructions>
    Dear {USER.NAME}! {SURVEY.ORGANIZATION} invites you to complete the following questionnaire on {SURVEY.RESOURCE}. Completion takes about 5 minutes. The survey ends at {SURVEY.END}, so be quick... ;)
    </qu:Instructions>
  </qu:Page>
```

The output in an administered instance of the survey might show the following instructions:

_"Dear Dominik! Learning Layers invites you to complete the following questionnaire on Ach So!. Completion takes about 5 minutes. The survey ends at 2014-12-14 15:30:00, so be quick... ;)"_

The following set of placeholders is currently implemented:

| Placeholder | Description |
| --- | --- | --- |
| `{USER.ID}` | ID of the user to whom the questionnaire form is administered (anonymous, if user is not authenticated). |
| `{USER.NAME}` | Name of the user to whom the questionnaire form is administered. (anonymous, if user is not authenticated) |
| `{USER.MAIL}` | Email address of the user to whom the questionnaire form is administered. (empty, if user is not authenticated)
| --- | --- | --- |
| `{SURVEY.NAME}` | Name of the survey in whose context the questionnaire form is administered. |
| `{SURVEY.DESCRIPTION}` | Description of the survey in whose context the questionnaire form is administered. |
| `{SURVEY.RESOURCE}` | The resource under consideration for the survey in whose context the questionnaire form is administered. |
| `{SURVEY.ORGANIZATION}` | Organization conducting the survey in whose context the questionnaire form is administered. |
| `{SURVEY.LOGO}` | URL to the logo of the organization conducting the survey in whose context the questionnaire form is administered. |
| `{SURVEY.START}` | Start time of the survey in whose context the questionnaire form is administered. |
| `{SURVEY.END}` | End time of the survey in whose context the questionnaire form is administered. |

More placeholders to follow. If you have any special needs, let me know.

### Full Questionnaire Form Examples

A set of questionnaire form examples, using all concepts described on this page are available [here](https://github.com/rwth-acis/mobsos-survey/tree/master/doc/xml/questionnaires). Take a look at them and adapt to your own needs.

### ...and that's all, folks!

