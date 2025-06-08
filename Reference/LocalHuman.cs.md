# LocalHuman.cs
**Namespace: HumanoidAPI**

**Static Object**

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

### LeftArm ([HumanoidAPI.HumanData.HumanArm](HumanData/HumanArm))
HumanArm Object containing the Left Arm

### RightArm ([HumanoidAPI.HumanData.HumanArm](HumanData/HumanArm))
HumanArm Object containing the Right Arm

### LeftLeg ([HumanoidAPI.HumanData.HumanLeg](HumanData/HumanLeg))
HumanLeg Object containing the Left Leg

### RightLeg ([HumanoidAPI.HumanData.HumanLeg](HumanData/HumanLeg))
HumanLeg Object containing the Right Leg

## Functions

### IsAnyNull() : bool
Check if any Object of the Local Human doesn't exist

**Returns bool:**

- `true`, if all objects exist

- `false`, if any object doesn't exist