# Parameter-framework wiki
Welcome to the <span style="color:red;">parameter-framework</span> wiki!

## Tutorials
* [Getting started](https://github.com/01org/parameter-framework/wiki/GettingStarted)
* [Modifying the example](https://github.com/01org/parameter-framework/wiki/ModifyingTheExample)
* [Use Alsa & Tinyalsa plugins to parameterize HW-Codec](https://github.com/01org/parameter-framework-plugins-alsa/wiki#tutorials)
* [Sample files for tutorials](https://github.com/01org/parameter-framework-samples)

## Plugin projects
* [Alsa & Tinyalsa](https://github.com/01org/parameter-framework-plugins-alsa)
* [Filesystem](https://github.com/01org/parameter-framework-plugins-filesystem)

## Profiling
A memory profiling of the parameter-framework has been performed using Valgrind's Massif tool while running the [Getting started](https://github.com/01org/parameter-framework/wiki/GettingStarted) tutorial.
Here is the corresponding visualization:

![Massif visualization of the memory allocated by parameter-framework](https://github.com/01org/parameter-framework-samples/blob/master/core-tutorial/GettingStartedMassif.png)

Obtained using:
```bash
 valgrind --tool=massif --time-unit=ms --detailed-freq=1 --depth=100 \
test-platform ~/pfw_example ParameterFrameworkConfiguration.xml & \
sleep 0.4; sh ../../pfw_example/run_tuto.sh 
```
run_tuto.sh contains:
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


