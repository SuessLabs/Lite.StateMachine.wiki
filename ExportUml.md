The Lite.StateMachine offers the ability to export UML of your state machine into the Graphviz (DOT graph) format. This is useful for documentation, discovering bugs early on, your blog posts, and more.  The `ExportUml(..)` method features options to customize your graphs the way you see fit.

## Parameter Options

## Usage Examples

### Basic Export With Legend

```cs
var machine = new StateMachine<StateId>()
  .RegisterState<BasicState1>(StateId.State1, BasicStateId.State2)
  .RegisterState<BasicState2>(StateId.State2, BasicStateId.State3)
  .RegisterState<BasicState3>(StateId.State3);

var dot = machine.ExportUml(includeLegend: true, graphName: "Basic State Machine");
System.IO.File.WriteAllText("machine.dot", dot);
```

### Setting a Top-Level Initial State

```cs
string dot = sm.ExportUml([StateId.State1], includeLegend: true);
```

### Override Transition Colors

```cs
// Override transition colors & keep parent→initial edge (green)
var customColors = new Dictionary<Result, string>
{
  [Result.Ok]      = "#1E90FF", // DodgerBlue
  [Result.Error]   = "gold",
  [Result.Failure] = "#FF3B30"
};

string dot = machine.ExportUml(
  initialTopLevelStates: [StateId.State1],
  includeLegend: true,
  transitionColors: customColors,
  parentToChildColor: "green3");
```

## Rendering DOT → SVG or PNG with Graphviz

```cs
using System.Diagnostics;

// Build DOT
string dot = sm.ExportUml([StateId.State1], includeLegend: true);

// Render to SVG
var psi = new ProcessStartInfo
{
  FileName = "dot",
  Arguments = "-Tsvg -o machine.svg",
  RedirectStandardInput = true,
  RedirectStandardError = true,
  UseShellExecute = false,
  CreateNoWindow = true
};

using var proc = Process.Start(psi)!;
proc.StandardInput.Write(dot);
proc.StandardInput.Close();
string err = proc.StandardError.ReadToEnd();
proc.WaitForExit();

if (proc.ExitCode != 0)
  throw new InvalidOperationException($"Graphviz failed ({proc.ExitCode}): {err}");
// For PNG, change Arguments: "-Tpng -o machine.png"
```
