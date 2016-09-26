## Using the `maven-shade-plugin` to repackage Okapi dependencies

### Background

When a custom component is deployed to WorldServer, it is unzipped and each class/resource is stored in a database table.  This table uses the resource path as the lookup key, without any sort of additional per-deployment namespace.  This means that custom components can clobber each other and each other's dependencies. This can cause mysterious problems, particularly when working with multiple versions of Okapi.

One solution to this is to ensure that all components are deployed as a single bundle, with a single set of dependencies.  This will ensure that the dependency versions are in sync across all components.  However, this is not always practical.  Additionally, it is sometimes necessary when dealing with filter upgrades in production environments to run multiple versions of the same filter, in order to allow in-progress jobs to complete using the old version.

In either of these locations, you can use package relocation in the `maven-shade-plugin` to move the code and dependencies to a distinct package space.

### Default Repackaging in the `okapi-worldserver-components` Build

As of the 1.4 dev cycle (September 26, 2016), the dev branch repackages the following code:
* `net.sf.okapi.*`
* `org.apache.*`

Subsequent snapshot builds and the 1.4 release build will include repackaged dependencies in this way.
Additional repackaging may be done using the steps described below.

### Using Package Relocation in the `maven-shade-plugin`

You can add a <relocations> section to your shade configuration, which contains one or more <relocation> elements that specify package transformations to apply. Each relocation consists of a <pattern> (input) and <shadedPattern> (output).  For example, to repackage all code in the `net.sf.okapi` namespace to `m28.net.sf.okapi`, you could use:

      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>1.6</version>
        <configuration>
          <createDependencyReducedPom>true</createDependencyReducedPom>
        </configuration>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
            <configuration>
              <transformers>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                </transformer>
              </transformers>
              <relocations>
                <relocation>
                  <pattern>net.sf.okapi</pattern>
                  <shadedPattern>m28.net.sf.okapi</shadedPattern>
                </relocation>
              </relocations>
            </configuration>
          </execution>
        </executions>
      </plugin>

#### Updating `desc.xml`

If you are relocating the component classes themselves, you will need to update `desc.xml` to point to the final, relocated classes.  The `maven-shade-plugin` won't do this for you automatically.