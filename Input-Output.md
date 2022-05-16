# Input
UDrive input system tries to provide a simple interface for vastly different vehicle configurations.

No matter if you use the `ICEngine` or `EVEngine` your input code is just:

`Vehicle.WriteInputParameter(VehicleInputParameter.Accelerator, Input.GetKey(KeyCode.W) ? 1 : 0);`

Having an interface like this provides various benefits:
* Serialization - UDrive can easily serialize and deserialize your inputs
* Extensibility - Unified interface makes it easy to add new components
* Indirection - Vehicle assists can intercept and adjust inputs before they get applied (traction control is a good example)

# Output

Output uses a similar system to input. `VehicleComponents` and `UVehicle` can read and write `VehicleParameters`