# Why labelling

Labels are important to communicate to others what the issue is about. You may think that the description is sufficient, but would you want to have read all descriptions to be able to quickly determine what issues are about the client, the controller, the segment store, etc.? Of course not, it is much more convenient and efficient to simply filter according to a label.

The labels are also critical from a project management perspective. We need them to understand how many bugs are being reported, how many being resolved, which component is generating more issues, etc. We can produce all these indicators by using labels.

This page describes the scheme we are using and it is meant to serve as a guide that contributors should follow to label issues correctly.

# Two-level hierarchy

We currently use a hierarchy of two levels and the idea is that, for an issue, we select at least one option from each first-level category. The categories are:

* Area
* Kind
* Priority
* Status
* Version

Let's elaborate on each one of these categories.

## Functional area

The area is the component or aspect of the project that the issue is about. For example, if the issue is about the client, then the label `area/client` is appropriate. If it is about the controller, then `area/controller`. In some cases, multiple labels apply. For example, if the issue is reporting a bug in the controller, then both `area/controller` and `area/testing` apply. Mark all `area` labels that apply.

## Kind of issue

An issue might be reporting a bug or describing a new feature, and we need to label it accordingly. For this category, there should be really a single choice.

The current options are:

| **Kind **        | **Description**                                                                                                              |
|------------------|------------------------------------------------------------------------------------------------------------------------------|
| kind/bug         | Bugs are bugs. The cause may or may not be known at triage time so debugging should be accounted for in the time estimate. |
| kind/enhancement | Enhancements are not bugs or new features but can improve the usability or performance of a project component. |
| kind/feature     | Functionality or other elements that the project does not currently support. Features are new and shiny.                     |
| kind/question    | Contains a user or contributor question requiring a response. |
| kind/PDP         | An issue to discuss a design proposal. It must be accompanied by a PDP wiki page. |
| kind/notanissue  | We have decided that this is not an issue we can or want to address.                                                             |

## Priority

The priority has 

## Status

## Version

By default, an issue is to be addressed in the next upcoming feature release, unless it is a bug that affects release branches and we need a bug-fix release for  We are specifically reporting a bug on a release branch
* It is a bug that affects `master` as well as other release branches