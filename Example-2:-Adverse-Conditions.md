This web page presents details specific to running tests in adverse conditions. A general explanation of the screens is given on [Example 1: Ordinary Execution](https://github.com/cs-au-dk/thor/wiki/Example-1:-Ordinary-Execution).

To run a test in adverse conditions using the _basic algorithm_, select the algorithm ```Yes, all events in same```, and one or more event types. This will trigger each of the selected event types at every injection site that is reached.

Note: some event types are _experimental_. For testing the life-cycle, use ```Pause-Resume```, ```Pause-Stop-Restart```, or ```Pause-Stop-Destroy-Create```.

[![](http://brics.dk/thor/files/screenshots/thor-adverse.png)](http://brics.dk/thor/files/screenshots/thor-adverse.png)

The image below shows the result of executing the test ```testCalculatorPlus``` in adverse conditions (specifically, the ```Pause-Stop-Destroy-Create``` event, which is often triggered during device orientations).

Contrary to in ordinary test executions (see [Example 1: Ordinary Execution](https://github.com/cs-au-dk/thor/wiki/Example-1%3A-Ordinary-Execution)), the test fails.

[![](http://brics.dk/thor/files/screenshots/thor-adverse-suite-output.png)](http://brics.dk/thor/files/screenshots/thor-adverse-suite-output.png)

By clicking on the test in the aggregation overview report (above), an individual test report incl. the specific failure is shown.

In this case, an assertion checking that ```2+2=4``` failed, because the ```Pause-Stop-Destroy-Create``` event caused the calculator display to be reset (as can be seen from the [snapshot](https://github.com/cs-au-dk/thor/wiki/Example-2:-Adverse-Conditions#snapshots-experimental)).

[![](http://brics.dk/thor/files/screenshots/thor-adverse-test-output.png)](http://brics.dk/thor/files/screenshots/thor-adverse-test-output.png)

## Other Algorithms for Adverse Conditions

## Redundancy Reduction

## Snapshots (Experimental)

[![](http://brics.dk/thor/files/screenshots/thor-adverse-graph.png)](http://brics.dk/thor/files/screenshots/thor-adverse-graph.png)