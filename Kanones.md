## Overview

Put data for stems and inflectional rules in the appropriate directory, compile a parser for that data set, and run it.

Within your VM, Kanōnes is located at `/vagrant/greeklang/morphology`, so before doing anything else, open a terminal and

    cd /vagrant/greeklang/morphology


    

### Add data 
Within the `data` directory, you can add data for one or more orthographic systems.  For HMT, we're using the standard modern system identified simply as "greek", so we'll be adding data to `data/greek`.  Within `/vagrant/greeklang/morphology/data/greek`, Kanōnes expects files to be organized in directories as [summarized here](https://github.com/homermultitext/hmt-lexicon/wiki/File-system-organization).

Files with morphological stems go in the appropriate subdirectory of `data/greek/stems-csv`;  files with inflectional rules go in the sudirectory of `data/greek/rules-csv`.