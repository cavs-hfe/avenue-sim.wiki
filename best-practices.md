# Scripting

* For public variables, use a `Tooltip` tag in your code to explain the purpose of the variable to both people reading the script and trying to use the behavior in Unity.

Example:

     [Tooltip("Minimum distance that the object can be moved down (default: 0)")]  
     public float minHeight = 0;

* If your script requires another script or component, use the `RequireComponent` tag above the class declaration.

Example:

     [RequireComponent(typeof(HingeJoint))]
     public class DoorDamperScript : MonoBehaviour

