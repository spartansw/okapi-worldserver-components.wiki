The Microsoft Translation Hub MT Adapter allows WorldServer to leverage the Microsoft Translator API to provide machine translation results, with either the standard engine or a custom-trained one.  The Hub MT Automation Action can also optionally be used to improve the handling of inline formatting tags for certain formats.

## Using the Microsoft Translation Hub MT Adapter

### Authentication

**Note**: Microsoft is migrating its MT service from the legacy DataMarket platform to their Azure cloud platform.  As a result of this, all Microsoft Translator subscriptions must be migrated to Azure by April 30, 2017.  For information, [see here](https://translatorbusiness.uservoice.com/knowledgebase/articles/1078534-microsoft-translator-on-azure).

Since DataMarket- and Azure-based subscriptions require different configuration data and API calls to authenticate them, your configuration will depend on what kind of subscription you have.

#### Configuring authentication for DataMarket (release 1.4)

Configure the `Client ID` and `Client Secret` fields with the appropriate credentials.

_Release 1.4 is the last version of `okapi-worldserver-components` that will support DataMarket authentication._

#### Configuring authentication for Azure (release 1.5+)

Configure the `Azure Key` field with the credentials from your Azure subscription.

_This code will be supported in release 1.5, and is available on the dev branch._

### Other Fields

### Category
If you are using a custom trained engine, put the Category ID in the `Category` field.  If not, leave it blank.

### Include Codes for MT
This switch determines whether WorldServer should pass placeholders to the adapter.  If this is enabled, these placeholders will be sent for MT.  If this is disabled, placeholders will be stripped before MT and reinserted into the target segment at a fixed location (typically start or end of the segment.)

In most cases, you will want to enable this option.  One exception is if you are using the adapter in conjunction with the Hub MT Automatic Action (see below).

### MT Match Score
This option determines how WorldServer assigns a score to the MT results.
* Select `Use MS Hub Value` to use the value that Microsoft provides with the results.  This is internally calculated and is generally around 90.
* Select `Use Custom Value` and type your own value (between 0-100) to use a fixed value that you prefer.

### Configuring in AIS
As with all MT Adapters, you must assign an MT Adapter Configuration to the target AIS path for your project.  If you are creating a project via the Project Type feature, WorldServer will do this for you.

## Using the Hub MT Automatic Action

This optional action can be inserted in a workflow to do additional processing of XML and HTML tags when performing MT.  This will generally result in slightly better formatting fidelity in machine translated target segments, and solves some cases that are not handled well in the adapter itself.

### Adding the Hub MT AA to a workflow

* Add it to your workflow *after* the Segment Asset action.
* The "Leverage MT" option in the Segment Asset action should be disabled.
* Workflows that contain this AA should generally not also include the "Apply Machine Translation" workflow.  This action replaces "Apply Machine Translation".

### Limitations

* The tag-handling assumes that placeholder content will resemble HTML or XML markup.  Using this action with other file formats will lead to unpredictable results.
* Due to a limitation of the WorldServer SDK, actions with pre-process content before sending it to MT must call the MT Adapter segment-by-segment.  As a result, performance of this action is worse than "Apply Machine Transaltion", which performs no pre-processing and therefore can perform batch MT.