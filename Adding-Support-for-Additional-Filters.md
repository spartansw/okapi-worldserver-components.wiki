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