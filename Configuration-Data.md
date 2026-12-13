# Configuration Data

Configuration and reference data are versioned in the repository in the format of the **Configuration Migration tool
(CMT)**, plus a versioned **deletion list**. `dvt data` reads and writes the same files as the Windows tool, on Linux.

Sources: [D365Tools.ConfigData README](https://github.com/aublue/Dynamics365Tools/blob/main/src/tools/D365Tools.ConfigData/README.md),
[ADR 0026](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0026-cmt-format-and-deletion-list.md),
[ADR 0050](https://github.com/aublue/Dynamics365Tools/blob/main/docs/adr/0050-configuration-data-tool-cmt-compatible.md).
Command reference: [CLI: dvt data](CLI-dvt-data).

> **Live verification.** `dvt data export` and `dvt data diff` were verified by hand against Dynamics 365 CE 9.1
> on-premises (Windows authentication). **Not** verified live yet: `dvt data import --apply` and Dataverse online.
> Everything is also tested against the in-memory organization service of `D365Tools.Testing.Data` and self-made
> reference files. Unverified against the Windows tool and `pac data`: among others the content of
> `[Content_Types].xml` in the zip.

## Files

A data folder (default `configdata/`) or a CMT zip:

| File              | Content                                                                                        |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| `data_schema.xml` | CMT schema: tables, fields with types, `updateCompare` fields, many-to-many relationships.     |
| `data.xml`        | CMT data, written by `dvt data export` (or the Windows tool) in a deterministic form.          |
| `deletions.json`  | Optional versioned deletion list ([schema](https://github.com/aublue/Dynamics365Tools/blob/main/schemas/configdata-deletions.schema.json)); not in the zip. |

### Schema

```xml
<entity name="acme_setting" displayname="Setting" primaryidfield="acme_settingid" primarynamefield="acme_name">
  <fields>
    <field displayname="Setting" name="acme_settingid" type="guid" primaryKey="true" />
    <field updateCompare="true" displayname="Name" name="acme_name" type="string" />
    <field displayname="Category" name="acme_categoryid" type="entityreference" lookupType="acme_category" />
    <field displayname="Status" name="statecode" type="state" />
  </fields>
  <relationships>
    <relationship name="acme_setting_region" manyToMany="true" isreflexive="false" relatedEntityName="acme_setting_region"
      m2mTargetEntity="acme_region" m2mTargetEntityPrimaryKey="acme_regionid" />
  </relationships>
  <filter>&lt;filter&gt;&lt;condition attribute="statecode" operator="eq" value="0" /&gt;&lt;/filter&gt;</filter>
</entity>
```

- **Field types:** `string`, `guid`, `number`, `bigint`, `decimal`, `float`, `money`, `bool`, `datetime`,
  `optionsetvalue`, `optionsetvaluecollection`, `state`, `status`, `entityreference`.
- **Filter:** optional FetchXML, one and-filter of conditions (`eq ne neq null not-null in like gt ge lt le`) on
  fields of the table.

### Data

```xml
<entities xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <entity name="acme_setting" displayname="Setting">
    <records>
      <record id="20000000-0000-0000-0000-000000000001">
        <field name="acme_categoryid" value="10000000-0000-0000-0000-000000000001" lookupentity="acme_category" lookupentityname="Root" />
        <field name="acme_name" value="Feature.A" />
        <field name="acme_settingid" value="20000000-0000-0000-0000-000000000001" />
        <field name="statecode" value="0" />
      </record>
    </records>
    <m2mrelationships>
      <m2mrelationship sourceid="20000000-0000-0000-0000-000000000001" targetentityname="acme_region" targetentitynameidfield="acme_regionid" m2mrelationshipname="acme_setting_region">
        <targetids>
          <targetid>30000000-0000-0000-0000-000000000001</targetid>
        </targetids>
      </m2mrelationship>
    </m2mrelationships>
  </entity>
</entities>
```

### Deletion list

```json
{
  "formatVersion": 1,
  "deletions": [
    {
      "table": "acme_setting",
      "id": "c4d5e6f7-a8b9-4c0d-9e1f-2a3b4c5d6e7f",
      "action": "deactivate",
      "note": "Replaced."
    }
  ]
}
```

Deletions come **only** from the deletion list: `deactivate` (default when the table has a state field) or `delete`.
Keep an entry until every environment has imported it.

## Keys and matching

- Records match **by id**, then by the values of their **`updateCompare` fields** (the primary key excluded); lookups
  and associations to tables in the data follow the matches.
- Import plans first; `--apply` writes in `ExecuteMultiple` batches (`--batch-size`, default 200). Lookup cycles and
  self references are set in a second pass; inactive records are deactivated there.
- Fields a record omits are cleared; associations of records in the file follow the file.
- Records only in the environment are reported as extras and **kept**.

## Commands

| Task                                 | Command                                                                     |
| ------------------------------------ | --------------------------------------------------------------------------- |
| Change data in Dev, then export      | `dotnet tool run dvt -- data export --profile dev`                          |
| Check Dev against the repository     | `dotnet tool run dvt -- data diff --profile dev` (exit code 1 on difference) |
| Rebuild Dev (plan)                   | `dotnet tool run dvt -- data import --profile dev`                          |
| Rebuild Dev (execute, under the lock) | `dotnet tool run dvt -- data import --profile dev --apply`                 |
| Write a CMT zip                      | `dotnet tool run dvt -- data convert --data configdata --out data.zip`      |
| Read a CMT zip back                  | `dotnet tool run dvt -- data convert --data data.zip --out configdata`      |

Rules from the template:

- Change the schema by hand or with the Configuration Migration tool; `data.xml` is written by the export. Never
  hand-edit `data.xml`. Review both like code.
- No secrets, personal data or environment-specific values belong in configuration data.
- The template sample transports the settings table `acme_setting`; records match by id, then by the `updateCompare`
  field `acme_name`.

## Pipelines

In each deploy job of `release.yml`, import the data right after the solution, with the same federated token, before
the token file is removed. The application user needs create, read and write privileges on the transported tables,
and delete privileges for deletions:

```bash
dotnet tool run dvt -- data import --apply --data configdata \
  --environment-url "$D365_ENVIRONMENT_URL" --tenant "$D365_TENANT_ID" --client-id "$D365_CLIENT_ID" \
  --federated-token-file "$token_file"
```

In pipeline mode, profile and lock options are refused.
