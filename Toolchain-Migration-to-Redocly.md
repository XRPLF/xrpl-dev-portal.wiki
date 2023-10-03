The XRP Ledger documentation and developer resources are available on xrpl.org.

The source for xrpl.org is available in the `xrpl-dev-portal` repository. While anyone can contribute to the `xrpl-dev-portal` repository, members of the [XRPL.org Editors](https://github.com/orgs/XRPLF/teams/xrpl-org-editors) team in GitHub are maintainers of the `xrpl-dev-portal` repository. 

At a high level, the current process of publishing documentation can be summarized by the following diagram:

![image](https://github.com/XRPLF/xrpl-dev-portal/assets/13425257/bfbb0d7a-fb1a-4bb0-b936-7001476045f8)

There are a few challenges to the current toolchain that make it unsustainable in the long run, such as the risk of a single point of failure, and lack of continuous integration and deployment. 

This proposal to migrate the toolchain to Redocly aims to alleviate these challenges and thus help XRPL community contributors focus on creating more useful and relevant content to build on the XRPL.

Why Redocly? 
 
* OOTB support for most developer docs features
* Best-in-class support for API docs
* Interactive code samples
* Extensible and customizable through React components
* Automation/DocsOps 
* Supports Markdown, familiar to developers & tech writers
   

