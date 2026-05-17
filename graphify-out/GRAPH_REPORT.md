# Graph Report - workspace/target  (2026-05-17)

## Corpus Check
- 157 files · ~53,007 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1046 nodes · 1438 edges · 88 communities (30 shown, 58 thin omitted)
- Extraction: 85% EXTRACTED · 15% INFERRED · 0% AMBIGUOUS · INFERRED: 218 edges (avg confidence: 0.8)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 10|Community 10]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 12|Community 12]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]
- [[_COMMUNITY_Community 19|Community 19]]
- [[_COMMUNITY_Community 20|Community 20]]
- [[_COMMUNITY_Community 21|Community 21]]
- [[_COMMUNITY_Community 22|Community 22]]
- [[_COMMUNITY_Community 23|Community 23]]
- [[_COMMUNITY_Community 24|Community 24]]
- [[_COMMUNITY_Community 25|Community 25]]
- [[_COMMUNITY_Community 26|Community 26]]
- [[_COMMUNITY_Community 27|Community 27]]
- [[_COMMUNITY_Community 28|Community 28]]
- [[_COMMUNITY_Community 29|Community 29]]
- [[_COMMUNITY_Community 30|Community 30]]
- [[_COMMUNITY_Community 31|Community 31]]
- [[_COMMUNITY_Community 32|Community 32]]
- [[_COMMUNITY_Community 33|Community 33]]
- [[_COMMUNITY_Community 34|Community 34]]
- [[_COMMUNITY_Community 35|Community 35]]
- [[_COMMUNITY_Community 36|Community 36]]
- [[_COMMUNITY_Community 37|Community 37]]
- [[_COMMUNITY_Community 40|Community 40]]
- [[_COMMUNITY_Community 41|Community 41]]
- [[_COMMUNITY_Community 42|Community 42]]
- [[_COMMUNITY_Community 43|Community 43]]
- [[_COMMUNITY_Community 44|Community 44]]
- [[_COMMUNITY_Community 45|Community 45]]
- [[_COMMUNITY_Community 46|Community 46]]
- [[_COMMUNITY_Community 47|Community 47]]
- [[_COMMUNITY_Community 48|Community 48]]
- [[_COMMUNITY_Community 49|Community 49]]
- [[_COMMUNITY_Community 50|Community 50]]
- [[_COMMUNITY_Community 51|Community 51]]
- [[_COMMUNITY_Community 52|Community 52]]
- [[_COMMUNITY_Community 53|Community 53]]
- [[_COMMUNITY_Community 54|Community 54]]
- [[_COMMUNITY_Community 55|Community 55]]
- [[_COMMUNITY_Community 56|Community 56]]
- [[_COMMUNITY_Community 57|Community 57]]
- [[_COMMUNITY_Community 58|Community 58]]
- [[_COMMUNITY_Community 59|Community 59]]
- [[_COMMUNITY_Community 60|Community 60]]
- [[_COMMUNITY_Community 61|Community 61]]
- [[_COMMUNITY_Community 62|Community 62]]
- [[_COMMUNITY_Community 63|Community 63]]
- [[_COMMUNITY_Community 64|Community 64]]
- [[_COMMUNITY_Community 65|Community 65]]
- [[_COMMUNITY_Community 66|Community 66]]
- [[_COMMUNITY_Community 67|Community 67]]
- [[_COMMUNITY_Community 68|Community 68]]
- [[_COMMUNITY_Community 69|Community 69]]
- [[_COMMUNITY_Community 70|Community 70]]
- [[_COMMUNITY_Community 71|Community 71]]
- [[_COMMUNITY_Community 72|Community 72]]
- [[_COMMUNITY_Community 73|Community 73]]
- [[_COMMUNITY_Community 74|Community 74]]
- [[_COMMUNITY_Community 75|Community 75]]
- [[_COMMUNITY_Community 76|Community 76]]
- [[_COMMUNITY_Community 78|Community 78]]

## God Nodes (most connected - your core abstractions)
1. `HiveShellBase` - 32 edges
2. `HiveShellBaseTest` - 23 edges
3. `Changelog` - 20 edges
4. `StandaloneHiveServerContext` - 19 edges
5. `HiveRunnerConfig` - 19 edges
6. `TableDataBuilder` - 19 edges
7. `BeelineStatementSplitterTest` - 18 edges
8. `HiveShell` - 18 edges
9. `HiveCliStatementSplitterTest` - 17 edges
10. `ConvertersTest` - 16 edges

## Surprising Connections (you probably didn't know these)
- `TestAbstractImportPostProcessor` --extends--> `AbstractImportPostProcessor`  [EXTRACTED]
  src/test/java/com/klarna/hiverunner/sql/cli/AbstractImportPostProcessorTest.java →   _Bridges community 23 → community 29_
- `RunCommandPostProcessor` --extends--> `AbstractImportPostProcessor`  [EXTRACTED]
  src/main/java/com/klarna/hiverunner/sql/cli/beeline/RunCommandPostProcessor.java →   _Bridges community 29 → community 17_
- `ThrowOnTimeout` --extends--> `Statement`  [EXTRACTED]
  src/main/java/com/klarna/hiverunner/ThrowOnTimeout.java →   _Bridges community 10 → community 8_
- `HiveShellBase` --implements--> `HiveShell`  [EXTRACTED]
  src/main/java/com/klarna/hiverunner/builder/HiveShellBase.java →   _Bridges community 11 → community 9_
- `AbstractImportPostProcessor` --implements--> `PostProcessor`  [EXTRACTED]
  src/main/java/com/klarna/hiverunner/sql/cli/AbstractImportPostProcessor.java →   _Bridges community 37 → community 17_

## Communities (88 total, 58 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.05
Nodes (12): AfterEachCallback, HiveRunnerScript, HiveShellBuilder, HiveShellTearable, HiveRunnerCore, HiveShellField, HiveRunnerExtension, HiveShellBase (+4 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (9): HiveShellBaseTest, HelloHiveRunnerTest, AggregateViewTest, InsertIntoTableIntegrationTest, ResourceOutputStreamTest, SetPropertyTest, SetTest, UnresolvedResourcePathTest (+1 more)

### Community 2 - "Community 2"
Cohesion: 0.05
Nodes (11): CommandShellEmulatorFactory, CommandShellEmulatorFactoryTest, Converter, Converters, HiveCharConverter, HiveDateConverter, HiveDecimalConverter, HiveTimestampConverter (+3 more)

### Community 3 - "Community 3"
Cohesion: 0.07
Nodes (5): InsertIntoTableTest, TableDataBuilder, TableDataBuilderTest, TableDataInserter, TableDataInserterTest

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (5): AbstractSerDe, BeelineStatementSplitterTest, HiveCliStatementSplitterTest, ToUpperCaseSerDe, StatementSplitterTest

### Community 5 - "Community 5"
Cohesion: 0.04
Nodes (46): [2.2.0], [2.3.0], [2.4.0], [2.5.0], [2.5.1] - 2015-11-12, [2.6.0] - 2015-12-01, [3.0.0] - 2016-02-05, [3.1.0] - 2016-10-17 (+38 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (9): BeelineRunTest, ExecuteFileBasedScriptIntegrationTest, ExecuteScriptIntegrationTest, HiveCliSourceTest, HiveServerContainer, HiveServerContainerTest, IgnoreClosePrintStream, IgnoreClosePrintStreamTest (+1 more)

### Community 7 - "Community 7"
Cohesion: 0.08
Nodes (5): TsvFileParser, TsvFileParserTest, InsertTestDataTest, FileParser, InsertTestDataTest

### Community 8 - "Community 8"
Cohesion: 0.07
Nodes (8): BlockJUnit4ClassRunner, HiveRunnerRule, HiveRunnerRuleStatement, StandaloneHiveRunner, StatementSplitter, HiveRunnerStatement, Statement, TestRule

### Community 10 - "Community 10"
Cohesion: 0.08
Nodes (3): HiveRunnerConfig, HiveRunnerConfigTest, ThrowOnTimeout

### Community 11 - "Community 11"
Cohesion: 0.06
Nodes (7): HelloAnnotatedHiveRunnerTest, HelloHiveRunnerParamaterizedTest, SetHiveConfValuesTest, HiveShellContainer, HiveShell, HelloAnnotatedHiveRunnerTest, SetHiveConfValuesTest

### Community 12 - "Community 12"
Cohesion: 0.06
Nodes (8): SqlLineCommandRuleTest, Consumer, Context, BaseContext, BaseContextTest, removeLeadingTrailingNewLines(), NewLineUtilTest, QuotedStringConsumer

### Community 13 - "Community 13"
Cohesion: 0.1
Nodes (20): 1. Include HiveRunner, 2. Look at the examples, 3. Understand the order of execution, Contact, Cook Book, Future work and Limitations, History, Hive version compatibility (+12 more)

### Community 16 - "Community 16"
Cohesion: 0.16
Nodes (5): CommentUtil, CommentUtilTest, script(), statement(), script()

### Community 18 - "Community 18"
Cohesion: 0.17
Nodes (11): 1. Fork this repo, 2. One feature, one branch, 3. Add unit tests, 4. Ensure that the build passes, 5. Add documentation for new or updated functionality, 6. Add to CHANGELOG.md, 7. Submit a pull request and describe the change, code:shell (git checkout -b my-new-feature) (+3 more)

### Community 30 - "Community 30"
Cohesion: 0.25
Nodes (7): Attribution, Contributor Covenant Code of Conduct, Enforcement, Our Pledge, Our Responsibilities, Our Standards, Scope

### Community 33 - "Community 33"
Cohesion: 0.38
Nodes (3): NeverEndingUdf, SlowlyFailingUdf, UDF

### Community 61 - "Community 61"
Cohesion: 0.5
Nodes (3): Deploying a release to Maven Central, Deploying a SNAPSHOT to Sonatype, Releasing HiveRunner to Maven Central

## Knowledge Gaps
- **57 isolated node(s):** `Deploying a SNAPSHOT to Sonatype`, `Deploying a release to Maven Central`, `Added`, `Changed`, `Removed` (+52 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **58 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `HiveShellBase` connect `Community 9` to `Community 11`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **What connects `Deploying a SNAPSHOT to Sonatype`, `Deploying a release to Maven Central`, `Added` to the rest of the system?**
  _57 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.05 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.05 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.07 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.09 - nodes in this community are weakly interconnected._