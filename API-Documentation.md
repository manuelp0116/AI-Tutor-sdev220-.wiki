# API Documentation

Welcome to the API documentation for Brain Spark. This page will provide you with detailed information about the functions and classes used in the project, helping you to understand the inner workings of Brain Spark and enabling you to contribute to the project effectively.

---

## `retryConnection` Decorator

The `retryConnection` decorator is used to handle retries for functions that may encounter API connection errors. It takes one parameter:

- `max_retries`: The maximum number of retries allowed before giving up and raising an error.

Example usage:

```python
@retryConnection(max_retries=5)
def some_api_call():
    ...
```

## `ModelBase` Class

The `ModelBase` class is the base class for creating different AI models within Brain Spark. It provides a set of common methods and attributes for managing chat history, storing messages, and interacting with the AI.

### ```python 
__init__(self, prompt, systemPrompt)
```

The constructor for the `ModelBase` class takes two parameters:

- `prompt`: The initial prompt for the AI to start with.
- `systemPrompt`: The system prompt that sets the behavior of the AI.

### `complete(self, temperature=0.8, top_p=1, stream=True)`

This method sends a request to the AI to generate a response based on the given `prompt` and `systemPrompt`. It takes three optional parameters:

- `temperature`: Controls the randomness of the AI's output (default is 0.8).
- `top_p`: Controls the AI's output via nucleus sampling (default is 1).
- `stream`: A boolean value indicating whether the output should be streamed as a generator (default is True).

Returns a generator object containing chunks of the AI's output.

### `logCompletion(self, messages)`

This method takes a list of messages, constructs a message dictionary, and stores it into the chat history. It takes one parameter:

- `messages`: A list of messages to be evaluated.

### `store(self, message: dict[str, str])`

This method stores a message dictionary into the chat history. It takes one parameter:

- `message`: A dictionary containing the message to be added.

### `store(self, message: str, *, role="user")`

This method constructs a message dictionary and stores it into the chat history. It takes one required parameter and one optional parameter:

- `message`: The message to be added.
- `role`: The role of the message ("user" or "assistant", default is "user").

### `storeAt(self, index, message: dict[str, str])`

This method stores a message dictionary into the chat history at a specific index. It takes two parameters:

- `index`: The index at which the message should be added.
- `message`: A dictionary containing the message to be added.

### `storeAt(self, index, message: str, role="user")`

This method constructs a message dictionary and stores it into the chat history at a specific index. It takes two required parameters and one optional parameter:

- `index`: The index at which the message should be added.
- `message`: The message to be added.
- `role`: The role of the message ("user" or "assistant", default is "user").

### `delete(self, index)`

This method deletes a specific message from the chat history by finding its index. It takes one parameter:

- `index`: The index of the message to delete from the chat history.

### `setSystem(self, systemPrompt)`

This method sets the system prompt for the AI. It takes one parameter:

- `systemPrompt`: The new system prompt.

### `setPrompt(self, prompt)`

This method sets the prompt for the AI. It takes one parameter:

- `prompt`: The new prompt.

## `TutorGPT` Class

The `TutorGPT` class is a subclass of `ModelBase` and provides additional methods for managing subjects, grade levels, and modes for the AI tutor.

### `__init__(self, subject, gradeLevel, mode="learn")`

The constructor for the `TutorGPT` class takes three parameters:

- `subject`: The subject for the AI tutor to focus on.
- `gradeLevel`: The grade level for the AI tutor to target.
- `mode`: The mode of operation for the AI tutor (default is "learn").

### `addTopic(self, topic)`

This method sets the topic for the AI tutor in learn and quiz modes. It takes one parameter:

- `topic`: The topic of discussion.

### `addExcerpt(self, excerpt)`

This method sets an excerpt of text for the AI tutor to expand on, providing more context. It takes one parameter:

- `excerpt`: The excerpt of text for the AI to expand upon.

### `setMode(self, mode)`

This method sets the mode of operation for the AI tutor. It takes one parameter:

- `mode`: The new mode of operation.

### `setSubject(self, subject)`

This method sets the subject for the AI tutor. It takes one parameter:

- `subject`: The new subject.

### `setGradeLevel(self, gradeLevel)`

This method sets the grade level for the AI tutor. It takes one parameter:

- `gradeLevel`: The new grade level.

### `setQuizConfiguration(self, configuration)`

This method sets the quiz configuration settings for the AI tutor. It takes one parameter:

- `configuration`: The new quiz configuration settings.

---

That's it for the API documentation! We hope this information helps you better understand the inner workings of Brain Spark and enables you to contribute effectively to the project. If you're interested in contributing, head over to the [Contributing](https://github.com/manuelp0116/AI-Tutor-sdev220-/wiki/contributing) page for more information.