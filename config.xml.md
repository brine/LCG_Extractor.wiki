Config.xml defines all the important information that DBGenerator needs to extract and organize the online json data.  It must be stored in the `Extractor` subdirectory of your game definition.

# Structure

```xml
<xml>
  <game cardsUrl="http://www.thronesdb.com/api/public/cards/"
        packsUrl="http://www.thronesdb.com/api/public/packs/"
        gameGuid="30c200c9-6c98-49a4-a293-106c06295c05"
        packId="code"
        cardNumber="position"
        cardOctgnNumber="Card Number"
        cardName="name"
        cardPackId="pack_code"
        cardId="octgn_id"
        cardImage="code"
        />
  <images>
    <image name="Thrones DB" url="http://www.thronesdb.com/bundles/cards/{0}.png" />
  </images>
  <properties>
    <property octgn_name="Text" type="property" value="text" isRich="True"/>
    <property octgn_name="Icons" isRich="True">
      <run type="property" value="is_military">
        <replace match="True" value="[military]" />
        <replace match="False" value="" />
      </run>
      <run type="property" value="is_intrigue">
        <replace match="True" value="[intrigue]" />
        <replace match="False" value="" />
      </run>
      <run type="property" value="is_power">
        <replace match="True" value="[power]" />
        <replace match="False" value="" />
      </run>
    </property>
  </properties>
  <sizes>
    <size name="HorizontalCards">
      <match property="Type" value="Plot"/>
    </size>
  </sizes>
  <symbols>
    <symbol match="[thenightswatch]" id="nightswatch" name="[The Night's Watch]" />
  </symbols>
  <replaces>
  </replaces>
</xml>
```

# Elements

### `<game>`

Defines the core properties and data required to navigate the json data:
 
* `cardsUrl` - The API url containing card data
* `packsUrl` - The API url containing set/pack data
* `gameGuid` - The OCTGN GUID of the game
* `packId` - The property used in the json Pack data to represent the pack's unique identifier
* `cardNumber` - The property used in the json Card data to represent the card's collector number / position
* `cardOctgnNumber` - The OCTGN custom property assigned to the collector number / position value
* `cardName` - The property used in the json Card data to represent the card's name
* `cardPackId` - The property used in the json Card data to represent the unique identifier of the pack that the card belongs to.
* `cardId` - The property used in the json Card data to represent OCTGN's GUID (not every database includes these)
* `cardImage`- The property used in the json Card data containing a URL of the card's image (or an identifier for it, see the `<images>` element below.)

### `<images>`

Defines the different sources for card images.  Uses a formatted string representing the URL path of the image, useful for cases where the `cardImage` json card property isn't a complete URL.

Each defined image source will appear in a dropdown menu in the [[Image Fetcher]], allowing the user to change the source of the images.

Each image source should be its own `<image>` child element, with the following attributes:
* `name` - the name of the image source (shown in the dropdown menu)
* `url` - the formatted string URL used to locate card images.  The following placeholder values are used when formatting the URL string:
  * `{0}` - The card's Image property (see `cardImage` in the `<game>` element)
  * `{1}` - The card's Position / Collector Number property
  * `{2}` - The card's Name property
  * `{3}` - The card's OCTGN GUID
  * `{4}` - The card's SetNumber property (defined in [[setguid.xml]] as the set's position number)
  * `{5}` - The unique identifier for the pack/set the card belongs to (see `packId` in the `<game>` element)

### `<properties>`

Defines how to convert the json card data into OCTGN's custom properties for the game.  Contains individual `<property>` child elements for each OCTGN custom property.

The basic `<property>` element must include the following attributes:
* `octgn_name` - The name of the custom property defined in your OCTGN game definition.
* `isRich` - Indicates that the OCTGN property is Rich Text and parses it accordingly (affects the XML output of the property)

The `<property>` element can include any number of `<run>` child elements, which define the property's characteristics such as the json card field to read the property value from.  A run is a series of independent strings that will join together during output.  The `<property>` element can include these attributes as well, and will be treated as the first run in the list.
* `capitalize` - optional; boolean; if `true` it will capitalize each word in the string.
* `value` - the output value, its behavior will depend on the assigned `type` attribute below.
* `type` - enumerator; determines the behavior of the `value` attribute:
  * `type="property"` - `value` will define the name of the json card property, returns the value of that property.
  * `type="string"` - `value` will define a literal string to return.
* `delimiter` - optional; If the json card property contains a list of values, the extractor will join each item together with the optional `delimiter` string.
* `format` - optional; Defines a formatted string to modify the output value.  Use `{0}` as a placeholder for `value`.

Each `<run>` can also include child `<replace>` elements, which define a find->replace matching pattern for the output value.  `<replace>` uses the following attributes:
* `match` - The search string
* `value` - the replacement string

### `<symbols>`
Contains `<symbol>` child elements, each defining one of the symbols used in the OCTGN game definition for use in Rich Text properties.  This will make sure that the symbol formatting is correct when exported to the XML set definitions.  Uses the following attributes:
* `match` - the search string in the output text, usually how the json card data indicates the symbol
* `id` - the ID of the symbol used in the OCTGN symbol definition
* `name` - The name of the symbol, used in OCTGN to display the plain-text representation of the symbol.

### `<sizes>`
Contains `<size>` child elements, each defining one of the custom card sizes used in the OCTGN game definition.  This ensures that the card gets the proper size attribute when its exported to XML.  Each `<size>` element includes the `name` attribute, which is the name of the size defined in OCTGN.

Each `<size>` element can include any number of `<match>` child elements, which each define a property value that must to be satisfied for the card to qualify for this size.  NOTE: these match to the the final OCTGN values, NOT the json ones! Uses the following attributes:
* `property` - The name of the OCTGN custom property to match to
* `value` - The property's value to match to.