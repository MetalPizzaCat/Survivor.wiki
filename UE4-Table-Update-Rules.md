Whenever you update tables like `FItemInfo` , `FDefaultItemInfo` , `FFuelInfo` etc. be sure to have exported copy of table( like in `csv` or `json` format) to restore all data, as ue4 corruptes all data in table, because of hot reloading those data tables

Tables  based on Blueprint structs are unaffected

Rules:

- Ensure you have copy of the table in format that can be opened outside of Unreal Engine

- Remember all Blueprints affected by the change as they do not always tell that there is issue with table

- Do not change core stucts unless it's unavoidable