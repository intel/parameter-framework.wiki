
A memory profiling of the parameter-framework has been performed using Valgrind's Massif tool while running the [Getting started](https://github.com/01org/parameter-framework/wiki/GettingStarted) tutorial.
Here its visualization using [Massif Visualizer](https://projects.kde.org/projects/extragear/sdk/massif-visualizer):

![Massif visualization of the memory allocated by parameter-framework](https://github.com/01org/parameter-framework-samples/blob/master/core-tutorial/GettingStartedMassif.png)

Obtained using:
```bash
valgrind --tool=massif --time-unit=ms --detailed-freq=1 --depth=100 \
test-platform ~/pfw_example/ParameterFrameworkConfiguration.xml & \
sleep 0.4; sh run_tuto.sh 
```
`run_tuto.sh` contains:
```bash
remote-process localhost 5001 createExclusiveSelectionCriterionFromStateList Mood mad sad glad
sleep 0.1
remote-process localhost 5001 start
sleep 0.1
remote-process localhost 5000 listCriteria
sleep 0.1
remote-process localhost 5000 dumpDomains
sleep 0.1
remote-process localhost 5001 setCriterionState Mood glad
sleep 0.1
remote-process localhost 5001 applyConfigurations
sleep 0.2
remote-process localhost 5001 exit
```


