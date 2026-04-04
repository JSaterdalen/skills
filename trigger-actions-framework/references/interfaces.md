# TriggerAction Interfaces

All interfaces are inner interfaces of the `TriggerAction` class.

## Interface Signatures

```java
public class TriggerAction {
  public interface BeforeInsert {
    void beforeInsert(List<SObject> triggerNew);
  }
  public interface AfterInsert {
    void afterInsert(List<SObject> triggerNew);
  }
  public interface BeforeUpdate {
    void beforeUpdate(List<SObject> triggerNew, List<SObject> triggerOld);
  }
  public interface AfterUpdate {
    void afterUpdate(List<SObject> triggerNew, List<SObject> triggerOld);
  }
  public interface BeforeDelete {
    void beforeDelete(List<SObject> triggerOld);
  }
  public interface AfterDelete {
    void afterDelete(List<SObject> triggerOld);
  }
  public interface AfterUndelete {
    void afterUndelete(List<SObject> triggerNew);
  }
  public interface DmlFinalizer {
    void execute(FinalizerHandler.Context context);
  }
}
```

## Context Availability

| Interface | triggerNew | triggerOld | Has Record IDs |
|---|:---:|:---:|:---:|
| BeforeInsert | yes | - | no |
| AfterInsert | yes | - | yes |
| BeforeUpdate | yes | yes | yes |
| AfterUpdate | yes | yes | yes |
| BeforeDelete | - | yes | yes |
| AfterDelete | - | yes | yes |
| AfterUndelete | yes | - | yes |

## DML Considerations by Context

| Context | Can modify records in-memory | Can do DML on other objects | Can addError |
|---|:---:|:---:|:---:|
| Before Insert | yes | no (anti-pattern) | yes |
| After Insert | no | yes | yes |
| Before Update | yes | no (anti-pattern) | yes |
| After Update | no | yes | yes |
| Before Delete | no | no (anti-pattern) | yes |
| After Delete | no | yes | no |
| After Undelete | no | yes | no |

## Key Classes

### TriggerBase
- `static void bypass(String sObjectName)` / `bypass(Schema.SObjectType)`
- `static void clearBypass(String sObjectName)` / `clearBypass(Schema.SObjectType)`
- `static Boolean isBypassed(String sObjectName)` / `isBypassed(Schema.SObjectType)`
- `static void clearAllBypasses()`
- `static Map<Id, Integer> idToNumberOfTimesSeenBeforeUpdate`
- `static Map<Id, Integer> idToNumberOfTimesSeenAfterUpdate`
- `static void offsetExistingDmlRows()`
- `static void waitToFinalize()`
- `static void nowFinalize()`

### MetadataTriggerHandler (extends TriggerBase)
- `void run()` — entry point called from the trigger
- `static void bypass(String actionName)` / `bypass(System.Type)`
- `static void clearBypass(String actionName)` / `clearBypass(System.Type)`
- `static Boolean isBypassed(String actionName)` / `isBypassed(System.Type)`
- `static void clearAllBypasses()`

### TriggerActionFlow
- `static void bypass(String flowName)` / `bypass(System.Type)`
- `static void clearBypass(String flowName)` / `clearBypass(System.Type)`
- `static Boolean isBypassed(String flowName)` / `isBypassed(System.Type)`
- `static void clearAllBypasses()`

### FinalizerHandler
- `static void bypass(String finalizerName)` / `bypass(System.Type)`
- `static void clearBypass(String finalizerName)` / `clearBypass(System.Type)`
- `static Boolean isBypassed(String finalizerName)` / `isBypassed(System.Type)`
- `static void clearAllBypasses()`

### TriggerTestUtility
- `static Id getFakeId(Schema.SObjectType sObjectType)` — generates synthetic IDs for DML-less testing

### TriggerRecord (abstract, global)
- `global SObject newSObject`
- `global SObject oldSObject`
- Extended by SObject-specific classes for entry criteria formula evaluation
