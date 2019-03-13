# Effects
Although it is the central part of ShiroiFX, an Effect is also, if not the most, one of the most simple parts out there.  
An effect extends ScriptableObject and has a single abstract method: Play.
```csharp
public abstract class Effect : ScriptableObject {
    public abstract void Play(EffectContext context);
}
```  
Creating a new effect is merely extending the Effect class and implementing Play.
For example, here is the source code for one of the most simple effects out there, the Field Of View effect:
```csharp
public class FOVEffect : Effect {
    public ValueControlMode Mode;
    public float ConstantFOV = 60;
    public AnimationCurve AnimatedFOV = AnimationCurve.EaseInOut(0, 65, 1, 60);
    public float Duration = 0.5F;
    public ushort ServicePriority = Service.DefaultPriority;

    public override void Play(EffectContext context) {
        var controller = context.GetRequiredFeature<ObjectFeature<FOVController>>().Value;
        FOVMeta meta;
        switch (Mode) {
            case ValueControlMode.Constant:
                meta = new ConstantFOVMeta(ConstantFOV);
                break;
            case ValueControlMode.Animated:
                meta = new AnimatedFOVMeta(AnimatedFOV);
                break;
            default:
                throw new ArgumentOutOfRangeException();
        }

        controller.RegisterTimedService(Duration, meta, priority: ServicePriority);
    }
}
```  

ShiroiFX also provides the basic, expected effects implemented out of the box, which are:
* Audio Effect
* Composite Effect
* FOV Effect
* Freeze Frame Effect
* Object Shake Effect
* Particle Effect  

Since Effect is a ScriptableObject, you can have field members like you normally would, and all the same rules for serialization apply.  
But, again, since it is a ScriptableObject, you can't directly reference any scene object on it. So how do you get to have access to scene objects?  
Using Features.