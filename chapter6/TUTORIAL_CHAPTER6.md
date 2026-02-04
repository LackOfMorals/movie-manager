# Chapter 6: Manage Relationships

The real power of a graph database lies in relationships. In this chapter, we will look at how to connect movies with actors and directors, and manage these relationships dynamically.

> It is assumed that you have a local copy of this repository.  If you have not, then clone it now
> - ```git clone https://github.com/LackOfMorals/movie-manager.git```
> 
> And then move into this chapter
> - ```cd movie-manager/chapter6```

## Neo4j Graph Relationships In GraphQL

In Neo4j, relationships connect nodes and have:
- A **type** (e.g., ACTED_IN, DIRECTED)
- A **direction** (from one node to another)
- Optional **properties** (e.g., roles: ["Neo"])

To use these with Neo4j GraphQL, we write them in our Type Definition file using `@relationship` and `direction` to show if the relationship is outbound or inbound. A relationship can also have properties. 

Looking at our the definition for a Movie, we see several relationships that represent people who are actors, directors, reviewers, produceers, and writers . 

Lets look at one of these for actors who were in a Movie:

```graphql
    peopleActedIn: [Person!]! @relationship(type: "ACTED_IN", direction: IN, properties: "ActedInProperties")
```

- The relationship will be referred to using `peopleActedIn` 
- There are one or more connections to Person. As there is !, this is an optional relationship
- It has the type ACTED_IN which matches what you will find in Neo4j Graph Database
- The relationship is incoming i.e from a person to the movie
- The relationship has a properties, as defined in ActedInProperties

Looking further in the Type Definitions, we can see ActedInProperties is defined as

```graphql
type ActedInProperties @relationshipProperties {
    roles: [String!]!
}
```
This relationship contains a `role` properties that can have one or more values.  Again the use of ! makes this optional. 

More information on relationships is available in the [documentation](https://neo4j.com/docs/graphql/current/types/relationships/)

## Managing Relationships

In GraphQL, we mostly manage relationships between existing nodes using `connect` and `disconnect` operations.  For scenarios where the nodes do not yet exist, are being updated or deleted,  `create`, `update` and `delete` operations are available.  For information on those, see [Mutations](https://neo4j.com/docs/graphql/current/mutations/) in the documentation. 

For now, with our web application, we will look at `connect` and `disconnect`. 

The `connect` operation creates a relationship:
- Finds the specified nodes (movie and person)
- Creates a relationship between them
- Doesn't fail if the relationship already exists

The `disconnect` operation removes a relationship:
- Finds the specified nodes
- Removes the relationship between them
- Leaves both nodes in the database


### Connect 
```graphql
# Connect an actor to a movie
mutation AssignActor($movieTitle: String!, $actorName: String!) {
  updateMovies(
    where: { title: { eq: $movieTitle } }
    update: {
      peopleActedIn: {
        connect: {
          edge: { roles: "actor" }
          where: { node: { name: { eq: $actorName } } }
        }
      }
    }
  ) {
    movies {
      title
      peopleActedIn {
        name
      }
    }
  }
}
```

- **Filter** for a particular movie `where: { title: { eq: $movieTitle } }`
- We link a movie with an actor by updating **peopleActedIn**  using `where: { node: { name: { eq: $actorName } } }`
- Like any other **mutation**, we always return fields; the movie and the name of the actor


### Disconnect

The GraphQL statement to remove an actor from a movie is very similar to that used to assign them.  This time we use **disconnect**

```graphql
mutation RemoveActor($movieTitle: String!, $actorName: String!) {
  updateMovies(
    where: { title: { eq: $movieTitle } }
    update: {
      peopleActedIn: {
        disconnect: {
          where: { node: { name: { eq: $actorName } } }
        }
      }
    }
  ) {
    movies {
      title
      peopleActedIn {
        name
      }
    }
  }
}
```

- **Filter** for a particular movie `where: { title: { eq: $movieTitle } }`
- We locate the  **peopleActedIn** relationship to remove using `where: { node: { name: { eq: $actorName } } }`
- **disconnect** removes the relationship to the actor
- Like any other **mutation**, we always return fields; the movie with any remaining actors



## Relationship Mutations

In `src/graphql/operations.ts` there are four mutations to allow for the addition and removal of actors and directors 

- ASSIGN_ACTOR
- ASSIGN_DIRECTOR
- REMOVE_ACTOR
- REMOVE_DIRECTOR

## Relationship Manager Component

`src/components/RelationshipManager.tsx` is our component for managing relationships with use of a common pattern for managing GraphQL mutations alongside queries in a React application.

### Four mutations for relationship operations
```javascript
import { 
  ASSIGN_ACTOR, 
  REMOVE_ACTOR, 
  ASSIGN_DIRECTOR, 
  REMOVE_DIRECTOR,
  GET_PEOPLE 
} from '../graphql/operations';
```

Each relationship type (actor, director) needs separate add/remove mutations. This is typical for graph databases where relationships are first-class citizens.

### Fetching available people
```javascript
const { data: peopleData, isLoading: peopleLoading } = useQuery({
  queryKey: ['people'],
  queryFn: async () =>
    graphqlClient.request<GetPeopleResponse>(GET_PEOPLE, { limit: 200 })
});
```

> ***`limit`*** We discussed this previously when using pagination. `limit` is being used in this case to cap the number of people being returned and not overwhelm the dropdown.  This UX could be improved to handle cases with more than 200 results. 

A query populates the dropdown with people who can be assigned. This runs independently of the mutations.

### Async Mutations 

The UX provides for modifying a movies actors or directors.  Rather than have the UI freeze whilst any changes are made to the graph in Neo4j, we use async functions.  These allow for these requests to take place in the background without blocking the UI.  This is a common React pattern when working with external services like databases, APIs etc.. as these take time to complete and you don't want to block the UI whilst waiting for them to complete. 

Here's the two mutations that are used asynchronously to add an actor or director. 
```javascript
const assignActorMutation = useMutation({
  mutationFn: async (variables: { movieTitle: string; actorName: string }) =>
    graphqlClient.request(ASSIGN_ACTOR, variables),
  // ...
});

const assignDirectorMutation = useMutation({
  mutationFn: async (variables: { movieTitle: string; directorName: string }) =>
    graphqlClient.request(ASSIGN_DIRECTOR, variables),
  // ...
});
```

Each mutation has slightly different variable shapes — actors use actorName, directors use directorName. This matches how the underlying GraphQL mutations are defined (connecting to different relationship types in the schema).


### Conditional mutation dispatch

```javascript
const handleAssign = () => {
  if (relationType === 'actor') {
    assignActorMutation.mutate({
      movieTitle: movie.title,
      actorName: selectedPerson
    });
  } else {
    assignDirectorMutation.mutate({
      movieTitle: movie.title,
      directorName: selectedPerson
    });
  }
};
```

The UI uses a single "Add" button, but dispatches to different GraphQL mutations based on the selected relationship type.

### Same pattern for removals

```javascript
const handleRemove = (personName: string, type: 'actor' | 'director') => {
  if (type === 'actor') {
    removeActorMutation.mutate({
      movieTitle: movie.title,
      actorName: personName
    });
  } else {
    removeDirectorMutation.mutate({
      movieTitle: movie.title,
      directorName: personName
    });
  }
};
```

### Cache invalidation triggers list refresh
```javascript
onSuccess: () => {
  queryClient.invalidateQueries({ queryKey: ['movies'] });
  onComplete();
}
```

All four mutations invalidate the ['movies'] query on success. This ensures the movie list (which includes peopleActedIn and peopleDirected data) refetches with the updated relationships.

### Client-side duplicate prevention
```javascript
if (relationType === 'actor' && movie.peopleActedIn?.some(a => a.name === selectedPerson)) {
  alert('This person is already an actor in this movie');
  return;
}
```
This checks existing relationship data (from the original GraphQL query) before firing the mutation — avoiding unnecessary API calls for relationships that already exist.


## Test Relationship Management

Try managing relationships:

1. Click "Manage Cast" on any movie
2. View current actors and directors
3. Select a role type (actor or director)
4. Choose a person from the dropdown
5. Click "Add actor" or "Add director"
6. Try removing people from the movie
7. Click "Done" and see the updated movie card


## What You've Learned

✅ Managing relationships in a graph database  
✅ Using GraphQL `connect` and `disconnect` operations  
✅ Building complex UI for relationship management  
✅ Preventing duplicate relationships  
✅ Working with nested mutations  

## Extra

Enhance relationship management:

1. Add relationship properties (e.g., roles for actors)
2. Create a dedicated "People" view to manage all people

**Next**: [Chapter 7: Search and Filter](../chapter7/TUTORIAL_CHAPTER7.md)


---

