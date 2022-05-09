# Overview
This document gives an overview of the data structure of the application.

# Units
There will be the following unit types 
- Temporal
- Weight

A unit will be a row in a table with the following structure
- Name
- Unit Type
- Abbreviation

# Workout
The workout record will have the following structure:
- Name
- Units (Reference)
- Creator Name (SYSTEM will denote a premade workout record)

# Workout Entry
A Workout entry will represent an instance of a workout taking place on a specific day

The Workout Entry will have the following structure:
- Workout Performed (Reference)
- Date Performed
- Work Achieved (a long value)
- User whose entry this belongs to
