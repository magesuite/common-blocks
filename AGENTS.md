# MageSuite_CommonBlocks

## Overview

- Module: `MageSuite_CommonBlocks`
- Namespace: `MageSuite\CommonBlocks`
- Package: `creativestyle/magesuite-common-blocks`
- GitLab repo: `magesuite/common-blocks`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Cms`: CMS block model and resource model

## Summary

Installs, once at module installation, five placeholder CMS blocks for all store views that theme-creativeshop's `Magento_Theme/layout/default.xml` renders in the header top bar and footer: `header_topbar_hotline`, `header_topbar_usps`, `footer_links_1`, `footer_links_2`, `footer_links_3`. It has no runtime code.

## Features

### 1. Default header and footer blocks

- Entry: `Setup/InstallData.php` (legacy install script, runs only on the first install of the module)
- Logic:
  - blocks are created with store `0` and active; an identifier that already exists is skipped
  - hotline reads `general/store_information/phone` and `hours` via `{{config}}`; USPs are fixed English texts
  - footer link blocks use `Magento\Cms\Block\Widget\Page\Link` widgets pointing to `page_id="3"` as placeholders, `footer_links_3` also links to `contact`
- Gotchas:
  - the content is demo content: projects are expected to edit the blocks in the admin; changing `InstallData.php` has no effect on existing installations
  - the markup uses theme-creativeshop BEM classes (`cs-topbar__*`, `cs-footer-links*`); the identifiers are referenced in `vendor/creativestyle/theme-creativeshop/src/Magento_Theme/layout/default.xml`
  - any exception during install is caught and only logged at NOTICE level, so a failed install leaves no blocks and no error
