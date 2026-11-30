<!--
   Licensed to the Apache Software Foundation (ASF) under one or more
   contributor license agreements.  See the NOTICE file distributed with
   this work for additional information regarding copyright ownership.
   The ASF licenses this file to You under the Apache License, Version 2.0
   (the "License"); you may not use this file except in compliance with
   the License.  You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->
Apache Jackrabbit: Board Report December 2026 (draft)
==========================================

## Description: 
The Apache Jackrabbit™ content repository is a fully conforming
implementation of the Content Repository for Java™ Technology API
(JCR, specified in JSR 170 and 283). The Jackrabbit content 
repository is stable, largely feature complete and actively being
maintained.

Jackrabbit Oak is an effort to implement a scalable and performant 
hierarchical content repository as a modern successor to the Apache
Jackrabbit content repository. It is targeted for use as the 
foundation of modern world-class websites and other demanding 
content applications. In contrast to its predecessor, Oak does not 
implement all optional features from the JSR specifications, and it 
is not a reference implementation. 

## Project Status: 
Current project status: Ongoing with moderate activity

Issues for the board: none

## Membership Data:
Apache Jackrabbit was founded 2006-03-15 (21 years ago)

There are currently 61 committers and 61 PMC members in this project.
The Committer-to-PMC ratio is 1:1, because all committers automatically
become PMC members.

Community changes, past quarter:
- Benjamin Habegger was added as PMC member on 2026-11-30
- Benjamin Habegger was added as committer on 2026-11-11

## Project Activity: 
Apache Jackrabbit Oak receives most attention nowadays. All 
maintenance branches and the main development branch are 
continuously seeing moderate to high activity.

Apache Jackrabbit itself is mostly in maintenance mode with most of 
the work going into bug fixing and tooling. New features are mainly
driven by dependencies from Jackrabbit Oak.

Jackrabbit 2.20.18, 2.22.5 and 2.23.6-beta were released on 2026-10-07
to address two security issues: CVE-2026-92414 in jackrabbit-jcr-server
(the WebDAV server accepted lock, transaction and subscription tokens
to attach a cached authenticated session without a credential check)
and CVE-2026-92415 in jackrabbit-spi2dav (the DavEx client could be made
to instantiate arbitrary classes from server-controlled responses).
Jackrabbit Oak 2.8.0 followed in October, and a new Lucene 9 index
provider (oak-search-lucene-ng) was contributed. Build and test
infrastructure also received attention, with unit test coverage now
enforced and several flaky tests fixed.

Query processing and indexing again saw the most concentrated work.
A new query optimizer was added, and function-based indexes, cost
estimation and simplified index management were improved. The
Elasticsearch integration became more robust, and obsolete experimental
and legacy facet code was removed.

The segment store and data store saw reliability and performance work,
including fixes around binary references during garbage collection and
compaction, and optimizations in the segment writer. The oak-run tooling
gained additional options, and the effort to reduce dependence on Guava
continued together with the removal of obsolete feature toggles.

## Community Health:
The project is generally healthy with a continuous stream of traffic
mostly on JIRA issues and GitHub pull requests reflecting activity of
the respective component. 

Commit activity is moderate, mirroring the activity on the 
JIRA issues and the desire of the individual contributors to bring
features and improvements in for the next Jackrabbit Oak release.

## Releases:

- jackrabbit-2.20.18 was released on 2026-10-07
- jackrabbit-2.22.5 was released on 2026-10-07
- jackrabbit-2.23.6-beta was released on 2026-10-07
- jackrabbit-oak-2.8.0 was released on 2026-10-20
- jackrabbit-filevault-4.3.0 was released on 2026-10-20
- jackrabbit-oak-1.22.25 was released on 2026-10-21

## JIRA activity:

- 227 JIRA tickets created in the last 3 months
- 192 JIRA tickets closed/resolved in the last 3 months
