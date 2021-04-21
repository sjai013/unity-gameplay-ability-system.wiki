You can respond to attribute changes by adding custom `Attribute System Events` to the `Attribute System Component`, and optionally modify the final attribute value.  To do this, create a new `Scriptable Object` class that derives from `AbstractAttributeEventHandler`, and implement the `PreAttributeChange` method.

## Logging Attribute Change to Console
This class allows you to create an event handler that logs attribute changes for a particular attribute to the console.

```csharp
[CreateAssetMenu(menuName = "Gameplay Ability System/Attribute Event Handler/Attribute Change Log")]
public class LogAttributeChangeEventHandler : AbstractAttributeEventHandler
{
    [SerializeField]
    private AttributeScriptableObject PrimaryAttribute;
    public override void PreAttributeChange(AttributeSystemComponent attributeSystem, List<AttributeValue> prevAttributeValues, ref List<AttributeValue> currentAttributeValues)
    {
        var attributeCacheDict = attributeSystem.mAttributeIndexCache;
        if (attributeCacheDict.TryGetValue(PrimaryAttribute, out var primaryAttributeIndex))
        {
            var prevValue = prevAttributeValues[primaryAttributeIndex].CurrentValue;
            var currentValue = currentAttributeValues[primaryAttributeIndex].CurrentValue;

            if (prevValue != currentValue)
            {
                // If value has changed, log a message to console
                Debug.Log($"{attributeSystem.gameObject.name}: {currentAttributeValues[primaryAttributeIndex].Attribute.Name} modified.  Old Value: {prevValue}.  New Value: {currentValue}.");
            }
        }
    }
}
```

## Clamping Attribute Values
This class allows you to clamp an attribute based on another attribute (e.g. clamp `Health` to the `Max Health` attribute value).

```csharp
[CreateAssetMenu(menuName = "Gameplay Ability System/Attribute Event Handler/Clamp Attribute")]
public class ClampAttributeEventHandler : AbstractAttributeEventHandler
{

    [SerializeField]
    private AttributeScriptableObject PrimaryAttribute;
    [SerializeField]
    private AttributeScriptableObject MaxAttribute;
    public override void PreAttributeChange(AttributeSystemComponent attributeSystem, List<AttributeValue> prevAttributeValues, ref List<AttributeValue> currentAttributeValues)
    {
        var attributeCacheDict = attributeSystem.mAttributeIndexCache;
        ClampAttributeToMax(PrimaryAttribute, MaxAttribute, currentAttributeValues, attributeCacheDict);
    }

    private void ClampAttributeToMax(AttributeScriptableObject Attribute1, AttributeScriptableObject Attribute2, List<AttributeValue> attributeValues, Dictionary<AttributeScriptableObject, int> attributeCacheDict)
    {
        if (attributeCacheDict.TryGetValue(Attribute1, out var primaryAttributeIndex)
            && attributeCacheDict.TryGetValue(Attribute2, out var maxAttributeIndex))
        {
            var primaryAttribute = attributeValues[primaryAttributeIndex];
            var maxAttribute = attributeValues[maxAttributeIndex];

            // Clamp current and base values
            if (primaryAttribute.CurrentValue > maxAttribute.CurrentValue) primaryAttribute.CurrentValue = maxAttribute.CurrentValue;
            if (primaryAttribute.BaseValue > maxAttribute.BaseValue) primaryAttribute.BaseValue = maxAttribute.BaseValue;
            attributeValues[primaryAttributeIndex] = primaryAttribute;
        }
    }
}
```

## Show Damage Numbers
This class instantiates "damage numbers" at a character's location to represent the damage/healing done.

```csharp
[CreateAssetMenu(menuName = "Gameplay Ability System/Attribute Event Handler/Damage Numbers")]
public class ShowDamageNumbersEventHandler : AbstractAttributeEventHandler
{

    [SerializeField]
    private AttributeScriptableObject PrimaryAttribute;

    [SerializeField]
    private DamageNumberComponent damageNumberComponent;

    public override void PreAttributeChange(AttributeSystemComponent attributeSystem, List<AttributeValue> prevAttributeValues, ref List<AttributeValue> currentAttributeValues)
    {

        var attributeCacheDict = attributeSystem.mAttributeIndexCache;
        if (attributeCacheDict.TryGetValue(PrimaryAttribute, out var primaryAttributeIndex))
        {
            var prevValue = prevAttributeValues[primaryAttributeIndex].CurrentValue;
            var currentValue = currentAttributeValues[primaryAttributeIndex].CurrentValue;

            if (prevValue != currentValue)
            {
                // Instantiate a prefab for displaying the number
                var damageNumber = Instantiate(damageNumberComponent, attributeSystem.gameObject.transform.position, attributeSystem.gameObject.transform.rotation);

                // The prefab has an Initialise method, which allows us to pass in the change magnitude, so we can show the appropriate number
                damageNumber.Initialise(currentValue - prevValue);
            }
        }
    }
}
```