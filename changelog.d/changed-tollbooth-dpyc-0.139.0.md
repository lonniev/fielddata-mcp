- tollbooth-dpyc 0.138.0 → 0.139.0. OpenTimestamps ledger notarization leaves
  the wheel: the tools `notarize_ledger`, `get_notarization_proof` and
  `list_notarizations`, the modules `tollbooth.ots` and
  `tollbooth.tools.notarization`, the `OperatorRuntime` and `TollboothConfig`
  arguments `ots_enabled` and `ots_calendars`, and the empty `ots` extra.
  Schema preparation is version 7 and no longer creates the `anchors` table.
  Existing tables stay. FieldData did not enable notarization.
