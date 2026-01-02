Creating states can be as easy or as complex as you intend it to be. Using Lite.StateMachine follows to _KISS principals_ so that you can quickly execute your operation(s) and move along, while offering flexibility in the framework for your unique projects.

Let's start with a basic state machine

## Overview

### Types of States

| Name | Type | Description |
|-|-|-|
| State     | `IState` | Basic state that can perform an operation or just move along. |
| Composite | `IState` | A "parent" state which contains sub-states. The states can be any of these 3 types of states. |
| Command   | `ICommand` | A state which sends a message and expects a response. The response arrives in the `OnMessage` method. If it is not received in time (_default 3 seconds_), it will trigger the `OnTimeout` method. |

### State `Result`

```cs
Result.Ok;
Result.Error;
Result.Failure;
```

###

## Basic State Machine

```cs
public enum StateId
{
  State1,
  State2,
  State3,
}

var machine = new StateMachine();
machine.RegisterState(StateId.State1, StateId.State2);
machine.RegisterState(StateId.State2, StateId.State3);
machine.RegisterState(StateId.State3);

await machine.RunAsync();
```

## Default Transition Timeouts

| Name | Description |
|-|-|
| `DefaultStateTimeoutMs` | Default value `Timeout.Infinite` |
| `DefaultCommandTimeoutMs` | Default 3000 ms (_3 sec_) |

## Context

The [Context]() is used for passing data from one state to the next.

Read more about how the [Context]() works in its own section.

## Event Aggregator

The [Event Aggregator]() is used by the **Command** states as a built-in mechanism for passing messages internally to the application.

Read more about the [Event Aggregator]() for how to use it and use-cases, p


