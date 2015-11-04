The code is structured to make it easy to add support for additional Okapi filters. Over time, we hope to distribute WorldServer wrappers for all Okapi filters that do not already have equivalent filters in WorldServer.

Adding support for a new filter is straightforward.

### Project Setup
Create a new subdirectory in `filters` to hold the maven submodule.  In addition to the specific Okapi dependency for the filter you are implementing, should include the framework's base filter dependency:

    <dependency>
      <groupId>com.spartansoftwareinc.ws.okapi.filters</groupId>
      <artifactId>okapi-ws-filters-base</artifactId>
      <version>${project.version}</version>
    </dependency>

For testing, you may also wish to include the test classes from the `base` module as well as Okapi in order to be able to use `FilterTestHarness` or the WorldServer mock classes.

    <dependency>
      <groupId>com.spartansoftwareinc.ws.okapi.filters</groupId>
      <artifactId>okapi-ws-filters-base</artifactId>
      <version>${project.version}</version>
      <scope>test</scope>
      <type>test-jar</type>
    </dependency>
    <dependency>
      <groupId>net.sf.okapi</groupId>
      <artifactId>okapi-core</artifactId>
      <version>${okapi.version}</version>
      <type>test-jar</type>
      <scope>test</scope>
    </dependency>

You should also add your new submodule as a dependency to the `filters/bundle.pom.xml`, so that the new filter is included in the bundle distributions.

### Implementing the Filter
Filters should generally implement subclasses of these three base classes:
* `WSOkapiFilter` - the main filter implementation
* `WSOkapiFilterConfigurationData` - the configuration data class, which should be parameterized for the specific `IParameters` implementation used by the Okapi filter.  If the filter is not configurable, this may be omitted.
* `WSOkapiFilterUI` - the UI implementation class, which may expose values from the Okapi `IParameters` instance, in addition to any other settings required by the filter.

#### Adding desc.xml
In order to deploy your filter to WorldServer, you should add a `src/main/resources/desc.xml` file that contains an entry for your filter.  It should look something like this:

    <components>
        <filter class="com.spartansoftwareinc.ws.okapi.filters.json.JSONWSOkapiFilter"/>
    </components>

You should also edit the `desc.xml` files in the bundle projects so that the filter is deployed by the bundles as well:
* `filters/bundle/src/main/resources/desc.xml`
* `bundle/src/main/resources/desc.xml`

#### XML serialization for filter configurations

`WSOkapiFilterConfigurationData` provides default implementations of the `toXML` and `fromXML` that will wrap the Okapi `IParameters` data for a filter configuration in XML for serialization and use with WorldServer's Import/Export Objects functionality.

If you want to support additional configuration parameters, you can add these to the serialization by implementing the `saveAdditionalConfiguration` and `loadAdditionalConfiguration` methods in your `WSOkapiFilterConfigurationData` subclass.

TODO
- Writing a UI
- partial uis
- writing unittests