# General
One major goal of Cfn-Sphere is to offer a grouping layer for stacks. Basically this is what the [StackConfiguration file](https://github.com/cfn-sphere/cfn-sphere/wiki/StackConfig-Reference) does. Users can define multiple stacks with bound context in a single configuration file. Cfn-Sphere supports this by handling actions on these stacks in one sync transaction and allowing users to define [cross-references between stacks](https://github.com/cfn-sphere/cfn-sphere/wiki/StackConfig-Reference#cross-stack-referencing).

# Stack Dependency Model
![](https://github.com/cfn-sphere/cfn-sphere/wiki/images/stack-dependencies.png)