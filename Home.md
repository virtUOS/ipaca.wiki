# Database Structure

## User data

Users will be derived from the Django user clas and extend it like described here: https://docs.djangoproject.com/en/4.0/topics/auth/customizing/#extending-the-existing-user-model

## Competences

A (hierarchical?) set of competences.

## Tasks

A task is a concrete task that has:
- A list of competences covered
- A headline
- A task type
- Depending on the task type:
-- Text with/without gaps
-- Questions and Answers, ...

## UserModel

Estimations of levels for each user and each competence.

