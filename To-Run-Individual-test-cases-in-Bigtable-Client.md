This is related to [1755](https://github.com/GoogleCloudPlatform/cloud-bigtable-client/issues/1755)
***

It is possible to run the individual test cases, but after running the changes in local files, we have to remove the added dependencies as those would **break the maven build**.

To run the individual test cases we have to make following changes in their respective project:

#### Integeration-tests-1.x
Existing test cases are running fine indivisual after adding `@RunWith(JUnit4.class)` and 
```
  @ClassRule
  public static SharedTestEnvRule sharedTestEnvRule = SharedTestEnvRule.getInstance();
```

#### Integeration-tests-2.x
Along with above things, this requirs to add these two dependenices:
```
        <dependency>
            <groupId>org.apache.hbase</groupId>
            <artifactId>hbase-server</artifactId>
            <version>${hbase.version}</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.apache.hbase</groupId>
            <artifactId>hbase-testing-util</artifactId>
            <version>${hbase.version}</version>
            <scope>test</scope>
        </dependency>
```

