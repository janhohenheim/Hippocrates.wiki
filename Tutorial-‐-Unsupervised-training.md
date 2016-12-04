# IBody
You have to implement a few methods when subclassing IBody.
```cpp
// Return the number of inputs the network should have.
GetInputCount() -> std::size_t
```
```cpp
// Return the number of outputs the network should have.
GetOutputCount() -> std::size_t
```
```cpp
// Return the target fitness you want to reach.
GetMaximumFitness() -> Type::fitness_t 
```
```cpp
// Return the current fitness of your model
GetFitness() -> Type::fitness_t
```
```cpp
// Return a vector of floats representing the inputs.
// Gets called each time the `Update` method gets called.
ProvideNetworkWithInputs() -> Type::neuron_values_t
```
```cpp
// Evaluate the outputs of the network and update your fitness.
Update(Type::neuron_values_t& networkOutputs) -> void
```
```cpp
// Return false if you need more iterations in this generation (I.e. should the Update method get called once more)
HasFinishedTask() -> bool
```
```cpp
// Reset your fitness and other things you might have stored for the current training iteration.
Reset() -> void
```
