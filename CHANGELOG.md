# Changelog

## Unreleased

- `core`: synced with the ODM XML Validator's rule fixes.
  - The mdsol: attribute whitelist (RAVE-130) now includes every attribute the
    Medidata RWS ODM Study Metadata Schema Support PDF declares:
    `Study/@ProjectType`, `MetaDataVersion/@DeleteExisting`, the StudyEventDef
    window attributes (`AccessDays`, `StartWinDays`, `TargetDays`, `EndWinDays`,
    `OverDueDays`, `CloseDays`), `CodeListItem/@OrderNumber` and `@Specify`, and the
    MeasurementUnit attributes (`UnitDictionaryName`, `ConstantA/B/C/K`,
    `OrderNumber`, `StandardUnit`). The transform no longer strips them.
    `mdsol:StandardUnit="No"` is dropped as a default.
  - CreationDateTime: ODM-004 only replaces a space separator with `T`
    (fractional seconds are valid ODM 1.3.2). The fraction is now stripped as a
    separate change under the new Rave rule RAVE-005.
  - XML comments inside `ItemDef`, `FormDef` or `ItemGroupDef` no longer crash the
    transform (RAVE-118) or trigger a reorder (ODM-059, ODM-060, RAVE-118) on
    their own.

## 0.1.0

- `core`: `odm-transform-export` library with the Medidata Rave transform taken from
  the ODM XML Validator, and an in-memory entry point, `transform_odm`.
- `osb-api-extension`: `GET /odm-transform-export-ext/rave-exports`.
- `osb-frontend-extension`: **Export for Medidata Rave** in the CRF Viewer export menu.
