The following is a collection of Benchmark Tests

## v2.2.0-alphaX

Created benchmark tests for the state machine to showcase iterations of it executing.

* Executes both sync and async
* Transition Cycles: 1, 100, 1_000, 10_000
  * `State1 -> State2 -> State3 -> [State1 -> ...]`
* Sample alternate configuration

```
Legends:
  CyclesBeforeExit : Value of the 'CyclesBeforeExit' parameter
  Mean             : Arithmetic mean of all measurements
  Error            : Half of 99.9% confidence interval
  StdDev           : Standard deviation of all measurements
  Median           : Value separating the higher half of all measurements (50th percentile)
  Gen0             : GC Generation 0 collects per 1000 operations
  Allocated        : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)
  1 ns             : 1 Nanosecond (0.000000001 sec)
```

### v2.2.0-alpha2

Date: 2026-01-04

```
| Method                   | CyclesBeforeExit | Mean     | Error    | StdDev   | Median   | Gen0   | Allocated |
|------------------------- |----------------- |---------:|---------:|---------:|---------:|-------:|----------:|
| BasicStatesRunsAsync     | 1                | 705.4 ns | 14.01 ns | 31.35 ns | 688.2 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsSync      | 1                | 745.1 ns | 28.91 ns | 84.77 ns | 703.4 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsAsync     | 100              | 709.6 ns | 10.32 ns |  9.65 ns | 705.2 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsSync      | 100              | 686.1 ns | 13.56 ns | 16.66 ns | 682.8 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsAsync     | 1000             | 688.5 ns |  6.22 ns |  5.20 ns | 690.7 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsSync      | 1000             | 667.7 ns |  6.12 ns |  5.73 ns | 668.3 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsAsync     | 10000            | 694.7 ns |  3.33 ns |  2.78 ns | 694.3 ns | 0.1965 |   3.62 KB |
| BasicStatesRunsSync      | 10000            | 701.7 ns | 14.05 ns | 26.04 ns | 699.2 ns | 0.1965 |   3.62 KB |
```

###  v2.2.0-alpha1

Date: 2026-01-03

```
| Method                   | CyclesBeforeExit | Mean     | Error    | StdDev   | Gen0   | Allocated |
|------------------------- |----------------- |---------:|---------:|---------:|-------:|----------:|
| BasicStatesRunsAsync     | 1                | 999.9 ns | 19.26 ns | 18.91 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsSync      | 1                | 977.8 ns | 19.57 ns | 47.25 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsAsync     | 100              | 738.8 ns | 14.81 ns | 32.20 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsSync      | 100              | 691.0 ns | 11.56 ns | 10.81 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsAsync     | 1000             | 702.0 ns |  7.57 ns |  6.71 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsSync      | 1000             | 664.2 ns |  6.05 ns |  5.66 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsAsync     | 10000            | 713.4 ns | 14.23 ns | 18.50 ns | 0.1926 |   3.55 KB |
| BasicStatesRunsSync      | 10000            | 718.9 ns | 13.45 ns | 26.24 ns | 0.1926 |   3.55 KB |
```

## Benchmark Classes

### Tests

```cs
  [GlobalSetup]
  public void BasicStateGlobalSetup()
  {
    _machine = new StateMachine<BasicStateId>(null, null, isContextPersistent: true);
    _machine.RegisterState<BasicState1>(BasicStateId.State1, BasicStateId.State2);
    _machine.RegisterState<BasicState2>(BasicStateId.State2, BasicStateId.State3);
    _machine.RegisterState<BasicState3>(BasicStateId.State3, onSuccess: null, onError: BasicStateId.State1);
  }

  [Benchmark]
  public async Task BasicStatesRunsAsync()
  {
    var maxCounter = CyclesBeforeExit;
    PropertyBag parameters = new() { { ParameterType.MaxCounter, maxCounter }, { ParameterType.Counter, 0 } };
    await _machine.RunAsync(BasicStateId.State1, parameters);
  }
```

### State Classes

```cs
public class BasicState1 : StateBase<BasicState1, BasicStateId>;

public class BasicState2 : StateBase<BasicState2, BasicStateId>;

public class BasicState3 : StateBase<BasicState3, BasicStateId>
{
  public override Task OnEnter(Context<BasicStateId> context)
  {
    var max = context.ParameterAsInt(ParameterType.MaxCounter);
    var cnt = context.ParameterAsInt(ParameterType.Counter);
    cnt++;
    context.Parameters.SafeAdd(ParameterType.Counter, cnt);

    if (cnt > max)
      context.NextState(Result.Success);
    else
      context.NextState(Result.Error);

    return Task.CompletedTask;
  }
}
```
