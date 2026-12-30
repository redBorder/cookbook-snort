cookbook-snort CHANGELOG
===============

## 2.0.5

  - Miguel Negrón
    - [a4fba5f] Merge pull request #25 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [5f44243] Add the cookbook dependencies and the installed packages to the SBOM

## 2.0.4

  - Miguel Negrón
    - [f75afca] Merge pull request #24 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [42a1fed] Update the pinned actions to their Node 24 versions

## 2.0.3

  - Miguel Negrón
    - [3bf4a91] Merge pull request #20 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [2928b21] Pin the CI tools and restrict the workflow token

## 2.0.2

  - Miguel Negrón
    - [6e39c67] Merge pull request #19 from redBorder/bugfix/rpm_release
  - manegron
    - [6e39c67] Use the same RPM release as the other cookbooks

## 2.0.1

  - Miguel Negrón
    - [e14209f] Merge pull request #18 from redBorder/feature/sbom
  - manegron
    - [e14209f] Generate the SBOM and the vulnerability report of each release

## 2.0.0

  - manegron
    - [4e497fa] Fix File.exists? by File.exist?

## 1.1.1

  - manegron
    - [e184c4c] Upload cookbook only if opscode-erchef is active

## 1.1.0

  - Miguel Negrón
    - [60f1b87] Merge pull request #16 from redBorder/feature/#17729_add_file_s3_and_file_extra_data_changes
  - Miguel
    - [60f1b87] Merge pull request #16 from redBorder/feature/#17729_add_file_s3_and_file_extra_data_changes
    - [e4bf875] Fix lint
  - manegron
    - [60f1b87] Merge pull request #16 from redBorder/feature/#17729_add_file_s3_and_file_extra_data_changes
    - [e4bf875] Fix lint
    - [95b73fe] Fix config.rb
    - [6e2dd95] Fix cdomain file
    - [ed02da9] Fix cdomain
    - [1f6ecd7] Fix lint
    - [4d2c303] Add domain
    - [ddef1a2] Add malware settingsto snort

## 1.0.5

  - jnavarrorb
    - [7e5a125] Remove executable permissions on non-executable files

## 1.0.4

  - nilsver
    - [bedc82c] remove flush cache

## 1.0.3

  - Miguel Negrón
    - [0b94ebd] Add pre and postun to clean the cookbook

## 1.0.2

  - Miguel Negrón
    - [8bff4de] lint resources
    - [db60360] lint recipes
    - [b0a5aba] lint providers
    - [2787fab] lint attributes
    - [c985027] Update README.md
    - [6a01283] Update rpm.yml
    - [666274c] Update metadata.rb

## 1.0.1

  - Miguel Negrón
    - [ad17491] Call ruby system File.stat instead of Chef one

This file is used to list changes made in each version of the example cookbook.

1.0.0
-----
- [David Vanhoucke <dvanhoucke@redborder.com]
  - Update to snort 2.9.20 

0.1.1
-----
- [Vicente Mesa <vimesa@redborder.com]
  - Changed country.dat file path 

0.0.1
-----
- [Alberto Rodríguez <arodriguez@redborder.com]
  - COMMIT_REF Initial release of cookbook example

- - -
Check the [Markdown Syntax Guide](http://daringfireball.net/projects/markdown/syntax) for help with Markdown.

The [Github Flavored Markdown page](http://github.github.com/github-flavored-markdown/) describes the differences between markdown on github and standard markdown.
