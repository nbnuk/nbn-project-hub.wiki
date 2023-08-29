# Tutorial: A Generic "fetcher" Function 

(See /src/lib/fetcher.ts)


When working with APIs in a React application, it is common to have components that fetch data from an API and then display that data. Often, the code for fetching data and handling errors is similar across different components. This leads to code duplication and makes the application harder to maintain.

To solve this problem, we can create a generic fetcher function that can be reused across different components. This function will handle fetching the data, validating the response, and handling errors.

## Step 1: Creating a Non-generic Fetcher Function
Let's start by creating a simple non-generic fetcher function. This function will fetch data from a specific API endpoint, validate the response using a Zod schema, and handle errors.

```
import { z } from 'zod';

// Define a Zod schema for the API response
const todoSchema = z.object({
    id: z.string(),
    done: z.boolean(),
    text: z.string().min(1),
    important: z.boolean().optional(),
    createdAt: z.string(),
    updatedAt: z.string(),
});

async function fetchTodos() {
    const response = await fetch("/api/todos");
    const json = await response.json();

    const parsed = todoSchema.safeParse(json);
    if (parsed.success) {
        return parsed.data;
    }

    // Handle errors
    console.error(parsed.error)
    return [];
}
```

In this example, the fetchTodos function fetches todo items from the "/api/todos" endpoint and validates the response using the todoSchema. If the response is valid, it returns the data. Otherwise, it logs the error and returns an empty array.

## Step 2: Creating a Generic Fetcher Function
Now that we have a basic fetcher function, let's make it generic so it can be reused across different components.

```
import { z, ZodSchema } from 'zod';

async function fetcher<T>(url: string, schema: ZodSchema<T>): Promise<T> {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error('Network response was not ok');
  }

  const json = await response.json();

  const parsed = schema.safeParse(json);

  if (parsed.success) {
    return parsed.data;
  }

  console.error(parsed.error);
  throw new Error('Data validation error');
}
```

In this example, the fetcher function takes a URL and a Zod schema as parameters and returns a Promise with the data of type T. The fetcher function fetches data from the specified URL, validates the response using the provided schema, and handles errors.

## Step 3: Using the Generic Fetcher Function
Now that we have created a generic fetcher function, let's see how we can use it in a React component.

```
import React from 'react';
import useSWR from 'swr';
import { z } from 'zod';

const todoSchema = z.object({
    id: z.string(),
    done: z.boolean(),
    text: z.string().min(1),
    important: z.boolean().optional(),
    createdAt: z.string(),
    updatedAt: z.string(),
});

const TodoList: React.FC = () => {
    const todoFetcher = url => fetcher(url, todoSchema);
    const { data, error, isValidating } = useSWR("/api/todos", todoFetcher);

    if (isValidating) {
        return <div>Loading...</div>;
    }

    if (error) {
        return <div>Error: {error.message}</div>;
    }

    return (
        <ul>
            {data.map(todo => (
                <li key={todo.id}>{todo.text}</li>
            ))}
        </ul>
    );
};

export default TodoList;
```

The useSWR hook expects a fetcher function that only takes a URL and returns a Promise with the data, but our fetcher function also requires a Zod schema. Therefore we need to create a fetcher function specific to our use case, for example, a todoFetcher, and pass that to useSWR like this:

```
const occurrenceFetcher = url => fetcher(url, OccurrenceSearchResult);

const { data, error, isValidating } = useSWR(occurrenceSearchApiUrl, occurrenceFetcher);
```
