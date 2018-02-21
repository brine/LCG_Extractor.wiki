This xml file defines the sets/packs available in the game, in order to link the JSON pack data to OCTGN's set xml definitions.  It also defines the OCTGN GUIDs used by each set.


# Example file structure

﻿<xml>
  <sets>
      <set id="Core" number="01" value="c64ccfe4-8aea-4c65-9611-3e46739813d9" />
      <set id="TtB" number="02" value="7f08ef9f-dd47-415b-b002-827a0defcd2a" />
  </sets>
</xml>

# XML Elements

### `<sets>`
The `<sets>` element contains any number of `<set>` child elements.  These define the sets that are recognized by the DB Generator library, and the information required to link the json pack data to OCTGN's sets.  Note that any packs in the json pack data that aren't matched here will be ignored.

The `<set>` elements must have the following attributes:
* `id` - The unique identifier for the pack in the json pack data.
* `number` - The number, or position, of the pack in the json pack data.
* `value` - the OCTGN GUID assigned to this set.