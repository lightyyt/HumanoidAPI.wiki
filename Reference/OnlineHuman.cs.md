# OnlineHuman.cs
**Namespace: HumanoidAPI.HumanData**

## Properties

### Data (HumanAPI.Human)
Human: Fall Flat Original Human Object

### Human (UnityEngine.GameObject)
Human Root Object

### Camera (UnityEngine.GameObject)
Game Camera

### RigRoot (UnityEngine.GameObject)
Ragdoll/Rig Root Object

### MovementReference (UnityEngine.GameObject)
True Player Position

### Ragdoll (UnityEngine.GameObject)
Main Ragdoll

### Hips (UnityEngine.GameObject)
### Waist (UnityEngine.GameObject)
### Chest (UnityEngine.GameObject)
### Head (UnityEngine.GameObject)

### LeftArm ([HumanoidAPI.HumanArm](./HumanArm))
HumanArm Object containing the Left Arm

### RightArm ([HumanoidAPI.HumanArm](./HumanArm))
HumanArm Object containing the Right Arm

### LeftLeg ([HumanoidAPI.HumanLeg](./HumanLeg))
HumanLeg Object containing the Left Leg

### RightLeg ([HumanoidAPI.HumanLeg](./HumanLeg))
HumanLeg Object containing the Right Leg

## Functions

### IsAnyNull() : bool
Check if any Object of the Local Human doesn't exist

**Returns bool:**

- `true`, if all objects exist

- `false`, if any object doesn't exist