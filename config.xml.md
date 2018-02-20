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

# `<properties>`

Defines how to convert the json card data into OCTGN's custom properties for the game.  Contains individual `<property>` child elements for each OCTGN custom property.

The basic `<property>` definition includes the following attributes:
* `octgn_name` - The name of the custom property defined in your OCTGN game definition.
* `isRich` - Indicates that the OCTGN property is Rich Text and parses it accordingly (affects the XML output of the property)