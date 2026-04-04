# Custom Metadata Types

## sObject_Trigger_Setting__mdt

One record per SObject. Links the SObject to the framework.

| Field API Name | Type | Required | Description |
|---|---|:---:|---|
| `Object_API_Name__c` | Text | yes | API name of the SObject. Exclude namespace prefix for managed package objects. |
| `Object_Namespace__c` | Text | no | Namespace for managed package objects (e.g., `Acme` for `Acme__Explosives__c`) |
| `Bypass_Execution__c` | Checkbox | no | Bypass ALL trigger actions on this SObject |
| `Bypass_Permission__c` | Text | no | Custom permission API name; bypasses if user has it |
| `Required_Permission__c` | Text | no | Custom permission API name; only executes if user has it |
| `TriggerRecord_Class_Name__c` | Text | no | Global class extending `TriggerRecord` for entry criteria |

### Example XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomMetadata xmlns="http://soap.sforce.com/2006/04/metadata"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <label>Account</label>
    <protected>false</protected>
    <values>
        <field>Object_API_Name__c</field>
        <value xsi:type="xsd:string">Account</value>
    </values>
    <values>
        <field>Bypass_Execution__c</field>
        <value xsi:type="xsd:boolean">false</value>
    </values>
</CustomMetadata>
```

File name: `sObject_Trigger_Setting.Account.md-meta.xml`

---

## Trigger_Action__mdt

One record per action-per-trigger-context. Links an action to an SObject + context.

| Field API Name | Type | Required | Description |
|---|---|:---:|---|
| `Apex_Class_Name__c` | Text | yes | Implementing class name, or `TriggerActionFlow` for Flows |
| `Order__c` | Number | yes | Execution sequence (use increments of 10) |
| `Flow_Name__c` | Text | no | Flow API name (only when using `TriggerActionFlow`) |
| `Allow_Flow_Recursion__c` | Checkbox | no | Allow recursive Flow execution |
| `Bypass_Execution__c` | Checkbox | no | Bypass this action |
| `Bypass_Permission__c` | Text | no | Custom permission to bypass |
| `Required_Permission__c` | Text | no | Custom permission required to execute |
| `Entry_Criteria__c` | LongTextArea | no | Formula for per-record filtering |
| `Description__c` | LongTextArea | no | Documentation |
| `Before_Insert__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for before insert |
| `Before_Update__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for before update |
| `Before_Delete__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for before delete |
| `After_Insert__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for after insert |
| `After_Update__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for after update |
| `After_Delete__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for after delete |
| `After_Undelete__c` | MetadataRelationship | context | Links to `sObject_Trigger_Setting__mdt` for after undelete |

Only ONE context field should be populated per record.

### Example XML (Apex Action)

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

File name: `Trigger_Action.Account_10_TA_Account_SetDefaults.md-meta.xml`

### Example XML (Flow Action)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomMetadata xmlns="http://soap.sforce.com/2006/04/metadata"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <label>Account Notify Slack</label>
    <protected>false</protected>
    <values>
        <field>Apex_Class_Name__c</field>
        <value xsi:type="xsd:string">TriggerActionFlow</value>
    </values>
    <values>
        <field>Flow_Name__c</field>
        <value xsi:type="xsd:string">Account_Notify_Slack</value>
    </values>
    <values>
        <field>Order__c</field>
        <value xsi:type="xsd:double">20.0</value>
    </values>
    <values>
        <field>After_Insert__c</field>
        <value xsi:type="xsd:string">Account</value>
    </values>
    <values>
        <field>Bypass_Execution__c</field>
        <value xsi:type="xsd:boolean">false</value>
    </values>
    <values>
        <field>Allow_Flow_Recursion__c</field>
        <value xsi:type="xsd:boolean">false</value>
    </values>
</CustomMetadata>
```

---

## DML_Finalizer__mdt

One record per finalizer. Not tied to a specific SObject — runs after ANY DML.

| Field API Name | Type | Required | Description |
|---|---|:---:|---|
| `Apex_Class_Name__c` | Text | yes | Finalizer class implementing `TriggerAction.DmlFinalizer` |
| `Order__c` | Number | yes | Execution sequence |
| `Bypass_Execution__c` | Checkbox | no | Bypass this finalizer |
| `Bypass_Permission__c` | Text | no | Custom permission to bypass |
| `Required_Permission__c` | Text | no | Custom permission required to execute |

### Example XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomMetadata xmlns="http://soap.sforce.com/2006/04/metadata"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <label>Opportunity Category Calculator</label>
    <protected>false</protected>
    <values>
        <field>Apex_Class_Name__c</field>
        <value xsi:type="xsd:string">OpportunityCategoryCalculator</value>
    </values>
    <values>
        <field>Order__c</field>
        <value xsi:type="xsd:double">10.0</value>
    </values>
    <values>
        <field>Bypass_Execution__c</field>
        <value xsi:type="xsd:boolean">false</value>
    </values>
</CustomMetadata>
```

File name: `DML_Finalizer.OpportunityCategoryCalculator.md-meta.xml`
