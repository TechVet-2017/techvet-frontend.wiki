# Design Patterns

## Factory Method

#### Problem:
#### Solution Found:
#### Modeling:
#### GRASP Patterns:
#### Implementation:

## Singleton

#### Problem: 

The problem consists of the fact that current integration of the Data Access Object class causes multiple instances of connection to the database.
#### Solution Found:
Apply the singleton pattern in Data Access Object class. Because encourages use a global shared instance which prevents an object and resources used by this object from being deallocated.

#### Modeling:

![Singleton](http://i.imgur.com/KjHm1Ha.png)

#### GRASP Patterns:

**Indirection** : the Data Access Object (or DAO) implemented in the TechVet application assigns the responsibility of mediation between the service classes and the database to an intermediate object (that is the data access object itself).  

## Decorator

#### Problem:
#### Solution Found:
#### Modeling:
#### GRASP Patterns:
#### Implementation:

## State

#### Problem:
#### Solution Found:
#### Modeling:
#### GRASP Patterns:
#### Implementation:

## Template Method


