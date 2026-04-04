---
name: trigger-actions-framework
description: >
  Generate Salesforce Apex code, tests, and custom metadata XML for the Trigger Actions Framework (mitchspano/trigger-actions-framework).
  ALWAYS use this skill when the user's request involves ANY of these: the Trigger Actions Framework, trigger action classes
  (TA_ prefix), MetadataTriggerHandler, Trigger_Action__mdt, sObject_Trigger_Setting__mdt, DML_Finalizer__mdt,
  TriggerAction.BeforeInsert/AfterInsert/BeforeUpdate/AfterUpdate/BeforeDelete/AfterDelete/AfterUndelete/DmlFinalizer interfaces,
  TriggerBase bypass/clearBypass/isBypassed, TriggerActionFlow, TriggerTestUtility.getFakeId(), DML-less testing for trigger actions,
  entry criteria formulas with TriggerRecord, recursion prevention with idToNumberOfTimesSeenAfterUpdate, query optimization
  singleton patterns for trigger actions, or DML finalizers with FinalizerHandler. Also trigger on mentions of "TAF",
  "trigger actions framework", "trigger action", or any Salesforce trigger work that references custom metadata-driven
  automation ordering, bypass mechanisms, or the mitchspano package. Even if the user doesn't name the framework explicitly,
  trigger this skill if they mention concepts like "partitioning trigger logic into separate classes", "ordering automations
  via metadata", or "bypassing specific trigger actions" — these are TAF patterns. Do NOT trigger for plain Apex triggers
  without a framework, record-triggered Flows (unless used as TAF Flow actions), fflib/AT4DX patterns, batch Apex,
  scheduled Apex, LWC development, or general Apex unit testing unrelated to trigger actions.
---

# Trigger Actions Framework

This skill helps you generate correct, idiomatic code for the [Trigger Actions Framework](https://github.com/mitchspano/trigger-actions-framework) — a Salesforce package that lets you partition, order, and bypass record-triggered automations using custom metadata.

## Architecture at a Glance

The framework follows a metadata-driven strategy pattern:

1. A **single trigger per SObject** calls `new MetadataTriggerHandler().run()`
2. `MetadataTriggerHandler` reads **`Trigger_Action__mdt`** records to find which actions to execute
3. Actions execute in **`Order__c`** sequence — each is either an **Apex class** or a **Flow**
4. Three-tier bypass: Object-level (`TriggerBase`), Apex-level (`MetadataTriggerHandler`), Flow-level (`TriggerActionFlow`)
5. After all DML completes, **`FinalizerHandler`** runs `DML_Finalizer__mdt`-configured classes

## When generating code, follow these patterns

### 1. SObject Trigger

Every SObject gets exactly one trigger. Always include all seven contexts:

```java
trigger AccountTrigger on Account(
  before insert,
  after insert,
  before update,
  after update,
  before delete,
  after delete,
  after undelete
) {
  new MetadataTriggerHandler().run();
}
```

That's it — no logic in the trigger body, ever.

### 2. Trigger Action Apex Classes

Each action is a small, focused class implementing one or more `TriggerAction` interfaces. The naming convention is `TA_{SObjectName}_{ActionDescription}`.

**Interfaces and signatures** — read `references/interfaces.md` for the full list. The key ones:

| Interface | Parameters |
|---|---|
| `TriggerAction.BeforeInsert` | `void beforeInsert(List<SObject> triggerNew)` |
| `TriggerAction.AfterInsert` | `void afterInsert(List<SObject> triggerNew)` |
| `TriggerAction.BeforeUpdate` | `void beforeUpdate(List<SObject> triggerNew, List<SObject> triggerOld)` |
| `TriggerAction.AfterUpdate` | `void afterUpdate(List<SObject> triggerNew, List<SObject> triggerOld)` |
| `TriggerAction.BeforeDelete` | `void beforeDelete(List<SObject> triggerOld)` |
| `TriggerAction.AfterDelete` | `void afterDelete(List<SObject> triggerOld)` |
| `TriggerAction.AfterUndelete` | `void afterUndelete(List<SObject> triggerNew)` |

The method parameter types should be **cast to the specific SObject type**, not left as `SObject`:

```java
public class TA_Opportunity_StageInsertRules implements TriggerAction.BeforeInsert {
  @TestVisible
  private static final String PROSPECTING = 'Prospecting';
  @TestVisible
  private static final String INVALID_STAGE_INSERT_ERROR =
    'The Stage must be \'Prospecting\' when an Opportunity is created';

  public void beforeInsert(List<Opportunity> triggerNew) {
    for (Opportunity opp : triggerNew) {
      if (opp.StageName != PROSPECTING) {
        opp.addError(INVALID_STAGE_INSERT_ERROR);
      }
    }
  }
}
```

Key points:
- Use `@TestVisible private static final` for string constants (error messages, field values) so tests can reference them
- Cast the `List<SObject>` parameters to the concrete SObject type in the method signature — the framework handles this
- A single class can implement multiple interfaces if the logic is related
- For update contexts, build maps from the lists when you need old-value lookups:
  ```java
  Map<Id, Opportunity> oldMap = new Map<Id, Opportunity>(triggerOld);
  ```

**Inner class actions** are supported. Set `Apex_Class_Name__c` to `OuterClass.InnerClass`. This is the standard pattern for query optimization (see section 6).

### 3. Custom Metadata Records

Read `references/metadata.md` for complete field definitions. Here's what matters most:

**`sObject_Trigger_Setting__mdt`** — one record per SObject:
- `Object_API_Name__c` (required): the SObject API name, **without** namespace prefix
- `Object_Namespace__c`: namespace prefix for managed package objects (e.g., set namespace to `Acme` and API name to `Explosives__c` for `Acme__Explosives__c`)

**`Trigger_Action__mdt`** — one record per action-per-context:
- `Apex_Class_Name__c` (required): the Apex class name (or `TriggerActionFlow` for Flow actions)
- `Order__c` (required): execution sequence (use increments of 10 for easy insertion later)
- `Flow_Name__c`: the Flow API name (only when `Apex_Class_Name__c` = `TriggerActionFlow`)
- `Before_Insert__c` / `After_Update__c` / etc.: MetadataRelationship linking to the `sObject_Trigger_Setting__mdt` record for that context

When generating metadata XML, use this format:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomMetadata xmlns="http://soap.sforce.com/2006/04/metadata"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <label>Account Set Defaults</label>
    <protected>false</protected>
    <values>
        <field>Apex_Class_Name__c</field>
        <value xsi:type="xsd:string">TA_Account_SetDefaults</value>
    </values>
    <values>
        <field>Order__c</field>
        <value xsi:type="xsd:double">10.0</value>
    </values>
    <values>
        <field>Before_Insert__c</field>
        <value xsi:type="xsd:string">Account</value>
    </values>
    <values>
        <field>Bypass_Execution__c</field>
        <value xsi:type="xsd:boolean">false</value>
    </values>
</CustomMetadata>
```

File naming convention: `Trigger_Action.{SObjectName}_{Order}_{ClassName}.md-meta.xml`

### 4. DML-Less Testing

Tests should call action methods directly — no DML, no trigger execution. This makes tests fast and isolated.

```java
@IsTest
private class TA_Opportunity_StageInsertRulesTest {
  @IsTest
  private static void invalidStageShouldAddError() {
    List<Opportunity> triggerNew = new List<Opportunity>{
      new Opportunity(StageName = 'Closed Won')
    };

    new TA_Opportunity_StageInsertRules().beforeInsert(triggerNew);

    System.assertEquals(true, triggerNew[0].hasErrors(), 'Record should have errors');
    System.assertEquals(
      TA_Opportunity_StageInsertRules.INVALID_STAGE_INSERT_ERROR,
      triggerNew[0].getErrors()[0].getMessage()
    );
  }

  @IsTest
  private static void validStageShouldNotAddError() {
    List<Opportunity> triggerNew = new List<Opportunity>{
      new Opportunity(StageName = TA_Opportunity_StageInsertRules.PROSPECTING)
    };

    new TA_Opportunity_StageInsertRules().beforeInsert(triggerNew);

    System.assertEquals(false, triggerNew[0].hasErrors(), 'Record should not have errors');
  }
}
```

For update/delete tests that need record IDs, use `TriggerTestUtility.getFakeId()`:

```java
Id fakeId = TriggerTestUtility.getFakeId(Opportunity.SObjectType);
List<Opportunity> triggerNew = new List<Opportunity>{
  new Opportunity(Id = fakeId, StageName = 'Negotiation')
};
List<Opportunity> triggerOld = new List<Opportunity>{
  new Opportunity(Id = fakeId, StageName = 'Prospecting')
};

new TA_Opportunity_StageChangeRules().beforeUpdate(triggerNew, triggerOld);
```

Key testing principles:
- Instantiate the action class directly and call its method
- Use `SObject.hasErrors()` and `SObject.getErrors()` to assert on `addError()` calls
- Use `@TestVisible` constants from the action class in assertions
- No `@TestSetup`, no `insert`/`update` DML needed for unit-level tests

**Testing query/singleton classes:** For actions that consume singleton query data (like `TA_Opportunity_SetRegion` reading from `TA_Opportunity_Queries`), inject mock data into the singleton rather than running real queries. Make the singleton's data property `@TestVisible` so tests can set it directly:

```java
@IsTest
private static void shouldSetRegionFromBillingState() {
  Id fakeAccountId = TriggerTestUtility.getFakeId(Account.SObjectType);

  // Inject mock data directly into the singleton — no SOQL needed
  TA_Opportunity_Queries.getInstance().beforeAccountMap = new Map<Id, Account>{
    fakeAccountId => new Account(Id = fakeAccountId, BillingState = 'CA')
  };

  List<Opportunity> triggerNew = new List<Opportunity>{
    new Opportunity(AccountId = fakeAccountId)
  };

  new TA_Opportunity_SetRegion().beforeInsert(triggerNew);

  System.assertEquals('West', triggerNew[0].Region__c);
}
```

For the query Service class itself, test that it populates the singleton's map correctly by calling the Service method with constructed records. If the Service runs a SOQL query, that specific test may need DML — but the *consuming* action tests should always be DML-less by injecting mock data into the singleton.

### 5. Bypass Mechanisms

Three levels of bypass, each with its own class:

**From Apex:**
```java
// Object-level
TriggerBase.bypass('Account');
// ... do DML ...
TriggerBase.clearBypass('Account');

// Apex action-level
MetadataTriggerHandler.bypass('TA_Opportunity_StageInsertRules');
// ... do DML ...
MetadataTriggerHandler.clearBypass('TA_Opportunity_StageInsertRules');

// Flow-level
TriggerActionFlow.bypass('My_Flow_Name');
// ... do DML ...
TriggerActionFlow.clearBypass('My_Flow_Name');
```

All three classes also support `clearAllBypasses()` and `isBypassed()`.

**From Flow:** Use the invocable actions `TriggerActionFlowBypass`, `TriggerActionFlowClearBypass`, `TriggerActionFlowClearAllBypasses`, and `TriggerActionFlowIsBypassed`.

**User-specific bypass:** Use `Bypass_Permission__c` (skip if user has this permission) and `Required_Permission__c` (only run if user has this permission) on metadata records.

### 6. Query Optimization (Singleton Pattern)

When multiple actions in the same context need the same related data, use a singleton query class registered as the first action:

```java
public class TA_Opportunity_Queries {
  private static TA_Opportunity_Queries instance;

  private TA_Opportunity_Queries() {}

  public static TA_Opportunity_Queries getInstance() {
    if (instance == null) {
      instance = new TA_Opportunity_Queries();
    }
    return instance;
  }

  @TestVisible
  public Map<Id, Account> beforeAccountMap { get; private set; }

  public class Service implements TriggerAction.BeforeInsert {
    public void beforeInsert(List<Opportunity> triggerNew) {
      TA_Opportunity_Queries.getInstance().beforeAccountMap =
        getAccountMapFromOpportunities(triggerNew);
    }

    private Map<Id, Account> getAccountMapFromOpportunities(
      List<Opportunity> triggerNew
    ) {
      Set<Id> accountIds = new Set<Id>();
      for (Opportunity opp : triggerNew) {
        accountIds.add(opp.AccountId);
      }
      return new Map<Id, Account>(
        [SELECT Id, Name FROM Account WHERE Id IN :accountIds]
      );
    }
  }
}
```

Register `TA_Opportunity_Queries.Service` as Order 10, then subsequent actions at Order 20, 30, etc. can call `TA_Opportunity_Queries.getInstance().beforeAccountMap`.

### 7. Recursion Prevention

The framework tracks how many times each record has been seen in update contexts:

```java
public void afterUpdate(List<Opportunity> triggerNew, List<Opportunity> triggerOld) {
  for (Opportunity opp : triggerNew) {
    if (TriggerBase.idToNumberOfTimesSeenAfterUpdate.get(opp.Id) == 1) {
      // Only runs on the first pass — prevents infinite recursion
    }
  }
}
```

Use `== 1` (not `> 0`) to ensure logic runs only on the first execution.

### 8. Entry Criteria

Entry criteria let you filter which records an action processes, using a formula on the `Trigger_Action__mdt.Entry_Criteria__c` field.

**Step 1:** Create a `global` class extending `TriggerRecord`:
```java
global class AccountTriggerRecord extends TriggerRecord {
  global Account record {
    get { return (Account) this.newSObject; }
  }
  global Account recordPrior {
    get { return (Account) this.oldSObject; }
  }
}
```

**Step 2:** Set `TriggerRecord_Class_Name__c` on the `sObject_Trigger_Setting__mdt` record.

**Step 3:** Write the formula in `Entry_Criteria__c`:
```
record.Industry = "Technology" && recordPrior.Industry != "Technology"
```

Cross-object field traversal (e.g., `record.Account.Name`) is NOT supported — only direct fields.

### 9. Flow Actions

For Flow-based trigger actions, set `Apex_Class_Name__c` = `TriggerActionFlow` and `Flow_Name__c` to the Flow's API name.

The Flow must be an auto-launched flow with:
- `record` (Record variable, Input/Output) — the new record
- `recordPrior` (Record variable, Input only) — the old record (update/delete contexts)

For Change Data Capture events, use `Apex_Class_Name__c` = `TriggerActionFlowChangeEvent` instead, and add a `header` variable of type `FlowChangeEventHeader`.

Flow recursion depth limit is 3 (lower than Apex's 16). Use `Allow_Flow_Recursion__c` and entry criteria to manage this.

### 10. DML Finalizers

Finalizers run exactly once after all DML completes — ideal for enqueuing Queueable jobs or consolidating logs.

Read `references/metadata.md` for `DML_Finalizer__mdt` fields. The implementing class uses `TriggerAction.DmlFinalizer`:

```java
public class MyFinalizer implements TriggerAction.DmlFinalizer {
  public void execute(FinalizerHandler.Context context) {
    // No DML allowed here — runtime error if attempted
    // Enqueue jobs, send platform events, etc.
  }
}
```

Bypass with `FinalizerHandler.bypass()`, `clearBypass()`, `isBypassed()`, `clearAllBypasses()`.

For sequential DML that should share one finalization:
```java
TriggerBase.waitToFinalize();
insert accounts;
insert contacts;
TriggerBase.nowFinalize();
```

## File Organization

When generating files for a Salesforce DX project, place them at:

```
force-app/main/default/
  triggers/
    AccountTrigger.trigger
    AccountTrigger.trigger-meta.xml
  classes/
    TA_Account_SetDefaults.cls
    TA_Account_SetDefaults.cls-meta.xml
    TA_Account_SetDefaultsTest.cls
    TA_Account_SetDefaultsTest.cls-meta.xml
  customMetadata/
    sObject_Trigger_Setting.Account.md-meta.xml
    Trigger_Action.Account_10_TA_Account_SetDefaults.md-meta.xml
```
