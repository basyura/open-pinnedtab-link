README
======
Open PinnedTab Link is a Chrome extension that opens links from pinned tabs in new tabs.

Changes in this fork
--------------------
This fork of [Yasuhiro ABE's Open PinnedTab Link](https://github.com/YasuhiroABE/open-pinnedtab-link)
was modified by basyura.

- Migrated the extension to Manifest V3 and replaced the background page with a service worker.
- Moved settings from `localStorage` to `chrome.storage.local` to preserve them across updates.
- Fixed issues with link handling in pinned tabs and saving options.

Licenses
--------
My codes are provided by the following license.

     Copyright (C) 2011-2012 Yasuhiro ABE <yasu@yasundial.org>
     
     Licensed under the Apache License, Version 2.0 (the "License");
     you may not use this file except in compliance with the License.
     You may obtain a copy of the License at
     
          http://www.apache.org/licenses/LICENSE-2.0
     
     Unless required by applicable law or agreed to in writing, software
     distributed under the License is distributed on an "AS IS" BASIS,
     WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
     See the License for the specific language governing permissions and
     limitations under the License.

Libraries
---------
This extension contains following libraries with following licenses.

### blueprintCSS
The blueprintcss has been customized by the compress.rb script by the following configuration.

     *************************************************************************************************
     
       Blueprint CSS Compressor
     
       Builds compressed files from the source directory.
     
       Loaded from settings.yml
       Output to: openpinnedtab
       Grid Settings:
         - Column Count: 24
         - Column Width: 13px
         - Gutter Width: 10px
         - Total Width : 542px
     
     *************************************************************************************************

It is licensed by the modified MIT license.
  https://github.com/joshuaclayton/blueprint-css/wiki/License
