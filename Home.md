# Database Structure

## User data

Users will be derived from the Django user class and extend it like described here: https://docs.djangoproject.com/en/4.0/topics/auth/customizing/#extending-the-existing-user-model

## Competences

A (hierarchical?) set of competences. *some of them might not be easily sorted hierarchic, the CEFR levels can give a rough estimation, harder within one CEFR level*


## Tasks

A task is a concrete task that has:
- A list of competences covered
- A headline
- A task type
- Depending on the task type:
-- Text with/without gaps
-- Questions and Answers, ...
* *Solution*
* *Explanation*


## UserModel

Estimations of levels for each user and each competence.
List of all past task, and whether they were solved.


